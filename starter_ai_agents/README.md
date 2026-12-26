# 🌱 Starter AI Agents

Foundational AI agents categorized into **Single-Agent Loops** vs. **Multi-Agent Teams**.

- **[`single_agent_apps/`](./single_agent_apps)** — One reasoning loop orchestrating one or more tools (APIs, SQL/DuckDB, web search, multimodal vision, TTS).
- **[`multi_agent_apps/`](./multi_agent_apps)** — Multiple specialized agents collaborating via router handoffs, sequential pipelines, or mixture-of-agents aggregation.

> **FD-PM Rule of Thumb:** Start with a single agent and well-scoped tools until tool-selection accuracy degrades (~15–20+ overlapping tools), context windows pollute across sub-tasks, or distinct security boundaries require isolated specialists.
