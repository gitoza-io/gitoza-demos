---
title: Hero demo — linked on disk
status: published
tags:
  - handbook
  - hero
  - linking
---

# Hero demo — linked on disk

Tickets, wiki, and tests stay connected in one Git workflow — open a case, jump to linked work, keep planning next to verification.

## Product map

```mermaid
flowchart TB
  subgraph planning [Planning in Git]
    T[Tickets]
    W[Wiki / Library]
  end
  subgraph testing [Verification in Git]
    C[Test cases]
    R[Test runs]
  end
  T <-->|body links| W
  C -->|requirement_ids| T
  R -->|Covers| T
  T -->|Tested by| C
```

Ordinary Markdown under `.gitoza/` — no accounts, no cloud TMS database.

## Next

→ [[GITO-BUG001|Example bug — broken login redirect]]
