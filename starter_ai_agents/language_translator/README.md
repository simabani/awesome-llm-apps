# 🌍 Language Translator Agent

[All starter agents](../README.md)

**Goal:** Translate one message into several languages.

**Type:** Multi-agent, with an orchestrator

```mermaid
flowchart LR
  U(["🧑 You"]) ==> O{{"🧠 Orchestrator"}}
  O <-.-> S["🇪🇸 Spanish"]
  O <-.-> F["🇫🇷 French"]
  O <-.-> G["🇩🇪 German"]
  classDef person fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#0a1128
  classDef lead fill:#a78bfa,stroke:#6d28d9,stroke-width:3px,color:#0a1128
  classDef helper fill:#22d3ee,stroke:#0e7490,stroke-width:2px,color:#0a1128
  classDef out fill:#172554,stroke:#22d3ee,stroke-width:2px,color:#fff
  class U person
  class O lead
  class S,F,G helper
```

## Before shipping
- Does one agent translate well enough on its own? Compare before shipping.
- Test unsupported languages and requests for several at once.
- More agents mean more model calls, cost and delay.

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
