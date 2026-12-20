# Cody Gunst

**Information technology (IT) project management | Infrastructure, recovery and artificial intelligence (AI) governance**

Hartford, Wisconsin · [LinkedIn](https://www.linkedin.com/in/cody-gunst/)

I bring small-business operations and IT project experience to infrastructure work. I'm pursuing IT project management roles with a path to IT leadership.

## Recent work

- **Change control:** [Running an AI agent through unattended work orders](https://github.com/Cgunst/ai-agent-ops/blob/e941d9436a8e/docs/unattended-work-orders.md), with a sample order and the decisions I kept for review.
- **Systems administration:** [Repairing a nightly GitHub backup](https://github.com/Cgunst/homelab/blob/887a506f3cee/docs/nightly-backup.md) and [testing backup age limits, model routing and collector coverage](https://github.com/Cgunst/homelab/blob/887a506f3cee/docs/operations-evidence.md).

## Selected projects

- **Backup and disaster recovery.** The [initial coverage check](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md) confirmed 17 guest backup groups across two standalone hosts. A test restore verified one container’s configuration, not application recovery.
- **Kubernetes recovery.** I tested single-node outages and rebuilt one node. The [recovery case](https://github.com/Cgunst/homelab) distinguishes those tests from a full cluster restore.
- **Monitoring changes.** A [parallel run](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/retiring-root-ssh.md) matched 25 of 25 shared check statuses. Scheduled validation and final cutover are unverified in that record.
- **Change control.** I required independent review before deployment. The [review caught three privilege-escalation paths](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/privilege-boundary-review.md), and I checked the installed build before accepting the test results.
- **Power-loss planning.** A timer simulation and shutdown dry run tested the control logic. The [outage checklist](https://github.com/Cgunst/homelab/blob/main/docs/proxmox-ups-monitoring-and-recovery.md) separates those results from physical recovery, which remains unverified in the case study.

## Experience

- **Manager / IT Project Manager, Personalized Products (family-owned custom embroidery and screen printing), Hartford, WI.** Aug 2003 – Oct 2023; occasional consulting since. Helped run business operations and worked with vendors. Provided about 20 years of desktop support and 8+ years of UniFi network administration.
- **IT Intern, RD Technology** · Menomonee Falls, WI · June–September 2026. Served as job-site project point of contact.

## Community

- Member, Hartford Union High School Technology Council (technical subject-matter expert)

## Skills

- **Infrastructure:** Linux, Proxmox Virtual Environment, virtual machines, Linux containers, OPNsense, UniFi, name resolution and dynamic addressing
- **Security and identity management:** least privilege, Infisical machine identities, certificate management and public key infrastructure
- **Backup and disaster recovery:** Proxmox Backup Server, ZFS, backup coverage, restore testing and startup dependencies
- **Monitoring:** Checkmk, health collectors, alert verification and shadow comparisons
- **AI-agent operations and governance:** scoped tools, credential brokering and human approvals
- **Project management and documentation:** work orders, change control, vendor coordination and runbooks

## Education and certifications

- **A.A.S., IT–Network Specialist**, Waukesha County Technical College (WCTC) · Oct 2026 · GPA 3.51
- **WCTC technical diploma:** Network Enterprise Administrator
- **WCTC certificates:** Storage and Virtualization Administrator, Enterprise Support Technician, IT-Security Manager, IT-Security Administrator, and Cisco CCNA. The Cisco CCNA certificate is a WCTC college credential, not Cisco's vendor certification.
- **In progress:** CompTIA Security+ · **Roadmap:** CompTIA SecAI+ and ITIL Foundation (Version 5)

## Project guides

- [Vulnerability management lab](https://github.com/Cgunst/vuln-management-lab): use a synthetic report to decide which findings warrant investigation before scheduling maintenance.
- [Homelab](https://github.com/Cgunst/homelab): compare the [power-loss dry run](https://github.com/Cgunst/homelab/blob/main/docs/proxmox-ups-monitoring-and-recovery.md) with the [recovery test](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md). What would you still need to see before relying on either?
- [AI agent operations](https://github.com/Cgunst/ai-agent-ops): see [credential brokering](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/credential-brokering.md), [autonomy tiers](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/autonomy-tiers.md) and the [work-order method](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/work-order-method.md).
