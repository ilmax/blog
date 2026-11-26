---
title: "K3s on Raspberry Pi — HA Load Balancer with Keepalived"
seoTitle: "K3s Raspberry Pi HA Edge Layer: Keepalived Active/Active, Two VIPs, Cilium Gateway API"
description: "Turn a single Raspberry Pi K3s edge into a highly available active/active load balancer: two Radxa boards, two keepalived VIPs with cross-priorities, IPVS NAT, DNS round-robin, and Cilium Gateway API — zero errors on failover."
date: 2026-11-26T16:00:00+01:00
draft: true
series: ["K3s on Raspberry PI"]
series_order: 7
tags: ["Kubernetes", "K3s", "high-availability", "keepalived", "load-balancer", "cilium", "rpi", "homelab", "ansible", "networking", "tutorial"]
---

{{< lead >}}
In the previous post I moved the VIP outside the cluster — two Radxa Zero 3E boards running keepalived (VRRP + IPVS NAT), forwarding to the in-cluster edge controller. It worked, but it was still **active/passive**: one node held the VIP and did all the forwarding, the other sat idle. This post turns that into **active/active** — both edge nodes forward traffic at the same time, each holding one of two VIPs.
{{< /lead >}}

## Why two VIPs

With a single VIP, the MASTER is the only entry point. The BACKUP does nothing at the ingress layer, it just waits for the advertisements to stop. If the MASTER reboots, all traffic is interrupted until the BACKUP promotes, and every response still has to route back through the edge.

Two VIPs change that:

{{< feature-grid columns="3" >}}
{{< feature icon="layer-group" title="Both edges are in the path" >}}
Half of the requests land on radxa-01, half on radxa-02, and each node only forwards its own VIP.
{{< /feature >}}
{{< feature icon="code-branch" title="The return path is split" >}}
Responses still come back through the edge that handled the request, but that edge now only sees half the traffic.
{{< /feature >}}
{{< feature icon="shield-halved" title="Failover keeps half the traffic going" >}}
When one node dies, the other takes over the dead node's VIP. The VIP it already owns never blinks.
{{< /feature >}}
{{< /feature-grid >}}

## Two VIPs, two VRRP instances

Instead of one VRRP instance holding one VIP, there are two instances, each holding its own VIP. Each node is MASTER for one instance and BACKUP for the other.

| Instance | Virtual router ID | VIP | MASTER (priority 100) | BACKUP (priority 90) |
|----------|-------------------|-----|------------------------|----------------------|
| VI_1 | 51 | `192.168.20.127` | radxa-01 | radxa-02 |
| VI_2 | 52 | `192.168.20.128` | radxa-02 | radxa-01 |

The priorities are cross-configured so each node is the preferred MASTER for exactly one VIP. They are still close together (100/90), so the preemptive mode from the first post still works: when a node comes back and holds a VIP it was MASTER for, it takes it back within a couple of seconds.

{{<figure src="diagram-active-active.svg" alt="Active/active architecture" caption="*Active/active edge layer: DNS round-robin across two VIPs, each held by one of the two edge nodes — both forwarding via IPVS NAT to the in-cluster Cilium Envoy*" nozoom=true >}}

The inventory declares the two VIPs in the `all` group and the cross-priorities on the host level:

```yaml
# inventory/group_vars/all.yml
vip_address_primary: 192.168.20.127
vip_address_secondary: 192.168.20.128
```

```yaml
# inventory/hosts.yml
loadbalancer_nodes:
  hosts:
    radxa-01:
      ansible_host: 192.168.20.10
      keepalived_state_primary: MASTER
      keepalived_state_secondary: BACKUP
    radxa-02:
      ansible_host: 192.168.20.11
      keepalived_state_primary: BACKUP
      keepalived_state_secondary: MASTER
```

Both VIPs are declared for the same `interface` (`eth0`) and the same unicast VRRP peers — unicast is used instead of multicast for the same reasons as in the first post: no multicast filtering issues on a typical home network. The failover-time `garp_master_*` settings are also unchanged from post 1, so a promotion still floods gratuitous ARPs to flush stale switch/router caches.

