# 0001. Decide how public browsers reach the stack before installing it

- **Status:** proposed
- **Date:** 2026-12-26
- **Affects:** Proxy, Public web surfaces, PostHog, Site visitor

## Context

Browsers on public sites must be able to send events, so capture needs an HTTPS address on the internet (hub docs/adr/0032-posthog-self-hosted-on-xe.md:48). The settings assume that Caddy answers on a real hostname whose DNS points at the host and gets a certificate from Let's Encrypt (.env.example:6-8). The planned host is a home node that runs rootless Podman (README.md:11). There, a container cannot bind a port below 1024 (hub projects/fleet-infra/hardware/runbooks/steamos-containers/README.md:74), and nothing on the node may listen on the LAN without a token (hub _data/ports.yml:281-288). The stack as written would therefore be unreachable, or would open the home network with its admin page on the same address as capture. Hub issue #1371 tracks networking and has no recorded answer in this repository.

## Options

- A named Cloudflare tunnel that forwards only the capture and replay paths. The PostHog page stays on loopback.
- Run the stack on a cloud virtual machine with ports 80 and 443 open.
- Use PostHog Cloud for public sites, which ADR 0032 keeps as an option, and do not install the stack.

## Decision

Take the first option if the stack stays on the node. The hub already runs cloudflared for its MCP server, so the tool and its runbook exist. It needs no open port and keeps the admin page off the internet. If the platform check of #1369 fails, take the third option rather than the second, because it costs nothing to run.

## Consequences

Only event capture is public. Certificates move from Caddy to the tunnel, so TLS_BLOCK and the DOMAIN note change. Analytics then depend on Cloudflare and on the home connection, which the sites already have to tolerate.
