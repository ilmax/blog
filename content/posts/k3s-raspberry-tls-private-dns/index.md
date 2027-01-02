---
title: "K3s on Raspberry Pi — Public TLS certificates with a private DNS (Technitium, external-dns, cert-manager)"
seoTitle: "Let's Encrypt TLS for a private homelab domain: split-horizon DNS with Technitium, external-dns RFC2136 and cert-manager DNS-01"
description: "Get real Let's Encrypt certificates for services that are only reachable on your LAN: cert-manager solves DNS-01 through your registrar, while external-dns publishes the A records to a private Technitium DNS server over RFC2136."
date: 2027-01-02T12:00:00+01:00
draft: true
series: ["K3s on Raspberry PI"]
series_order: 8
tags: ["Kubernetes", "K3s", "cert-manager", "external-dns", "technitium", "dns", "tls", "letsencrypt", "homelab", "tutorial"]
---

{{< lead >}}
A recent post on Reddit about getting real TLS certificates for a homelab made me realise I had never written down how I do it. I want valid, publicly trusted TLS certificates on services that nobody outside my home network can reach, and I don't want a single internal hostname to leak into public DNS. This first part wires up the Kubernetes side: **external-dns** writes the records into a private **Technitium** server, while **cert-manager** gets the certificates from Let's Encrypt using the public DNS of my domain registrar.
{{< /lead >}}

## Background

In the [TLS post](/posts/k3s-raspberry-tls/) and the [ExternalDNS post](/posts/k3s-raspberry-dns/) both cert-manager and external-dns talked to the same provider, Cloudflare. That is the easiest setup, but it has a side effect that bothered me: every service ends up as a public `A` record pointing to a private IP address. Nothing is exploitable, but anyone can list my internal hostnames and see my network layout.

What I wanted instead:

- Certificates issued by Let's Encrypt, so every device trusts them with no custom CA to install
- Internal hostnames that resolve **only** inside my network
- Everything automated from Kubernetes, no manual record or certificate

The trick is that those two things live in two different places, and they don't need to know about each other.

{{< alert icon="circle-info" >}}
Throughout the post I use `example.com` as a stand-in for my real domain, and `192.168.0.127` as the address of the cluster gateway. Replace both with your own values.
{{< /alert >}}

## The idea: split-horizon DNS

The same domain name exists in two DNS servers, each with a different content:

| | Public zone (registrar) | Private zone (Technitium) |
|---|---|---|
| Who can query it | Everyone | Only clients on my network |
| What it contains | Nothing, but a temporary `_acme-challenge` TXT record while a certificate is issued | The `A` records of my services, plus a few static ones |
| Who writes to it | cert-manager, through the registrar API | external-dns, through RFC2136 dynamic updates |

Clients on my network use Technitium as their resolver. Since Technitium is authoritative for `example.com`, it answers `app.example.com` with a private IP and never asks the internet. From the outside, the same name simply doesn't exist.

{{<figure src="diagram-split-horizon.svg" alt="Split-horizon DNS architecture" caption="*Two zones with the same name: external-dns owns the private one, cert-manager only touches the public one*" nozoom=true >}}

The important point is that Let's Encrypt never needs to reach my network. With the DNS-01 challenge it only has to read a TXT record from the **public** DNS, which is the reason this setup works.

## Part 1: external-dns writes to Technitium

### Why RFC2136

