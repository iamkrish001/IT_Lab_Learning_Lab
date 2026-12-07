# Okta: identity and access

Okta is an **identity provider**: employees log in once (SSO) with MFA and get all their work apps. IT manages users, groups and app access in one place.

*Practised hands-on in a free Okta Integrator org with test users and groups.*

## How access works: people → groups → apps

```mermaid
flowchart LR
    Anna["Anna"] --> IT["Group: IT-Team"]
    Ben["Ben"] --> MK["Group: Marketing"]
    IT --> Wiki["IT Wiki"]
    IT --> Slack["Slack"]
    MK --> Slack
    MK --> Canva["Canva"]
```

Apps are assigned to **groups**, not to people one by one (role-based access). Change someone's group and their apps follow. Slack and Canva are examples.

## User lifecycle

```mermaid
stateDiagram-v2
    [*] --> Staged
    Staged --> PendingActivation: admin activates
    PendingActivation --> Active: user sets password + MFA
    Active --> LockedOut: too many wrong passwords
    LockedOut --> Active: admin unlocks
    Active --> Suspended: admin suspends
    Suspended --> Active: admin unsuspends
    Active --> Deactivated: last working day
    Deactivated --> Deleted: rarely, cannot be undone
```

## Lost phone, user can't do MFA

```mermaid
flowchart LR
    V["Verify identity"] --> S["Suspend the lost device"]
    S --> R["Reset authenticator"]
    R --> E["User enrolls Okta Verify<br/>on the new phone"]
    E --> F{"Phone found?"}
    F -->|yes| U["Unsuspend it"]
    F -->|no| D["Deactivate it<br/>(company phone: wipe via MDM)"]
```

The admin blocks the **device**, not the user. The user stays Active.

## Tickets I practised

| Ticket | Where | Key point |
| --- | --- | --- |
| New joiner needs access | Directory → People → Add person, add to group | Apps come from the group |
| Forgot password | User → Reset password → reset email | Only the user knows the new password |
| Account locked | Status "Locked out" → Unlock | User only sees "Unable to sign in"; the System Log shows the reason |
| "Why can't I log in?" | Reports → System Log | Find the real cause before fixing |
| Lost phone | Suspend device + Reset Authenticators | Block the old device, re-enroll the new one |
| Leaver | More Actions → Deactivate | Deactivate, don't delete |
| Limited admin | Security → Administrators → Help Desk Administrator | Least privilege; a 403 on restricted pages is expected |

## Key terms

| Term | Meaning |
| --- | --- |
| SSO | Log in once, open every work app |
| MFA | Password plus a second factor (e.g. Okta Verify push) |
| System Log | Record of every login, failure, reset and change |
| SCIM | Automatic account creation and removal in connected apps |
| SAML / OIDC | Standards apps use to trust Okta's login |
| 401 vs 403 | Not logged in vs. logged in but not allowed |
