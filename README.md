# 🚀 Awesome LLM Apps — Agent Engineering & Forward-Deployment PM Lab

Hands-on AI agents and multi-agent systems built from the ground up to master **agentic architecture** through two complementary lenses:
1. **Agentic Engineer:** Tool-calling loops, typed schemas, memory, RAG, and multi-agent orchestration across modern frameworks (`Agno`, `Pydantic AI`, `OpenAI Agents SDK`).
2. **Forward-Deployment AI Product Manager (FD-PM):** Least-privilege tool scoping, source-of-truth grounding, latency/token economics, compliance guardrails, and offline eval gates.

Inspired by [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) and organized to align directly with my GitHub agentic portfolio taxonomy:
- 🔹 **[Single-Agent AI Applications (`simabani/single_agent_apps`)](https://github.com/simabani/single_agent_apps)**
- 🔸 **[Multi-Agent AI Teams (`simabani/multi_agent_apps`)](https://github.com/simabani/multi_agent_apps)**
- 📘 **[Pydantic AI Crash Course (`simabani/ai_agent_framework_crash_course`)](https://github.com/simabani/ai_agent_framework_crash_course)**

---

## 🗂️ Repository Architecture

Every agent—whether **Starter** or **Advanced**—is categorized explicitly into **Single-Agent** vs. **Multi-Agent** so architectural complexity and orchestration trade-offs stay crystal clear:

```text
awesome-llm-apps/
├── starter_ai_agents/
│   ├── single_agent_apps/      # Single ReAct / tool-calling loops, grounding & multimodal starters
│   │   └── xai_finance_agent/  # [In Progress] Market data (YFinance) + Live Web Search financial analyst
│   └── multi_agent_apps/       # Starter specialist handoffs, Researcher -> Planner & Mixture-of-Agents
└── advanced_ai_agents/
    ├── single_agent_apps/      # Deep autonomous loops, stateful memory, domain workflows
    └── multi_agent_apps/       # Production multi-agent teams, routers, critique loops & benchmarks
```

---

## 🌱 Starter AI Agents

### 🔹 Single-Agent Apps (`starter_ai_agents/single_agent_apps/`)
| Agent | Framework | Core Agentic Pattern | FD-PM Focus |
| :--- | :--- | :--- | :--- |
| **[xAI Finance Agent](./starter_ai_agents/single_agent_apps/xai_finance_agent)** *(Building)* | `Agno` + `YFinance` + `DDGS` | Dual-tool grounding (structured market API + unstructured web search) | Source-of-truth routing, provider fallback (`xAI` / `OpenAI` / `Gemini`), non-advisory guardrails & offline tests |

### 🔸 Multi-Agent Apps (`starter_ai_agents/multi_agent_apps/`)
*Coming next as we progress through starter handoffs and specialist teams.*

---

## ⚡ Advanced AI Agents

### 🔹 Single-Agent Apps (`advanced_ai_agents/single_agent_apps/`)
*Planned after completing our starter agent series.*

### 🔸 Multi-Agent Apps (`advanced_ai_agents/multi_agent_apps/`)
*Planned after completing our starter agent series.*

---

## 👩‍💻 Built by Sima Banijamali

Staff AI Product Manager building governed enterprise AI agents and 0 → 1 AI products.

[GitHub @simabani](https://github.com/simabani) · [LinkedIn](https://www.linkedin.com/in/simaban/) · [Portfolio & Talks](https://simabani.lovable.app/) · [1:1 PM Mentoring](https://topmate.io/simab)
