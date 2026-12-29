# 🚨 Advanced Triage

[Front Desk Agent](../README.md)

**Goal:** Escalate serious complaints with a reason, priority and customer ID.

**Type:** Multi-agent, a triage agent hands over control

```mermaid
flowchart LR
  C(["😠 Customer"]) ==> T{{"🔀 Triage"}}
  T -->|serious complaint| E["🚨 Escalation"]
  E --> A(["📣 Printed alert"])
  classDef person fill:#fde68a,stroke:#f59e0b,stroke-width:2px,color:#111
  classDef lead fill:#c4b5fd,stroke:#7c3aed,stroke-width:3px,color:#111
  classDef helper fill:#a7f3d0,stroke:#059669,stroke-width:2px,color:#111
  classDef out fill:#bfdbfe,stroke:#2563eb,stroke-width:2px,color:#111
  class C person
  class T lead
  class E helper
  class A out
```

## Before shipping
- No human is actually contacted. The alert is only printed.
- Escalation rules live in the prompt, so they are guidance, not enforcement.
- Take the customer ID from a login, not from the chat.

## Run
```bash
python3 -m venv .venv && source .venv/bin/activate
```
```bash
pip install -r requirements.txt
```
```bash
cp .env.example .env
```
Add your key to `.env`, then:
```bash
python3 agent.py
```

Type-checked, not yet run against the OpenAI API.

## Credit
Adapted from [Shubham Saboo's awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) under the [Apache License 2.0](./LICENSE). See the header of `agent.py` for what changed.
