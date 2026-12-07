# Troubleshooting playbook

My default method for any support case:

```mermaid
flowchart LR
    A["Clarify<br/>what, since when,<br/>one user or many?"] --> B["Check what changed"]
    B --> C["Quick wins<br/>restart, reconnect"]
    C --> D["Isolate<br/>hardware → OS → network<br/>→ account → app"]
    D --> E["Fix + verify<br/>with the user"]
    E --> F["Document<br/>in the ticket"]
    D -.->|beyond my scope| G["Escalate<br/>with what I tried"]
```

## Wi-Fi connected, but no websites

```mermaid
flowchart TB
    S{"Others affected?"} -->|yes| N["Network issue → escalate, inform people"]
    S -->|no| IP["ipconfig: address starts with 169.254?"]
    IP -->|yes| R["No DHCP lease → renew / rejoin Wi-Fi"]
    IP -->|no| P1{"ping 8.8.8.8 works?"}
    P1 -->|no| GW["Check gateway, Wi-Fi, cable"]
    P1 -->|yes| P2{"ping google.com works?"}
    P2 -->|no| DNS["DNS problem → ipconfig /flushdns, check DNS"]
    P2 -->|yes| BR["Browser, proxy or VPN issue"]
```

## Slow laptop / frozen app

1. Force quit the frozen app (Mac: Cmd + Option + Esc, Windows: Task Manager).
2. Check CPU and memory (Activity Monitor / Task Manager).
3. Check free disk space: a full disk leaves no room for swap.
4. Install pending OS and app updates; disable heavy startup apps.
5. Restart, then confirm with the user.
6. Reinstall only as a last resort, after a backup.

## Phishing: user clicked a link and typed their password

1. Thank them for reporting quickly.
2. Reset the password and end all active sessions.
3. Check MFA wasn't changed; look for strange logins in the log.
4. Report to IT Security with the email.
5. Scan the device if anything was downloaded; keep evidence.

## Lost or stolen laptop

1. Lock or wipe via Jamf / Intune.
2. Reset passwords, end sessions.
3. Report to IT Security; disk encryption protects the data.
4. Update the asset list; provide a replacement.

## Onboarding and offboarding

```mermaid
flowchart LR
    subgraph Onboarding
        O1["Create user,<br/>add to team group"] --> O2["Device from stock,<br/>record serial"] --> O3["Auto-enroll<br/>(ADE / Autopilot)"] --> O4["Day 1: password,<br/>MFA, first login"]
    end
    subgraph Offboarding
        F1["Deactivate at end<br/>of last day"] --> F2["Hand over files,<br/>remove licences"] --> F3["Collect device,<br/>back up, wipe"] --> F4["Update<br/>asset list"]
    end
```
