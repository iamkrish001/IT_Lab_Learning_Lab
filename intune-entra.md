# Intune and Entra ID: the Microsoft side

Same ideas as Jamf and Okta, different names.

- **Entra ID** (formerly Azure AD): Microsoft's identity directory. Logins, SSO, MFA, users and groups, especially for Microsoft 365 and Teams. It plays the role Okta plays.
- **Intune:** Microsoft's MDM. Manages Windows laptops (and can manage Macs and phones). It plays the role Jamf plays.

*Concepts, mapped to what I practised with Okta and learned about Jamf.*

## How they fit together

```mermaid
flowchart LR
    U["User"] -->|signs in| E["Entra ID<br/>identity, groups, MFA"]
    E -->|group membership| I["Intune<br/>profiles, apps, compliance"]
    I -->|manages| W["Windows laptop"]
    W -->|reports compliance| I
```

## Zero-touch setup with Autopilot

```mermaid
sequenceDiagram
    participant IT as IT
    participant AP as Autopilot
    participant L as New laptop
    participant E as Entra ID
    participant I as Intune
    IT->>AP: Register device (hardware hash)
    L->>AP: First boot, connects to the internet
    AP->>L: "You belong to this company"
    L->>E: User signs in with work account
    E->>I: Device enrolls in Intune
    I->>L: Apps, settings, BitLocker
```

## Jamf ↔ Intune

| Jamf (Apple) | Intune (Microsoft) |
| --- | --- |
| Apple Business Manager + ADE | Autopilot |
| PreStage | Autopilot profile + Enrollment Status Page |
| Configuration profile | Configuration profile |
| Smart group | Dynamic group (in Entra ID) |
| Self Service | Company Portal |
| FileVault (key escrowed in Jamf) | BitLocker (recovery key stored with the device) |
| Check-in / `sudo jamf policy` | Sync |
| — | Compliance policy (e.g. "BitLocker must be on") |

## Common cases

| Case | Steps |
| --- | --- |
| New Windows laptop | Registered in Autopilot → user signs in → Intune installs apps and settings |
| User needs an app | Install from Company Portal if approved, otherwise approval first |
| Policy didn't arrive | Group assignment → Sync (Settings → Accounts → Access work or school → Info) → device status in Intune → conflicts |
| BitLocker recovery screen | Verify identity → read the recovery key from the device in Intune/Entra → find the cause (e.g. BIOS update) |
| Stolen laptop | Wipe in Intune → reset password and revoke sessions in Entra → report to IT Security |
