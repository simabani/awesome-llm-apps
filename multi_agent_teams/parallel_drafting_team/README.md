# ⚡ Parallel Drafting Team

[All teams](../README.md)

**Goal:** Produce several drafts side by side, then pick or merge them.

**Key concept:** Parallel runs

**Type:** Multi-agent, coordinated by code

```text
Request -> several agents at once -> judge or synthesizer -> Result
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
