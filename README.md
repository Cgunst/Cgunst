# Cody Gunst

Network and systems administration candidate based in Hartford, Wisconsin.

## Background

- **A.A.S., IT – Network Specialist**, Waukesha County Technical College (WCTC), October 2026 · GPA 3.51
- **WCTC credentials:** Network Enterprise Administrator (Technical Diploma); Storage and Virtualization Administrator, Enterprise Support Technician, IT-Security Manager, IT-Security Administrator, and Cisco CCNA (Certificates).
- **IT Intern, RD Technology** (managed services provider), Menomonee Falls, WI · June–September 2026: Chromebook fleet administration in Google Admin Console, low-voltage cabling at client sites, and job-site project point of contact.
- **Volunteer IT & network manager** for a multi-tenant community center, since April 2025: installed 10+ UniFi access points, replaced the core switch, and designed a seven-network segmentation plan that is now being rolled out — see the [technology & AV project plan](https://github.com/Cgunst/tcc-projects) I wrote for its committee and donors.
- **Hartford Union High School Technology Council** member (since November 2026): technical subject-matter input on the district's technology use policy.
- **Manager / IT Project Manager, family-owned custom embroidery and screen printing business** (12 employees), Hartford, WI · 2003–2023, still consulting: about 20 years of desktop support and 8+ years running the company's UniFi network.
- **On-premise CRM/ERP for the family business** (in progress, my own initiative): Next.js, Prisma, PostgreSQL, built to capture 30 years of job history now on handwritten cards. Private repo.

**Next certification:** CompTIA Security+ (in progress). On the roadmap after that: CompTIA SECAI+ and ITIL 5 Foundations.

**Looking for:** network administration, systems administration, and IT project roles, with a long-term aim of IT leadership.

## Projects

- **[tcc-projects](https://github.com/Cgunst/tcc-projects)**: public project plan and funding page for a community center's technology & AV upgrades (priorities, estimates, and plain-language rationale for a non-technical committee), served live at [cgunst.github.io/tcc-projects](https://cgunst.github.io/tcc-projects/).

## Homelab

My practice environment is two Proxmox VE hosts behind an OPNsense firewall plus an off-site node, with Checkmk monitoring, a private certificate authority for internal TLS, a self-hosted secrets manager, and a Talos Kubernetes proof of concept managed through GitOps. Service credentials now come from the secrets manager through per-service machine identities fetched at startup, and web services run behind a reverse proxy with a publicly trusted wildcard certificate on my own domain.

- **[homelab](https://github.com/Cgunst/homelab)**: architecture, decision records, and runbooks.
- **[ai-agent-ops](https://github.com/Cgunst/ai-agent-ops)**: how I run a self-hosted AI agent under written work orders, with human-only steps for risky changes.

**Skills in practice:** Proxmox VE, LXC/VMs, Linux administration, OPNsense, UniFi, VLAN design, Pi-hole/Unbound DNS, Checkmk, internal PKI, Caddy reverse proxy, ACME DNS-01 / Let's Encrypt, DNSSEC and CAA, SNMPv3, Tailscale access policies, per-service machine identities, Kubernetes (Talos), OpenTofu, Flux GitOps, secrets management (Infisical), backup restore drills, Windows Server/Active Directory (coursework), local LLM inference.

**LinkedIn:** [linkedin.com/in/cody-gunst](https://www.linkedin.com/in/cody-gunst/)
