# Two journeys

## Linking a relative

```mermaid
sequenceDiagram
    participant M as Member
    participant R as Rezgee
    participant F as Relative
    M->>R: Invites a relative
    R->>F: Sends the invitation
    Note over R: The link is pending
    F->>R: Accepts with a separate account
    R->>M: Shows the link as accepted
    Note over M,F: Two people, two logins
```

An invitation that was not answered can be cancelled, and an accepted account can be paused later.

## Getting the badge

```mermaid
flowchart LR
    A[Member uploads a document] --> B[Request waits in the admin panel]
    B --> C{Admin reads it}
    C -->|Accepted| D[Badge appears on the profile]
    C -->|Rejected| E[Member can try again, within a limit]
```
