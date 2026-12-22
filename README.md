# Enoque Caide | Orfiste

**Systems, Linux Infrastructure, Operational Security & Backend Software Engineer**
Brazil (Remote / Worldwide &middot; UTC-3) &middot; [orfiste.com](https://orfiste.com) &middot; [contact@orfiste.com](mailto:contact@orfiste.com) &middot; [github.com/orfiste](https://github.com/orfiste) &middot; LinkedIn *(coming soon)*

---

I design, harden, and operate lean production platforms &mdash; bridging **Linux infrastructure, cloud edge security, and reliable backend systems** in TypeScript and Python.

### What I Build & Operate

- **Linux Infrastructure & Cloud Operations:** VPS hardening, Nginx reverse proxies (`HTTP 444` default drops, unbuffered streaming), Cloudflare `Full (strict)` Origin CA, private R2 zero-egress storage, PM2 multi-environment isolation, and verified PostgreSQL disaster recovery.
- **Operational Security & Hardening:** Least-privilege access, default-deny `ufw`, full-disk `LUKS2` + `Btrfs`/`Snapper` boot rollback, role-split `Ed25519` SSH keys, `KeePassXC`, `Tailscale` WireGuard mesh, disposable `KVM/QEMU` labs, and `SPF/DKIM/DMARC` (`p=reject`).
- **Backend & Full-Stack Engineering:** Domain-driven modular monoliths in TypeScript/Next.js and Python/Flask, strict multi-tenant PostgreSQL 16 modeling, microsecond SQL profiling, RFC 7233 `HTTP 206` streaming, WebSockets, and automated unit/integration/E2E gates.

---

### Selected Architecture Highlights (Sanitized Case Studies)

| Area | Highlight | Verified Outcome |
| :--- | :--- | :--- |
| **Multi-Tenant SaaS & Cloud Ops** | 13-module acyclic monolith (Next.js, TypeScript, Prisma, PG16), 4 custom ESLint AST rules, private R2, Cloudflare `Full (strict)` | `20/33` tenant-scoped models &middot; SQL `24 -> 3` / `18 -> 5` / `11 -> 5` (`µs` profiled) &middot; `148/148` tests + Playwright E2E &middot; DR restore: `34` tables in `~3.8 s` &middot; `DMARC p=reject` |
| **Python Streaming & Isolated Envs** | Flask 3.1 + Waitress (`48` threads / `500` conns) + PG16, `proxy_buffering off` `HTTP 206` L1/L2 cache, `wss://`, isolated PM2 `prod`/`staging` | `1,800-3,400 ms -> 12-28 ms` avg latency &middot; `~3,300 KB -> <45 KB` initial payload &middot; `~1,200 MB -> ~85 MB` RAM &middot; `<80 ms` seek &middot; `53` audited routes |
| **Hardened Workstation & KVM Lab** | Arch Linux + Hyprland, `LUKS2`, `Btrfs` + `Snapper`/`grub-btrfs`, `ufw` default-deny, `Ed25519` role-split SSH, `Tailscale`, `KVM/QEMU` (`edk2-ovmf`) | `0` public inbound ports &middot; `7/7` `SHA-256` migration checks &middot; `0` Hyprland config errors &middot; disposable security/systems VMs |
| **Engineering Governance (Model 2)** | Physical separation of product code and private governance via `.git/info/exclude` symlinks, agent-portable rules, declarative `sync.json` | `0` leaked symlinks in shared `.gitignore`/PRs &middot; `4` structural repos &middot; `2+` coding-agent runtimes &middot; deterministic post-edit gates |

Full bilingual (EN/PT) write-ups and architecture diagrams: **[orfiste.com](https://orfiste.com)**

---

### Core Stack

- **Systems & Virtualization:** Arch Linux, Ubuntu/Debian, systemd, Hyprland, `LUKS2`, `Btrfs`, `Snapper`, `KVM/QEMU`, `libvirt`, `edk2-ovmf`, Docker
- **Cloud, Edge & Security:** Nginx, Cloudflare (`DNS`, `Origin CA`, `Full strict`, `R2`), `Tailscale`, `ufw`, OpenSSH (`Ed25519`), `KeePassXC`, `SPF/DKIM/DMARC`
- **Backend & Data:** TypeScript (`strict`), Node.js, Next.js (App Router), React, Python 3, Flask 3.1, Waitress WSGI, PostgreSQL 16, Prisma ORM, SQLAlchemy, Zod, FFmpeg
- **Quality & Tooling:** Playwright E2E, unit/integration testing, ESLint AST enforcement, Bash, PM2, Git, Conventional Commits

---

*Open to remote DevOps, Linux infrastructure, operational security, and backend/full-stack roles worldwide (English & Portuguese).*
