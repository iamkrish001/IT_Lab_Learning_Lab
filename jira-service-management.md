# Jira Service Management: ticketing

Employees raise requests through a **portal**; IT works through them in **queues**, with priorities and response deadlines (**SLAs**).

*Practised hands-on in a free IT service desk (ITSM template), as both employee and agent.*

## Ticket lifecycle

```mermaid
stateDiagram-v2
    [*] --> WaitingForApproval: purchase request
    [*] --> WaitingForSupport: request raised in portal
    WaitingForApproval --> WaitingForSupport: manager approves
    WaitingForSupport --> InProgress: agent takes it
    InProgress --> WaitingForCustomer: need more info (SLA paused)
    WaitingForCustomer --> WaitingForSupport: customer replies
    InProgress --> Resolved: fixed and user confirms
    Resolved --> [*]
```

## Request types

| Request type | Use it for | Example |
| --- | --- | --- |
| Get IT help | Something doesn't work | "My laptop is very slow" |
| Report an incident | Something is broken for many people | "Wi-Fi is down on floor 3" |
| Request a new account | Access to a system | "New joiner needs Okta and Slack" |
| Purchase request with approval | Buying hardware or licences | "MacBook for a new joiner" |
| Request a change | A planned change to IT systems | "Update office Wi-Fi on Saturday" |

## Prioritising: impact × urgency

| | High urgency | Medium urgency | Low urgency |
| --- | --- | --- | --- |
| **High impact** (many can't work) | Highest | High | Medium |
| **Medium impact** (one person can't work) | High | Medium | Low |
| **Low impact** (one person slowed down) | Medium | Low | Lowest |

Security issues always jump the queue. I sorted my queue with JQL:

```sql
ORDER BY "Time to done" ASC, priority DESC
```

Earliest SLA deadline first, then the higher priority.

## Incident → problem → change

```mermaid
flowchart LR
    I["Incident<br/>restore service now<br/><i>Wi-Fi back on floor 3</i>"] -->|keeps coming back| P["Problem<br/>find the root cause<br/><i>AP on a switchable power strip</i>"]
    P -->|permanent fix| C["Change<br/>plan and approve the fix<br/><i>power the AP via PoE</i>"]
```

Change types: **standard** (routine, pre-approved), **normal** (planned, needs approval), **emergency** (urgent fix right away).

## Internal note vs. reply to customer

| | Internal note | Reply to customer |
| --- | --- | --- |
| Seen by | IT agents only | The employee |
| Style | Technical, precise | Friendly, simple |
| Example | "AP on floor 3 offline, power strip off. Switched on, AP back online, tested." | "The Wi-Fi had a power issue, now fixed. Could you check it works for you?" |

Every note says **what was done and what's next**, so a colleague can take over.

## A good ticket contains

1. A clear title
2. Who is affected
3. What happens vs. what should happen
4. Error messages or screenshots
5. Priority
6. What has already been tried

## SLAs

- **Time to first response** and **Time to done** per priority. Incidents get shorter targets.
- Usually counted in **business hours** only.
- **Paused** while the ticket is "Waiting for customer".
