# 🏢 Front Desk Agent

[All starter agents](../README.md)

**Goal:** Route customers to the right specialist and escalate serious complaints.

```mermaid
flowchart LR
  C(["🧑 Customer"]) ==> F{{"🏢 Front Desk"}}
  F -.-> S["🤝 Send to a specialist"]
  F -.-> E["🚨 Escalate"]
  classDef person fill:#fde68a,stroke:#f59e0b,stroke-width:2px,color:#111
  classDef lead fill:#c4b5fd,stroke:#7c3aed,stroke-width:3px,color:#111
  classDef helper fill:#a7f3d0,stroke:#059669,stroke-width:2px,color:#111
  classDef out fill:#bfdbfe,stroke:#2563eb,stroke-width:2px,color:#111
  class C person
  class F lead
  class S,E helper
```

It comes in two versions:

| Version | What it does |
|---|---|
| 🔀 [Customer Service Triage](./customer_service_triage) | Sends billing and technical questions to a specialist |
| 🚨 [Advanced Triage](./advanced_triage) | Escalates serious complaints with a reason, priority and customer ID |
