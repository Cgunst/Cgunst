# Cody Gunst

**Information technology (IT) project management | Infrastructure, recovery and artificial intelligence (AI) governance**

Hartford, Wisconsin · [LinkedIn](https://www.linkedin.com/in/cody-gunst/)

I bring small-business operations and IT project experience to infrastructure work. I'm pursuing IT project management roles with a path to IT leadership.

## Recent work

- **GitHub access:** [I replaced my administrator login for agent work](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/limiting-github-access.md). On December 28, 2026, the agent opened a test pull request. GitHub refused the merge.
- **Backup verification:** After the [nightly backup repair](https://github.com/Cgunst/homelab/blob/main/docs/nightly-backup.md), the agent verified all six commit histories. Healthchecks recorded success in the same second the December 20 job finished.

## Selected projects

- **Backup and disaster recovery.** The [December 30 backup check](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md) found recent backups for all 22 monitored guests. In a separate drill, a restored service answered a health check in isolation.
- **Kubernetes recovery.** I spread the control plane across three hosts. The agent stopped one virtual machine at a time and rebuilt one member. The [recovery case](https://github.com/Cgunst/homelab/blob/main/docs/decisions.md#14-one-kubernetes-control-plane-across-three-hosts) separates those tests from physical host failure and a full cluster restore.
- **Monitoring changes.** The collectors agreed on [25 of 25 shared results](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/retiring-root-ssh.md). I kept the original after a [broader comparison](https://github.com/Cgunst/homelab/blob/main/docs/operations-evidence.md#compare-restricted-and-privileged-collectors-fairly) showed what the replacement missed.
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
- **WCTC certificates:** Storage and Virtualization Administrator, Enterprise Support Technician, IT-Security Manager, IT-Security Administrator, and Cisco CCNA.
- **In progress:** CompTIA Security+ · **Roadmap:** CompTIA SecAI+ and ITIL Foundation (Version 5)

## Project guides

- [Vulnerability management lab](https://github.com/Cgunst/vuln-management-lab): see what the December 19 and 26 runs verified, then use a synthetic report to practice prioritizing findings.
- [camera-readonly-mcp](https://github.com/Cgunst/camera-readonly-mcp): how a Model Context Protocol server limits requests to a fixed set of read-only operations.
- [Homelab](https://github.com/Cgunst/homelab): compare the [power-loss dry run](https://github.com/Cgunst/homelab/blob/main/docs/proxmox-ups-monitoring-and-recovery.md) with the [recovery test](https://github.com/Cgunst/homelab/blob/main/docs/backup-and-dr.md). What would you still need to see before relying on either?
- [AI agent operations](https://github.com/Cgunst/ai-agent-ops): see [credential brokering](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/credential-brokering.md), [autonomy tiers](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/autonomy-tiers.md) and the [work-order method](https://github.com/Cgunst/ai-agent-ops/blob/main/docs/work-order-method.md).
