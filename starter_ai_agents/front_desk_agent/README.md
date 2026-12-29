# 🏢 Front Desk Agent

[All starter agents](../README.md)

**Goal:** Route customers to the right specialist and escalate serious complaints.

```mermaid
flowchart LR
  C([Customer]) --> F[Front Desk]
  F --> S[Send to a specialist]
  F --> E[Escalate]
```

It comes in two versions:

| Version | What it does |
|---|---|
| 🔀 [Customer Service Triage](./customer_service_triage) | Sends billing and technical questions to a specialist |
| 🚨 [Advanced Triage](./advanced_triage) | Escalates serious complaints with a reason, priority and customer ID |