external-dns supports many providers, and for Technitium the one that fits is the generic [RFC2136](https://datatracker.ietf.org/doc/html/rfc2136) provider. RFC2136 defines *dynamic updates*: a client sends a signed DNS message that adds or removes records in a zone. Technitium supports it natively, so there is no webhook or sidecar to run, and the updates are authenticated with a **TSIG** key, a shared secret used to sign every request.

{{<figure src="diagram-external-dns.svg" alt="external-dns to Technitium" caption="*external-dns lists the zone through AXFR and then sends signed dynamic updates*" nozoom=true >}}

### Configure the Technitium zone

Technitium needs four things: a primary zone, a TSIG key, permission for dynamic updates and permission for zone transfers. You can click them together in the web console or, like I do, describe them with OpenTofu.

{{< tabs >}}
{{< tab label="Web console" >}}
{{< steps >}}
{{< step number="1" title="Create the zone" >}}
Create a **Primary** zone called `example.com`.
{{< /step >}}
{{< step number="2" title="Create the TSIG key" >}}
In *Settings → TSIG* add a key named `external-dns` with algorithm `hmac-sha256` and copy the generated secret.
{{< /step >}}
{{< step number="3" title="Allow dynamic updates" >}}
In the zone options set the dynamic updates policy to the *specified network ACL* and add the subnet your cluster nodes live in.
{{< /step >}}
{{< step number="4" title="Allow zone transfers" >}}
In the same zone, allow transfers to that subnet and select the `external-dns` TSIG key.
{{< /step >}}
{{< /steps >}}
{{< /tab >}}
{{< tab label="OpenTofu" >}}
This is what I use, with the community [`darkhonor/technitium`](https://github.com/darkhonor/terraform-provider-technitium) provider:

```hcl
resource "technitium_zone" "this" {
  name = "example.com"
  type = "Primary"

  # external-dns updates this zone from the node subnet, signed with the TSIG key below
  dynamic_update             = "UseSpecifiedNetworkACL"
  dynamic_update_network_acl = ["192.168.0.0/24"]

  # external-dns lists the zone with AXFR, without it it can never update or delete records
  allow_transfer               = ["192.168.0.0/24"]
  zone_transfer_tsig_key_names = [technitium_tsig_key.external_dns.key_name]
}

resource "technitium_tsig_key" "external_dns" {
  key_name  = "external-dns"
  algorithm = "hmac-sha256"
}
```

The provider generates the shared secret, so it can be read from `technitium_tsig_key.external_dns.shared_secret` and written straight to your secret store, no copy and paste.
{{< /tab >}}
{{< /tabs >}}

The last two settings are not optional. external-dns needs to know which records already exist in the zone before it can update or delete them, and with RFC2136 the only way to read them is a zone transfer (AXFR). Without it, external-dns can create records but never updates or cleans them up.

### Install external-dns

The TSIG key is the only secret involved, and it must never end up in a values file or in Git. The chart reads it from a Kubernetes secret with two keys: `key_name` and `secret`.

{{< tabs >}}
{{< tab label="kubectl" >}}
The quickest way, good enough to try things out:

```sh
kubectl create namespace external-dns
kubectl create secret generic technitium-tsig -n external-dns \
  --from-literal=key_name=external-dns \
  --from-literal=secret=[YOUR_TSIG_SECRET]
```
{{< /tab >}}
{{< tab label="External Secrets + Vault" >}}
This is what I run. The TSIG secret lives in Vault and the External Secrets Operator syncs it, so the only thing in Git is a pointer to it:

```yml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: technitium-tsig
  namespace: external-dns
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault            # a SecretStore pointing to your Vault
    kind: SecretStore
  target:
    name: technitium-tsig
    creationPolicy: Owner
  dataFrom:
    - extract:
        key: external-dns/technitium-tsig   # holds key_name and secret
```
{{< /tab >}}
{{< /tabs >}}

Then the Helm values. Compared to the Cloudflare configuration of the [previous post](/posts/k3s-raspberry-dns/) only the provider section changes, and notice that the secret is only ever referenced, never written:

```yml
# external-dns-values.yml
provider:
  name: rfc2136
txtOwnerId: external-dns
policy: sync                            # also delete records when the resource is gone
env:
  - name: EXTERNAL_DNS_RFC2136_TSIG_KEYNAME
    valueFrom:
      secretKeyRef:
        name: technitium-tsig
        key: key_name
  - name: EXTERNAL_DNS_RFC2136_TSIG_SECRET
    valueFrom:
      secretKeyRef:
        name: technitium-tsig
        key: secret
extraArgs:
  - --rfc2136-host=192.168.0.251        # the Technitium DNS address (port 53, not the web console)
  - --rfc2136-port=53
  - --rfc2136-zone=example.com
  - --rfc2136-tsig-secret-alg=hmac-sha256
  - --rfc2136-axfr                      # read the zone through AXFR, required to update and delete records
  - --domain-filter=example.com
sources:
  - gateway-httproute
  - service
enableGatewayListenerSets: true         # resolve routes attached to a ListenerSet (see the ListenerSet section below)
```

```sh
helm upgrade --install external-dns external-dns/external-dns \
  --values external-dns-values.yml -n external-dns
```

{{< alert icon="triangle-exclamation" >}}
Both the updates and the zone transfer use port 53 over **TCP and UDP**. If you use a `NetworkPolicy` (or a `CiliumNetworkPolicy`) to limit egress, allow both protocols towards Technitium or the AXFR will silently time out.
{{< /alert >}}

### Verify the records

Deploy anything with a hostname, for example an `HTTPRoute` for `app.example.com` attached to your gateway, and watch the external-dns logs. After a few seconds the record is in Technitium and resolves from your network:

```sh
dig +short app.example.com @192.168.0.251
192.168.0.127
192.168.0.128
```

You get two addresses because my gateway is published on two virtual IPs, more on that in the ListenerSet section below.

Ask the same question to a public resolver and you get `NXDOMAIN`, which is exactly what we want:

```sh
dig +short app.example.com @1.1.1.1
```

## Part 2: cert-manager uses the public DNS

cert-manager is installed as in the [TLS post](/posts/k3s-raspberry-tls/), with the Cloudflare API token in a secret, so I won't repeat it. Here I only want to cover what's different in a split-horizon setup, which is one line, but a very important one.

{{<figure src="diagram-dns01-flow.svg" alt="DNS-01 challenge with split-horizon DNS" caption="*The whole challenge happens in the public zone, Technitium is never involved*" nozoom=true >}}

### The self-check trap

Before telling Let's Encrypt that the challenge is ready, cert-manager performs a *self-check*: it queries DNS to make sure the TXT record is visible. By default it uses the resolvers of the cluster, and in my network the resolver is Technitium. Technitium is authoritative for `example.com`, it has no `_acme-challenge` record, and so it answers with `NXDOMAIN`. cert-manager waits for a record that will never appear there, and the certificate stays `Pending` forever, even though the record is perfectly fine in the public zone.

The fix is to tell the solver to use public resolvers for the self-check:

```yml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-dns01-production-issuer
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: mail@mail.com
    privateKeySecretRef:
      name: letsencrypt-dns01-production-private-key
    solvers:
      - dns01:
          nameservers:          # self-check through public resolvers, not the private Technitium
            - 1.1.1.1:53
            - 1.0.0.1:53
          cloudflare:
            email: mail@mail.com
            apiTokenSecretRef:
              name: cloudflare-api-key
              key: api-key
```

The `nameservers` field is set per solver, so it only affects the DNS-01 challenge and doesn't change how the rest of the cluster resolves names.

{{< alert icon="lightbulb" >}}
If you prefer to configure it globally, the same result can be achieved with the cert-manager controller flags `--dns01-recursive-nameservers=1.1.1.1:53` and `--dns01-recursive-nameservers-only`.
{{< /alert >}}

### Gateway and ListenerSet in a nutshell

I use the Gateway API, and there are two resources that matter here.

- **Gateway**: the entry point of the cluster. It owns the IP address and it's normally managed by whoever runs the platform, in my case a single `Gateway` in the `gateway-system` namespace.
- **ListenerSet**: a set of extra listeners that **attach to an existing Gateway**, but live in a different namespace, next to the application that uses them.

Without a `ListenerSet`, every new hostname means editing the shared `Gateway` to add a listener and a certificate, so everybody's apps end up in one manifest and the Gateway needs a `certificateRefs` pointing to secrets in other namespaces. With a `ListenerSet`, each application brings its own listener, hostname and certificate, and the Gateway doesn't change. The only thing the platform owner decides is *which namespaces* are allowed to attach:

```yml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main
  namespace: gateway-system
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-dns01-production-issuer   # issues the certificate of the anchor listener
    # The addresses published in Technitium: the two keepalived VIPs of the active/active edge,
    # not the node IPs. With a single VIP or node, list just that one address.
    external-dns.kubernetes.io/target: "192.168.0.127,192.168.0.128"
spec:
  gatewayClassName: cilium
  allowedListeners:
    namespaces:
      from: Selector
      selector:
        matchExpressions:
          - key: kubernetes.io/metadata.name
            operator: In
            values: [app]          # namespaces allowed to attach a ListenerSet, replace "app" with your own rules
  # A Gateway must have at least one listener (spec.listeners has minItems: 1), so this single
  # HTTPS listener exists only to keep the Gateway valid. Port 80 is never opened, and the
  # listeners of the applications are added by their ListenerSets.
  listeners:
    - name: anchor
      port: 443
      protocol: HTTPS
      hostname: gateway.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - name: gateway-tls
      allowedRoutes:
        namespaces:
          from: Same                # gateway-system has no routes, so nothing uses this listener
```

Since nothing listens on port 80, plain HTTP requests simply get a connection refused, and there's no redirect route to maintain.

{{< alert icon="triangle-exclamation" >}}
You can't leave `spec.listeners` out: it is required and needs at least one entry, even in the Gateway API v1.5 CRDs. Dropping that minimum has been discussed, but it isn't there yet. Hence the `anchor` listener above.
{{< /alert >}}

{{< alert icon="circle-info" >}}
`ListenerSet` is recent in the Gateway API, so check that your Gateway API CRDs and your controller support it. cert-manager needs it enabled too: set `config.enableGatewayAPI: true`, `config.enableGatewayAPIListenerSet: true` and the `ListenerSets` feature gate in the Helm values.
{{< /alert >}}

### One certificate per application

Now the application. The `ListenerSet` carries the cert-manager annotation, so cert-manager sees the listener, asks the issuer for a certificate for its `hostname` and stores it in the secret named in `certificateRefs`. The route then attaches to that listener:

{{< tabs >}}
{{< tab label="ListenerSet" >}}
```yml
apiVersion: gateway.networking.k8s.io/v1
kind: ListenerSet
metadata:
  name: app
  namespace: app
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-dns01-production-issuer
spec:
  parentRef:
    name: main
    namespace: gateway-system
  listeners:
    - name: websecure
      port: 443
      protocol: HTTPS
      hostname: app.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - name: app-tls          # cert-manager creates and renews this secret
      allowedRoutes:
        namespaces:
          from: Same
```
{{< /tab >}}
{{< tab label="HTTPRoute" >}}
```yml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app
  namespace: app
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: ListenerSet
      name: app
      sectionName: websecure
  hostnames:
    - app.example.com            # external-dns publishes this name in Technitium
  rules:
    - backendRefs:
        - name: app
          port: 80
```
{{< /tab >}}
{{< /tabs >}}

The `hostnames` of the route are what external-dns reads to create the A record, and the address comes from the `target` annotation of the `Gateway`. The same hostname is what cert-manager requests the certificate for, so the DNS record and the certificate always stay in sync, with no extra resource to maintain.

{{<figure src="diagram-listenerset.svg" alt="Gateway, ListenerSet and cert-manager" caption="*The ListenerSet attaches the app to the shared Gateway, and cert-manager turns its listener into a certificate*" nozoom=true >}}

The two addresses in the Gateway `target` annotation are the VIPs of the edge layer I described in [the active/active load balancer post](/posts/k3s-raspberry-edge-lb-active-active/).

{{< alert icon="lightbulb" >}}
If you don't use the Gateway API, a plain `Certificate` resource like the ones in the [TLS post](/posts/k3s-raspberry-tls/) works just as well.
{{< /alert >}}

Check that it's issued:

```sh
kubectl get certificate -n app
NAME      READY   SECRET    AGE
app-tls   True    app-tls   62s
```

And finally from a machine on the network:

```sh
curl -sv https://app.example.com 2>&1 | grep -E "subject:|issuer:"
*  subject: CN=app.example.com
*  issuer: C=US; O=Let's Encrypt; CN=R11
```

A trusted certificate, on a name that only exists inside my network.

## Troubleshooting

{{< accordion mode="collapse" >}}
{{< accordionItem title="Certificate stuck in Pending, the challenge says the propagation check failed" icon="circle-question" >}}
This is the self-check trap above. Compare `dig TXT _acme-challenge.app.example.com @192.168.0.251` (empty) with the same query against `@1.1.1.1` (the token), and set the solver `nameservers`.
{{< /accordionItem >}}
{{< accordionItem title="Records are created, but never updated or deleted" icon="circle-question" >}}
That's the zone transfer. Make sure `--rfc2136-axfr` is set, that Technitium allows transfers to the cluster subnet with the TSIG key, and that TCP port 53 is reachable.
{{< /accordionItem >}}
{{< accordionItem title="external-dns logs NOTAUTH or REFUSED" icon="circle-question" >}}
The TSIG key name, algorithm or secret doesn't match, or the pod's source IP isn't in the dynamic update ACL. With pod networking the source address may be the node's, depending on your CNI.
{{< /accordionItem >}}
{{< accordionItem title="Some clients still see the name as missing" icon="circle-question" >}}
They are using a resolver that doesn't go through Technitium (a DoH setting in the browser, a public DNS on the device). Split-horizon only works for clients that ask the private server.
{{< /accordionItem >}}
{{< /accordion >}}

## What's next

This part only covers the apps running in Kubernetes. The same Technitium and the same registrar can also serve the machines outside the cluster (the DNS server itself, Vault, the NAS...), which need certificates too but have no controller to request them. That's for part 2.
