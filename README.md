# Alex · Senior Backend Engineer

**Open to interesting projects and collaborations** · Remote · Hybrid · On-site

Backend engineer focused on Go, distributed systems, infrastructure tooling, and developer platforms. I’m always open to conversations about projects that are technically interesting, useful, and built by people who care about what they ship.

## What I’m interested in

- Collaborations on ambitious open-source projects
- Developer tooling, infrastructure, and Go-based systems
- Technical advisory, consulting, or part-time collaborations
- Teams building something genuinely interesting — even if it’s not a standard role

## A note on work

I’m not actively optimizing for a new full-time role, but I’m happy to talk if the project is compelling and the fit is right. If you’re unsure whether it fits, reach out anyway — worst case, we have a good conversation.

## What I work on

### [nkt](https://github.com/piqab/nkt) — NetKnownsThat
A network and configuration audit tool for Linux hosts. It parses nginx, haproxy, Caddy, docker/compose, podman, LXD, libvirt, iptables, ufw, and firewalld, cross-checks the configuration against the live host (ss, packet counters, TLS sockets), and reports discrepancies. Ships as a single static Go binary with an embedded web UI, TUI, scan mode, and a multi-host hub. No Python, no Node, no separate files on the host.

### [rgstr](https://github.com/piqab/rgstr)
A minimalist OCI/Docker container registry written in Go. Compatible with docker push/pull, crane, skopeo, and containerd. Supports chunked uploads, blob deduplication, cross-repo mounts, pull-through cache, Trivy vulnerability scanning, PostgreSQL + S3 cluster mode, LDAP/AD/OIDC, and a Kubernetes operator. Single static binary; PostgreSQL and S3 are needed only for high availability.

### [qDnDer](https://github.com/piqab/qDnDer)
An independent **CI service for building Docker images** — self-contained, with its own server, runners, and web UI. No dependency on any Git hosting vendor.  
One Go binary, two modes: control plane and runner. Uses **rootless BuildKit**, supports SQLite or PostgreSQL, HMAC-verified webhooks, and an MCP server for AI agents.

## Stack

**Languages:** Go, Swift, Kotlin, Python  
**Infrastructure:** Kubernetes, Docker, Linux networking  
**Data:** PostgreSQL, SQLite

## Contact

- Telegram: [@diployer](https://t.me/diployer)
