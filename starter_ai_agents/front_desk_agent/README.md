# 🏢 Front Desk Agent

[All starter agents](../README.md)

**Goal:** Route customers to the right specialist and escalate serious complaints.

```mermaid
flowchart LR
  C(["🧑 Customer"]) ==> F{{"🏢 Front Desk"}}
  F -.-> S["🤝 Send to a specialist"]
  F -.-> E["🚨 Escalate"]
  classDef person fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#0a1128
  classDef lead fill:#a78bfa,stroke:#6d28d9,stroke-width:3px,color:#0a1128
  classDef helper fill:#22d3ee,stroke:#0e7490,stroke-width:2px,color:#0a1128
  classDef out fill:#172554,stroke:#22d3ee,stroke-width:2px,color:#fff
  class C person
  class F lead
  class S,E helper
```

It comes in two versions:

| Version | What it does |
|---|---|
| 🔀 [Customer Service Triage](./customer_service_triage) | Sends billing and technical questions to a specialist |
| 🚨 [Advanced Triage](./advanced_triage) | Escalates serious complaints with a reason, priority and customer ID |
