# Multi-agent Teams

Several agents working on one job.

| Team | Goal | Key concept | Type |
|---|---|---|---|
| 🌍 [Translation Team](./translation_team) | Translate one message into several languages. | Agents as tools | Multi-agent, with an orchestrator |
| 🔀 [Customer Support Triage](./support_triage_handoffs) | Route a customer to billing or technical support. | Handoffs | Multi-agent, a triage agent hands over control |
| 🚨 [Escalation Team](./escalation_handoffs) | Escalate serious complaints with a reason, priority and customer ID. | Handoffs with required details | Multi-agent, a triage agent hands over control |
| ✍️ [Content Team](./content_team) | Research, write and edit an article. | Manager and specialists | Multi-agent, with an orchestrator |
| ⚡ [Parallel Drafting Team](./parallel_drafting_team) | Produce several drafts side by side, then pick or merge them. | Parallel runs | Multi-agent, coordinated by code |

**Rule of thumb:** start with a single agent. Add a team when tests show one agent cannot do the job, or when parts of it need separate permissions.
