# 🌍 Language Translator Agent

[All starter agents](../README.md)

**Goal:** Translate one message into several languages.

**Key concept:** Agents as tools

**Type:** Multi-agent, with an orchestrator

```text
User -> Orchestrator -> Spanish / French / German translators -> Orchestrator -> User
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
