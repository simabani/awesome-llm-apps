# 🚀 Awesome LLM Apps

Hands-on AI agents and multi-agent systems built and studied to master **agentic architecture** through two complementary lenses:
1. **Agentic Engineer:** Tool-calling loops, typed schemas, memory, RAG, and multi-agent orchestration with the `OpenAI Agents SDK`.
2. **Forward-Deployment AI Product Manager (FD-PM):** Least-privilege tool scoping, source-of-truth grounding, latency/token economics, compliance guardrails, and offline eval gates.

## 🗂️ Agent Library

| Category | What's inside | Count |
|---|---|---|
| 🌱 [Starter Agents](./starter_ai_agents) | Foundations, one concept at a time | 13 |
| 🤝 [Multi-agent Teams](./multi_agent_teams) | Orchestrators, handoffs and parallel work | 5 |
| ⚡ [Advanced Agents](./advanced_ai_agents) | Stateful, multi-step agents with evaluation gates | Coming later |

## 🌱 Starter Agents
| Agent | Goal | Key concept | Framework |
|---|---|---|---|
| 🙋 [Personal Assistant](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/01_starter_agent) | Answer everyday questions | Agent and Runner | OpenAI Agents SDK |
| 🎫 [Support Ticket Creator](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/02_structured_outputs) | Turn a complaint into a ticket | Structured output | OpenAI Agents SDK |
| ⭐ [Product Review Analyzer](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/02_structured_outputs) | Turn a review into ratings and points | Structured output with validation | OpenAI Agents SDK |
| 🧮 [Function Tools](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/03_tools) | Calculate, convert and report mock weather | Your own functions as tools | OpenAI Agents SDK |
| 🔎 [Built-in Tools](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/03_tools) | Research the web and run calculations | Hosted tools | OpenAI Agents SDK |
| ⏱️ [Execution Demo](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/04_agent_loop) | Explain execution styles | Sync, async, streaming | OpenAI Agents SDK |
| 💬 [Conversation](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/04_agent_loop) | Answer follow-up questions | History and sessions | OpenAI Agents SDK |
| ⚙️ [Configuration Demo](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/04_agent_loop) | Answer under chosen settings | Run configuration | OpenAI Agents SDK |
| 🌊 [Streaming Demo](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/04_agent_loop) | Show long answers as they arrive | Streaming events | OpenAI Agents SDK |
| 🪪 [Context-Aware Assistant](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/05_context) | Personalize replies from a user profile | Context | OpenAI Agents SDK |
| 🛡️ [Protected Customer Support](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/06_guardrails) | Help customers and block homework (2 checker agents) | Guardrails | OpenAI Agents SDK |
| 🧠 [Session Demo Assistant](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/07_sessions) | Remember earlier turns | Sessions | OpenAI Agents SDK |
| 🧹 [Memory Operations](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/07_sessions) | Correct and erase memory | Session operations | OpenAI Agents SDK |

## 🤝 Multi-agent Teams
| Team | Goal | Key concept | Type |
|---|---|---|---|
| 🌍 [Translation Team](./multi_agent_teams/translation_team) | Translate one message into several languages. | Agents as tools | Multi-agent, with an orchestrator |
| 🔀 [Customer Support Triage](./multi_agent_teams/support_triage_handoffs) | Route a customer to billing or technical support. | Handoffs | Multi-agent, a triage agent hands over control |
| 🚨 [Escalation Team](./multi_agent_teams/escalation_handoffs) | Escalate serious complaints with a reason, priority and customer ID. | Handoffs with required details | Multi-agent, a triage agent hands over control |
| ✍️ [Content Team](./multi_agent_teams/content_team) | Research, write and edit an article. | Manager and specialists | Multi-agent, with an orchestrator |
| ⚡ [Parallel Drafting Team](./multi_agent_teams/parallel_drafting_team) | Produce several drafts side by side, then pick or merge them. | Parallel runs | Multi-agent, coordinated by code |

## ⚡ Advanced Agents
None yet. Coming later.

## Credits
The OpenAI Agents SDK examples are adapted from [Shubham Saboo's awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps), under the Apache License 2.0.

---

## 👩‍💻 Built by Sima Banijamali
[GitHub @simabani](https://github.com/simabani) · [LinkedIn](https://www.linkedin.com/in/simaban/) · [Portfolio & Talks](https://simabani.lovable.app/) · [1:1 PM Mentoring](https://topmate.io/simab)
