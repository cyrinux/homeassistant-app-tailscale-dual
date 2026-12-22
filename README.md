# Home Assistant app: Tailscale Dual

A fork of [`hassio-addons/app-tailscale`](https://github.com/hassio-addons/app-tailscale)
that can run **two tailnets at once**: the upstream (SaaS Tailscale) tailnet in
the host network namespace, plus an optional **headscale** tailnet inside its
own network namespace (`hsnet`).

Useful during a migration from Tailscale SaaS to a self-hosted headscale
server, so both tailnets are reachable from the same Home Assistant host.

## How it works

- The primary tailnet is the upstream app: `tailscaled` in the host netns,
  state in `/data`.
- The second tailnet (`headscale.enabled`) runs a second `tailscaled` inside a
  dedicated `hsnet` network namespace, with:
  - a veth pair (`10.200.0.1/30` host ↔ `10.200.0.2/30` ns),
  - a macvlan `hs-lan0` on the default LAN interface with a dedicated LAN IP
    (`headscale.macvlan_ip`), so headscale peers get direct LAN connections,
  - a host route `100.64.0.0/10` via the namespace, plus nft hairpin NAT so
    host-originated traffic to headscale peers works.
- The add-on's AppArmor profile is widened to allow `ip netns`/veth/macvlan
  creation, and `nftables` is installed in the image.

## Options

| Option | Description |
| --- | --- |
| `headscale.enabled` | Run the second (headscale) tailnet |
| `headscale.login_server` | Headscale control server URL |
| `headscale.authkey` | Pre-auth key used to register |
| `headscale.hostname` | Node hostname on the headscale tailnet |
| `headscale.port` | Fixed UDP port for the headscale tailscaled |
| `headscale.macvlan_ip` | LAN CIDR/IP assigned to the ns macvlan |
| `headscale.advertise_tags` | Tags to advertise |
| `headscale.accept_dns` / `accept_routes` | Tailscale client options |

## Installation

Add this repository as a custom app repository in Home Assistant:

1. Settings → Apps → App store → ⋮ → Repositories
2. Add `https://github.com/cyrinux/homeassistant-app-tailscale-dual`
3. Install **Tailscale Dual**

The fork replaces the upstream `Tailscale` app (stop/remove the upstream app
before starting this one, since both claim the host `tailscale0` and MagicDNS
ports). Copy the upstream app's `tailscaled.state` into this app's `/data` to
keep the existing SaaS login.

## Version updates

The `ARG TAILSCALE_VERSION` in `tailscale_dual/Dockerfile` is updated by
Renovate (`renovate.json`), and images are built/pushed to GHCR by
`.github/workflows/build.yaml`.
