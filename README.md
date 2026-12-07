# IT Admin Learning Lab

My notes from learning the core tools of IT administration: **identity**, **devices** and **tickets**. Each page explains the concepts with diagrams and the real scenarios I worked through.

```mermaid
flowchart LR
    P["People<br/>Okta · Entra ID"] --- D["Devices<br/>Jamf · Intune"]
    D --- T["Tickets<br/>Jira Service Management"]
    T --- P
```

| Topic | How I learned it | Page |
| --- | --- | --- |
| Okta: identity, SSO, MFA | Hands-on in a free Okta Integrator org | [okta.md](docs/okta.md) |
| Jira Service Management: ticketing | Hands-on in a free IT service desk | [jira-service-management.md](docs/jira-service-management.md) |
| Jamf: Apple device management | Jamf 100 course | [jamf.md](docs/jamf.md) |
| Intune and Entra ID: the Microsoft side | Concepts, mapped to Jamf and Okta | [intune-entra.md](docs/intune-entra.md) |
| Troubleshooting playbook | Common support cases, step by step | [troubleshooting.md](docs/troubleshooting.md) |

## The big picture

```mermaid
flowchart TB
    subgraph Identity
        OK["Okta / Entra ID<br/>who you are, what you can open"]
    end
    subgraph Devices
        JA["Jamf (Mac) / Intune (Windows)<br/>settings, apps, security"]
    end
    subgraph Work
        JI["Jira Service Management<br/>requests, incidents, SLAs"]
    end
    Employee((Employee)) -->|logs in| OK
    Employee -->|uses| JA
    Employee -->|asks for help| JI
    JI -->|IT fixes access| OK
    JI -->|IT fixes the device| JA
```

## Principles I keep coming back to

- **Verify identity first** before any password or MFA reset.
- **Least privilege:** people and admins get only the access they need.
- **Groups over individuals:** access and software come from group membership.
- **Simple checks first,** one change at a time, then document the fix.
- **Deactivate, don't delete** leavers, so history stays for audits.
- **Escalate with details** when something is beyond my scope.

## Apple ↔ Microsoft cheat table

| Job | Apple / independent | Microsoft |
| --- | --- | --- |
| Identity, SSO, MFA | Okta | Entra ID |
| Device management (MDM) | Jamf | Intune |
| Zero-touch setup | Apple Business Manager + ADE | Autopilot |
| Employee app store | Self Service | Company Portal |
| Disk encryption | FileVault | BitLocker |
| Force a check-in | `sudo jamf policy` | Sync |