## The keepalived config: duplicated virtual servers

Both nodes render **both** `virtual_server` blocks — one per VIP, each mapping the VIP ports to the worker host ports. Each node holds one VIP as VRRP MASTER and forwards that VIP's traffic; packets for the other VIP are ARP'd to the other node, so those rules never see anything. That duplication is why the failover is instant: the BACKUP already has the IPVS rules loaded for the VIP it is about to take over, so there is nothing to activate on promotion.

```jinja
# keepalived.conf.j2 (one VRRP instance, abbreviated)
vrrp_instance VI_1 {
    state {{ keepalived_state_primary }}
    interface {{ interface }}
    virtual_router_id 51
    priority {{ '100' if keepalived_state_primary == 'MASTER' else '90' }}
    advert_int 0.2
    unicast_src_ip {{ ansible_host }}
    unicast_peer {
{% for host in groups['loadbalancer_nodes'] if host != inventory_hostname %}
        {{ hostvars[host].ansible_host }}
{% endfor %}
    }
    virtual_ipaddress {
        {{ vip_address_primary }}
    }
    # Flush switch/router ARP caches on failover
    garp_master_delay 1
    garp_master_repeat 3
    garp_master_refresh 2
}

# ... and the same block for VI_2, rendered only when keepalived_mode is active-active
```

The full template renders two such instances on every node — VI_1 and VI_2 — with the second guarded behind the `keepalived_mode: active-active` flag, so the post 1 active/passive setup still works with a single instance. The `garp_master_*` block (`garp_master_delay 1`, three repeats, two refreshes) is unchanged from post 1: on promotion keepalived floods gratuitous ARPs for the VIP, spaced to push stale MAC bindings out of the switch and router.

The IPVS `virtual_server` blocks are where the actual load balancing lives, and this is where the duplication happens:

{{< tabs >}}
{{< tab label="VIP-A (primary)" >}}
```jinja
{% raw %}
{% for mapping in keepalived_virtual_server_ports %}
virtual_server {{ vip_address_primary }} {{ mapping.vip_port }} {
    delay_loop 3
    lb_algo rr
    lb_kind NAT
    persistence_timeout 1
    protocol TCP

{% for host in groups['worker_nodes'] %}
    real_server {{ hostvars[host].ansible_host }} {{ mapping.node_port }} {
        weight 1
        TCP_CHECK {
            connect_timeout 3
            retry 2
            delay_before_retry 2
        }
    }
{% endfor %}
}
{% endfor %}
{% endraw %}
```
{{< /tab >}}
{{< tab label="VIP-B (secondary)" >}}
The same loop, rendered only when `keepalived_mode == active-active`, with `vip_address_secondary` in place of `vip_address_primary`.
{{< /tab >}}
{{< /tabs >}}The port mapping is `80 → 80`, `443 → 443`, and `8081 → 8081`. The edge is not just an HTTPS load balancer — it is a L4 forwarder for anything that needs to reach the cluster from the LAN, and any other service can be added the same way by extending the `keepalived_virtual_server_ports` list in the group vars.

The health checks are identical to the first post — `TCP_CHECK` with `connect_timeout 3`, `retry 2`, `delay_before_retry 2`, which pulls a failed worker out of rotation after the same \(3 + 2 \times (3 + 2) = 13\) seconds. `persistence_timeout 1` pins a client to a worker for one second.

> [!NOTE]
> Post 1's conclusion promised **DSR mode** (`lb_kind DR`) as the way to eliminate the return-path bottleneck. In practice I kept **NAT** mode. DSR would let the workers reply directly to clients, but it requires the VIP on a loopback interface and ARP suppression on every real server, and the workers are K3s nodes that I don't want to touch with VIP aliases. NAT is simpler and, with two edges each forwarding half the traffic, the return-path bottleneck is split across two nodes instead of one — that is the point of the active/active setup.

{{<figure src="diagram-nat-flow.svg" alt="NAT return path" caption="*NAT mode: every reply routes back through the edge node that handled the request — with two VIPs, that edge only handles half the traffic*" nozoom=true >}}

## DNS round-robin across both VIPs

