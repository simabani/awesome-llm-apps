# 🔀 Customer Service Triage

[Front Desk Agent](../README.md)

**Goal:** Route a customer to billing or technical support.

**Type:** Multi-agent, a triage agent hands over control

```mermaid
flowchart LR
  C([Customer]) --> T[Triage]
  T -->|billing| B[Billing]
  T -->|technical| S[Technical support]
  T -->|general| A([Answers itself])
```

## Before shipping
- Test messages that involve both billing and a technical fault.
- Give customers a route to a person.
- Measure routing accuracy on real, labelled tickets.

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
