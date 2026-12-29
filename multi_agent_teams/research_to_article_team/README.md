# ✍️ Research-to-Article Team

[All teams](../README.md)

**Goal:** Research, write and edit an article.

**Type:** Multi-agent, with an orchestrator

```mermaid
flowchart LR
  U(["🧑 Request"]) ==> O{{"🧠 Orchestrator"}}
  O <-.-> R["🔎 Research"]
  O <-.-> W["✍️ Writing"]
  O <-.-> E["🧹 Editing"]
  O ==> A(["📄 Article"])
  classDef person fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#0a1128
  classDef lead fill:#a78bfa,stroke:#6d28d9,stroke-width:3px,color:#0a1128
  classDef helper fill:#22d3ee,stroke:#0e7490,stroke-width:2px,color:#0a1128
  classDef out fill:#172554,stroke:#22d3ee,stroke-width:2px,color:#fff
  class U person
  class O lead
  class R,W,E helper
  class A out
```

## Before shipping
- There are no real sources, so facts need checking.
- A person should approve before anything is published.
- Compare quality and cost with a single agent.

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