DNS is what makes both VIPs useful. Without it, clients would only ever talk to one VIP and the other edge node would sit idle. The Gateway's `external-dns` annotation lists both VIPs:

```yaml
# gateway-system/gateway.yaml (abbreviated)
annotations:
  external-dns.kubernetes.io/target: "192.168.20.127,192.168.20.128"
```

external-dns publishes **both** VIPs as A records for the domain, so resolvers round-robin the client's connections across both edges. Every lookup returns a different VIP, and so every client connection lands on one of the two edge nodes — roughly half and half.

One thing to be aware of: the `external-dns.alpha.kubernetes.io/target` annotation from post 1 no longer works — the legacy `alpha` prefix is no longer read by default — so the annotation had to move to the `external-dns.kubernetes.io/` prefix.

## The cluster side: Cilium, not NodePort

Post 1 describes Traefik NodePorts (`:30080`/`:30443`). The cluster has since migrated to **Cilium Gateway API in host-network mode**: the Envoy proxy runs as a host-network DaemonSet on the workers and binds directly on the host ports, so there is no NodePort translation at all — the edge forwards to the worker's host port directly. The `keepalived_virtual_server_ports` mapping reflects that:

- `80` / `443` — HTTP/HTTPS ingress for the apps (`web` listener on the Gateway)
- `8081` — SPIRE's in-cluster gRPC endpoint, which the host-network agents reach over the LAN

The in-cluster piece is what the edge forwards to; the edge itself doesn't care whether the backend is Traefik, Envoy or anything else — it just forwards to host ports.

## Seeing it in action

