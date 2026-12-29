# 🚀 Awesome LLM Apps

Hands-on AI agents and multi-agent systems built and studied to master **agentic architecture** through two complementary lenses:
1. **Agentic Engineer:** Tool-calling loops, typed schemas, memory, RAG, and multi-agent orchestration with the `OpenAI Agents SDK`.
2. **Forward-Deployment AI Product Manager (FD-PM):** Least-privilege tool scoping, source-of-truth grounding, latency/token economics, compliance guardrails, and offline eval gates.

## 🗂️ Agent Library

| Category | What's inside | Count |
|---|---|---|
| 🌱 [Starter Agents](./starter_ai_agents) | Foundations, one concept at a time | 5 |
| 🤝 [Multi-agent Teams](./multi_agent_teams) | Orchestrators, handoffs and parallel work | 5 |
| ⚡ [Advanced Agents](./advanced_ai_agents) | Stateful, multi-step agents with evaluation gates | Coming later |

## 🌱 Starter Agents
| Agent | Goal | Key concept | Framework |
|---|---|---|---|
| 🙋 [Personal Assistant Agent](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/01_starter_agent) | Answer everyday questions | Agent and Runner | OpenAI Agents SDK |
| 🎫 [Customer Support Ticket Generator Agent](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/02_structured_outputs) | Turn a complaint into a ticket | Structured output | OpenAI Agents SDK |
| ⭐ [Product Review Analyst Agent](https://github.com/simabani/ai_agent_framework_crash_course/tree/main/openai_agents/02_structured_outputs) | Turn a review into ratings and points | Structured output with validation | OpenAI Agents SDK |
| 🌍 [Language Translator Agent](./multi_agent_teams/translation_team) | Translate a message into several languages | Agents as tools | OpenAI Agents SDK |
| 🏢 Company Front Desk Agent: [Customer Service Triage](./multi_agent_teams/support_triage_handoffs), [Advanced Triage](./multi_agent_teams/escalation_handoffs) | Route customers to the right specialist and escalate serious complaints | Handoffs | OpenAI Agents SDK |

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
