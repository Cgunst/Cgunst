# Cody Gunst

**IT project management | Infrastructure, security, backup/DR and AI-agent governance**

Hartford, Wisconsin · [LinkedIn](https://www.linkedin.com/in/cody-gunst/)

I bring small-business operations and IT project experience to infrastructure work. I'm pursuing IT project management roles with a path to IT leadership.

## Selected homelab results

- Established Proxmox Backup Server coverage for **17 guests across 2 standalone hosts** ([initial coverage check](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md)) after monitoring found no scheduled backup artifacts. Test-restored one container and verified its configuration; application-level restore drills are next.
- Validated a read-only API alternative to root SSH for health monitoring: **25 of 25 shared check statuses matched** in a shadow run. Scheduled verification and key removal remain separate gates.
- Ran a two-layer review gate on AI-agent infrastructure changes (independent AI reviewer plus human approval) that caught 3 privilege-escalation paths before deployment.
- Set **4 startup tiers** for dependent services and added a target-kernel driver check after maintenance exposed a missing Coral TPU module.

## Experience

- **Manager / IT Project Manager, Personalized Products (family-owned custom embroidery and screen printing), Hartford, WI.** Aug 2003 – Oct 2023; occasional consulting since. Helped run business operations and worked with vendors. Provided about 20 years of desktop support and 8+ years of UniFi network administration.
- **IT Intern, RD Technology** · Menomonee Falls, WI · June–September 2026. Served as job-site project point of contact.

## Community

- Member, Hartford Union High School Technology Council (technical subject-matter expert)

## Skills

- **Infrastructure:** Linux, Proxmox VE, VMs and LXC, OPNsense, UniFi, DNS and DHCP
- **Security and IAM:** least privilege, API roles, Infisical machine identities, TLS and PKI
- **Backup and DR:** PBS, ZFS, backup coverage, restore testing and startup dependencies
- **Monitoring:** Checkmk, health collectors, alert verification and shadow comparisons
- **AI-agent operations and governance:** scoped tools, credential brokering and human approvals
- **Project management and documentation:** work orders, change control, vendor coordination and runbooks

## Education and certifications

- **A.A.S., IT–Network Specialist**, Waukesha County Technical College (WCTC) · Oct 2026 · GPA 3.51
- **WCTC technical diploma:** Network Enterprise Administrator
- **WCTC certificates:** Storage and Virtualization Administrator, Enterprise Support Technician, IT-Security Manager, IT-Security Administrator, and Cisco CCNA. The Cisco CCNA certificate is a WCTC college credential, not Cisco's vendor certification.
- **In progress:** CompTIA Security+ · **Roadmap:** CompTIA SecAI+ and ITIL Foundation (Version 5)

## Portfolio

- [Homelab backup and disaster recovery](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md) · [Proxmox UPS monitoring and automated shutdown](https://github.com/Cgunst/homelab/blob/main/docs/proxmox-ups-monitoring-and-recovery.md)
- [AI credential brokering](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/credential-brokering.md) · [Two-layer privilege review](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/privilege-boundary-review.md) · [Retiring root SSH](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/retiring-root-ssh.md)
- [Autonomy tiers](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/autonomy-tiers.md) · [Work-order method](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/work-order-method.md)
- [Read-only camera tools for Model Context Protocol](https://github.com/Cgunst/camera-readonly-mcp): inspect settings over ONVIF or certificate-pinned HTTPS without opening a media stream.
