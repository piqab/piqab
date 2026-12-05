## Hi there 👋

# piqab

[![Open to work](https://img.shields.io/badge/Open%20to%20work-Senior%20Backend%20Engineer-brightgreen?style=flat-square)](mailto:mexanikinet@gmail.com))

**Open to work — Senior Backend Engineer**  
Remote / Hybrid · Europe · CET

I build backend systems, infrastructure tooling, and developer-facing platforms — mostly in **Go**, with a focus on networking, container infrastructure, and self-hosted services. I care about single-binary deployments, clear operational boundaries, and software that stays understandable after the first year.

**Stack:** Go · Kubernetes · Docker / OCI · PostgreSQL · SQLite · Linux networking · CI/CD · Swift · Kotlin · Python  
**Contact:** [Email](mailto:mexanikinet@gmail.com) · [LinkedIn](https://linkedin.com/i) · [Telegram](https://t.me/rufanz)

---

## What I work on

### [nkt](https://github.com/piqab/nkt) — NetKnownsThat
A network and configuration audit tool for Linux hosts. It parses **nginx**, **haproxy**, **Caddy**, **docker/compose**, **podman**, **LXD**, **libvirt**, **iptables**, **ufw**, and **firewalld**, cross-checks the configuration against the live host (`ss`, packet counters, TLS sockets), and reports discrepancies.  
Ships as a **single static Go binary** with an embedded web UI, TUI, scan mode, and a multi-host hub. No Python, no Node, no separate files on the host.

### [rgstr](https://github.com/piqab/rgstr)
A minimalist **OCI/Docker container registry** written in Go. Compatible with `docker push/pull`, `crane`, `skopeo`, and `containerd`. Supports chunked uploads, blob deduplication, cross-repo mounts, pull-through cache, Trivy vulnerability scanning, **PostgreSQL + S3 cluster mode**, LDAP/AD/OIDC, and a Kubernetes operator.  
Single static binary; PostgreSQL and S3 are needed only for high availability.

### [qDnDer](https://github.com/piqab/qDnDer)
An independent **CI service for building Docker images** — self-contained, with its own server, runners, and web UI. No dependency on any Git hosting vendor.  
One Go binary, two modes: control plane and runner. Uses **rootless BuildKit**, supports SQLite or PostgreSQL, HMAC-verified webhooks, and an MCP server for AI agents.

### [ipFeat](https://github.com/piqab/ipFeat)
A macOS routing app for programs, child processes, and domains. Builds IPv4 **sing-box** configurations, applies per-program rules through a managed TUN, and ships as a Swift app with a bundled Go patch.  
Relevant stack: **Swift**, **Go**, macOS networking, PF rules, sing-box.


---

## Stack summary

**Languages:** Go (primary), Swift, Kotlin, Python, JavaScript/TypeScript, C++ (via whisper.cpp fork)  
**Infrastructure:** Linux, Kubernetes, Docker / OCI, BuildKit, systemd, nginx, haproxy, Caddy, iptables / ufw / firewalld, LXD, libvirt, podman  
**Data:** PostgreSQL, SQLite, S3, Redis (indirectly via ecosystem projects)  
**Backend & APIs:** REST, GraphQL, OIDC, LDAP / Active Directory, JWT, HMAC webhooks, MCP  
**Frontend (occasional):** React, Ant Design, Next.js  
**Observability & CI:** GitHub Actions, Trivy, Prometheus-style metrics endpoints, release automation  
**Mobile / Apple:** macOS (Swift), Kotlin (Android / KMP)

---

## Selected forks & side work

- **whisper.cpp** — C/C++ inference for OpenAI Whisper; Apple Silicon, Vulkan, NVIDIA, OpenVINO, WebAssembly, Raspberry Pi.
- **Baileys** — TypeScript/JavaScript WhatsApp Web API.
- **umami** — privacy-focused analytics (Next.js / PostgreSQL / MySQL).
- **subsai** — Whisper-based subtitle generation (Python CLI + web UI).

