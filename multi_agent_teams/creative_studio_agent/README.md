# ⚡ Creative Studio Agent

[All teams](../README.md)

**Goal:** Produce several drafts side by side, then pick or merge them.

**Type:** Multi-agent, coordinated by code

```mermaid
flowchart LR
  U(["🧑 Request"]) ==> A["🎨 Draft 1"]
  U ==> B["🎨 Draft 2"]
  U ==> C["🎨 Draft 3"]
  A --> J{{"⚖️ Judge or synthesizer"}}
  B --> J
  C --> J
  J ==> R(["🏆 Result"])
  classDef person fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#0a1128
  classDef lead fill:#a78bfa,stroke:#6d28d9,stroke-width:3px,color:#0a1128
  classDef helper fill:#22d3ee,stroke:#0e7490,stroke-width:2px,color:#0a1128
  classDef out fill:#172554,stroke:#22d3ee,stroke-width:2px,color:#fff
  class U person
  class A,B,C helper
  class J lead
  class R out
```

## Before shipping
- Every extra draft costs another model call.
- A model judging drafts can be wrong. Spot-check its picks.
- Use it only where the quality gain is measurable.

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
