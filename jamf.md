# Jamf: Apple device management

Jamf Pro is the **MDM** (mobile device management) for Apple devices: IT manages every Mac, iPhone and iPad from one web console, without touching the devices.

*Learned through the Jamf 100 course.*

## How a change reaches a Mac

```mermaid
sequenceDiagram
    participant IT as IT admin
    participant J as Jamf Pro
    participant A as Apple Push (APNs)
    participant M as Mac
    IT->>J: Change a setting (e.g. turn on FileVault)
    J->>A: Ask Apple to wake the Mac
    A->>M: "Check in"
    M->>J: Check in
    J->>M: Send the profile / command
    M->>J: Report back to inventory
```

APNs only sends the wake-up. The settings come from Jamf, so the Mac must be online.

## Zero-touch enrollment

```mermaid
flowchart LR
    B["Company buys Mac"] --> ABM["Apple Business Manager<br/>serial number registered"]
    ABM --> AS["Assigned to Jamf"]
    AS --> PS["PreStage<br/>setup recipe"]
    PS --> ON["User turns it on<br/>and joins Wi-Fi"]
    ON --> EN["Enrolls automatically (ADE)<br/>apps + settings arrive"]
```

- **ADE (Automated Device Enrollment):** zero-touch, device supervised, user can't remove management, re-enrolls after a wipe.
- **User-initiated enrollment:** for devices not in Apple Business Manager, via an enrollment URL. Less control.
- **Didn't enroll?** Check ABM assignment, PreStage scope, network. If it was set up too early: wipe and set up again.

## The building blocks

```mermaid
flowchart TB
    INV["Inventory<br/>serial, macOS, apps, FileVault, last check-in"] --> SG["Smart groups<br/>automatic membership by rules"]
    SG --> SC["Scope<br/>targets · limitations · exclusions"]
    SC --> CP["Configuration profiles<br/>= settings"]
    SC --> PO["Policies<br/>= actions"]
    SC --> SS["Self Service<br/>= employee app store"]
```

| Block | What it does | Example |
| --- | --- | --- |
| Inventory | Everything about each device | Which Macs still run an old macOS? |
| Remote commands | Act on one device | Lock, wipe, restart, update inventory |
| Smart groups | Automatic groups by rules | "FileVault off", "no check-in for 30 days" |
| Scope | Who gets what | App ABC → target Marketing, limit to Hamburg, exclude IT |
| Configuration profiles | Enforced settings | Wi-Fi, VPN, FileVault, screen lock, restrictions, certificates |
| Policies | Tasks with trigger, frequency, scope | Install Zoom once per Mac at check-in |
| Self Service | Users install approved apps and run fixes | "Install Figma", "Reset printer" |

## Troubleshooting: "the setting didn't arrive"

```mermaid
flowchart LR
    S["Scope<br/>is the Mac targeted?"] --> C["Check-in<br/>online? last check-in?"]
    C --> M["On the Mac<br/>Privacy & Security → Profiles"]
    M --> X["Conflict<br/>another profile?"]
```

## Useful commands on a Mac

| Command | Does |
| --- | --- |
| `sudo jamf policy` | Run pending policies now |
| `sudo jamf recon` | Send fresh inventory to Jamf |
| `profiles show` | List installed profiles |
| `df -h` | Disk space |
| `top` | Running processes |

## macOS basics (Windows equivalent)

| macOS | Windows |
| --- | --- |
| Activity Monitor | Task Manager |
| System Settings | Settings / Control Panel |
| Finder | File Explorer |
| FileVault | BitLocker |
| Keychain | Credential Manager |
| Cmd + Option + Esc (force quit) | Ctrl + Shift + Esc |
| Recovery Mode: hold the power button (Apple silicon) | Windows Recovery Environment |