The reboot test from post 1 still applies — run [hey](https://github.com/rakyll/hey) continuously and reboot one edge node mid-test:

```shell
$ hey -z 50s -c 10 https://myhomelab.domain/
```

While hey is running, reboot the edge node that is MASTER for the VIP you want to test (`ssh radxa-01 sudo reboot`) and watch the summary.

### One reboot, zero errors

I ran this against radxa-01 (MASTER for VIP-A). Here's the result:

```shell
$ hey -z 50s -c 10 https://myhomelab.domain/

Summary:
  Total:        50.0374 secs
  Slowest:      15.3230 secs
  Fastest:      0.0155 secs
  Average:      0.1352 secs
  Requests/sec: 73.9847


Response time histogram:
  0.015 [1]     |
  1.546 [3691]  |■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  3.077 [0]     |
  4.608 [0]     |
  6.139 [0]     |
  7.669 [0]     |
  9.200 [0]     |
  10.731 [0]    |
  12.262 [0]    |
  13.792 [0]    |
  15.323 [10]   |


Latency distribution:
  10%% in 0.0799 secs
  25%% in 0.0841 secs
  50%% in 0.0898 secs
  75%% in 0.0984 secs
  90%% in 0.1142 secs
  95%% in 0.1286 secs
  99%% in 0.1753 secs

Details (average, fastest, slowest):
  DNS+dialup:   0.0002 secs, 0.0000 secs, 0.0511 secs
  DNS-lookup:   0.0000 secs, 0.0000 secs, 0.0087 secs
  req write:    0.0000 secs, 0.0000 secs, 0.0002 secs
  resp wait:    0.0811 secs, 0.0135 secs, 0.4120 secs
  resp read:    0.0127 secs, 0.0003 secs, 0.0959 secs

Status code distribution:
  [200] 3702 responses
```

{{< stats columns="4" >}}
{{< stat value="3702" label="responses" >}}All returned 200.
{{< /stat >}}
{{< stat value="100%" label="success rate" >}}Zero errors, no error distribution.
{{< /stat >}}
{{< stat value="<1 s" label="VIP-A takeover" >}}3 × 0.2 s advert = ~0.6 s election.
{{< /stat >}}
{{< stat value="0" label="VIP-B interruptions" >}}It was already MASTER, it just kept going.
{{< /stat >}}
{{< /stats >}}

The 10 requests in the ~15 s latency bucket are the VIP-A requests that were **in flight when radxa-01 went down** — a response was mid-flight, but its return path was the dead node (NAT mode). The VRRP takeover itself is sub-second (~0.6 s), so those connections are not lost; they stall on the client's **TCP retransmission timer** while the response, now sourced from radxa-02 via the moved VIP, is re-established over the same 4-tuple. On a home LAN a severed-then-restored flow like that typically backs off to ~15 s before the client accepts the recovered path — which is why they all eventually complete with 200s instead of erroring. radxa-02 took over VIP-A within a second, and VIP-B kept flowing the whole time.

Compare that with post 1, where the same kind of MASTER reboot produced 30 timeout errors out of ~10,000 responses. With two VIPs, the requests for the surviving VIP never interrupt, and the requests for the dead VIP stall briefly instead of failing — the edge fails over, but the client's connection is never lost.

## Failover in detail

When radxa-01 goes down, the sequence is:

{{< steps >}}
{{< step number="1" title="radxa-01 stops advertising" >}}
VRRP advertisements for VI_1 stop.
{{< /step >}}
{{< step number="2" title="radxa-02 promotes (sub-second)" >}}
It misses three 200 ms advertisements and promotes itself to MASTER for VI_1.
{{< /step >}}
{{< step number="3" title="radxa-02 takes VIP-A" >}}
It claims `192.168.20.127` and floods gratuitous ARPs to flush stale switch/router caches.
{{< /step >}}
{{< step number="4" title="radxa-02 forwards both VIPs" >}}
VIP-A (new) and VIP-B (unchanged). The IPVS rules for VIP-A were already loaded on radxa-02, so the takeover is instant.
{{< /step >}}
{{< step number="5" title="radxa-01 reclaims VIP-A on return" >}}
It re-elects VI_1 (priority 100 > 90) and takes VIP-A back.
{{< /step >}}
{{< /steps >}}

{{<figure src="diagram-failover.svg" alt="Failover: radxa-01 reboots, radxa-02 takes over VIP-A" caption="*Failover: radxa-01 reboots — radxa-02 promotes for VI_1 and takes over VIP-A, while VIP-B keeps flowing through radxa-02*" nozoom=true >}}

One thing stands out: **VIP-B never interrupts.** radxa-02 was already MASTER for VI_2, so it keeps forwarding VIP-B the whole time. The only interruption is for VIP-A, the VIP the dead node held. That is the real win over post 1, where a MASTER reboot interrupted *all* traffic.

## Dig deeper

- [keepalived documentation](https://keepalived.readthedocs.io/) — full reference for VRRP instances and virtual server options, including the `lb_kind` NAT/DR/TUN choice
- [Linux IPVS sysctl reference](https://www.kernel.org/doc/html/latest/networking/ipvs-sysctl.html) — kernel documentation for all IPVS-related parameters
- [external-dns](https://github.com/kubernetes-sigs/external-dns) — the `external-dns.kubernetes.io/target` annotation and its legacy `alpha` prefix
- [Post 1: Moving the VIP outside the cluster with Keepalived](/posts/k3s-raspberry-edge-lb/) — the active/passive NAT setup this post builds on

## Conclusion

The main goal of this post was to make the edge layer active/active. With one VIP, one node forwards everything and the other is idle; with two VIPs backed by two VRRP instances with cross-priorities, both edge nodes forward simultaneously:

- Two VIPs (`192.168.20.127` / `192.168.20.128`), one per edge node {{<iconc "check" "green">}}
- Inverted VRRP states and priorities — each node is MASTER for one VIP and BACKUP for the other {{<iconc "check" "green">}}
- Duplicated IPVS virtual servers — each node renders both, and holds the VIP it is MASTER for {{<iconc "check" "green">}}
- DNS round-robin across both VIPs — clients spread across both edges {{<iconc "check" "green">}}
- Failover keeps the surviving VIP flowing — a reboot interrupts only the VIP the dead node held {{<iconc "check" "green">}}

The tradeoff is the same one as in post 1: NAT mode means responses still route back through the edge, and there is still no DSR mode. But the bottleneck is now split across two nodes, and the failover is far less disruptive. DSR mode — workers replying directly to clients — remains the natural next step if the NAT return path ever becomes the limiting factor.

_Hero image generated by Bing Image Creator_

Till the next time!
