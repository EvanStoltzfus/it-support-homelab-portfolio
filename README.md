IT Support & Home Lab Portfolio

Hands-on documentation of identity administration, ticketing workflows, and cross-platform troubleshooting. Built to demonstrate practical Tier 1/Tier 2 support skills with reproducible configs, scripts, and verification screenshots.

## Environment Overview
- **Identity & Directory:** Windows Server 2025 DC, Active Directory, Group Policy, Microsoft Entra ID
- **ITSM / Ticketing:** Jira Service Management (custom queues, SLAs, knowledge base)
- **Virtualization & OS:** VMware Fusion / UTM, Windows 11 Client, macOS
- **Tools & Utilities:** PowerShell, Event Viewer, SFC/DISM, SMB file sharing

---

## Project 1 — Hybrid Identity & Active Directory Lab
- **Goal:** Build a realistic corporate directory environment to practice user lifecycle management, access control, and hybrid identity concepts.
- **What I Built:**
  - Deployed a Windows Server 2025 Domain Controller joined to a Windows 11 client with a structured Organizational Unit (OU) hierarchy.
  - Automated bulk user provisioning with a PowerShell script importing from CSV (`scripts/bulk-user-import.ps1`).
  - Configured account unlock workflows and Group Policy Objects (GPOs) alongside Microsoft Entra ID Applied Skills labs.
- **Screenshots:**
  - `![OU Structure](<img width="750" height="524" alt="Screenshot 2026-12-18 at 2 51 06 PM" src="https://github.com/user-attachments/assets/49c9f5eb-e380-4a64-b26e-8631f02f9b87" />
screenshots/ad-ou-structure.png)`
  - `![PowerShell Import Output](<img width="1109" height="623" alt="Screenshot 2026-12-18 at 2 47 13 PM" src="https://github.com/user-attachments/assets/971de854-83b8-4e63-a102-b57436b87ee8" />
screenshots/ps-bulk-import.png)`

---

## Project 2 — Jira Service Management Internal IT Portal
- **Goal:** Simulate an internal help desk to practice queue triage, SLA tracking, escalation notes, and self-service documentation.
- **What I Built:**
  - Configured custom IT support queues and SLA timers for common request and incident types.
  - Documented 5 worked tickets demonstrating clean Tier 2 escalation hygiene (impact, steps tried, logs gathered, root cause hypothesis).
  - Authored 2 end-user Knowledge Base (KB) articles to deflect repetitive tickets.
- **Screenshots:**
  - `![JSM Queues and SLAs](screenshots/jsm-queues-sla.png)`
  - `![Worked Ticket Escalation](screenshots/jsm-ticket-example.png)`

---

## Project 3 — Cross-Platform Windows 11 + macOS Troubleshooting & Network Isolation
- **Goal:** Practice diagnosing OS, permissions, and connectivity issues across mixed macOS and Windows environments.
- **What I Built:**
  - Virtualized Windows 11 alongside macOS using VMware Fusion / UTM for side-by-side testing.
  - Resolved NTFS permission issues, analyzed failures in Event Viewer, and repaired system files using `SFC` and `DISM`.
  - Applied a 6-Step Network Isolation methodology and configured SMB cross-OS file sharing.
- **Screenshots:**
  - `![SMB Cross-OS Sharing](screenshots/smb-sharing.png)`
