# Claude Code Power User — Field CISO Learning Plan Design Spec

**Date:** 2026-03-13
**Status:** Draft

---

## Overview

A self-paced, hands-on learning plan to take a Field CISO from chat-style Claude Code usage to power user. The plan is structured as 8 numbered modules completed in order, each ~1 hour, each producing a real work deliverable. There are no time constraints — move at your own pace.

**Primary goal:** Personal productivity (writing faster, meeting workflows, coordination).
**Growth goal:** Research pipelines (threat analysis, CVE triage, vendor/competitive intel).

---

## Design Principles

- **Hands-on only.** Every module is built around a real deliverable from actual work — no exercises, no toy examples.
- **Immediate ROI.** Each session ends with something useful delivered, not just a skill demonstrated.
- **Ordered progression.** Each module builds on the last. Foundation before tools, tools before agents, agents before research pipelines.
- **Session structure (approximate, not rigid):** Concept (5 min) → Real task (45 min) → Reflection (10 min). For compound modules (5–6), the real task may run longer — let it. The reflection is what makes it stick.

---

## The Arc

| Phase | Modules | Focus | Key Deliverable |
|-------|---------|-------|----------------|
| Foundation | 1–2 | Files, context, and your standing CLAUDE.md configuration | Improved document + tuned CLAUDE.md |
| Workflow Integration | 3–4 | Real tools: Calendar, Jira, Atlassian | Working meeting workflow + Jira/Confluence workflow |
| Compound Tasks | 5–6 | Multi-step workflows, autonomous agents | End-to-end task chains + delegated agent work |
| Research Mode | 7–8 | Repeatable threat/CVE and vendor/competitive intel pipelines | Reusable prompt templates + real briefs |

---

## Module Definitions

### Module 1 — Files & Context
**Concept:** Stop chatting, start pointing. Claude Code can read, edit, and write your actual files.
**Tools introduced:** `Read`, `Edit`, `Write`
**Task:** Take a real document (report draft, briefing, meeting notes) and have Claude Code read, improve, and save it.
**Deliverable:** One real document improved.
**Reflection prompts:** What context did Claude Code need that you had to provide? What would have made it smoother?

---

### Module 2 — CLAUDE.md as Your Co-Pilot
**Concept:** Your global `~/.claude/CLAUDE.md` is Claude Code's standing instructions. A well-written CLAUDE.md means you stop re-explaining your role, preferences, and working style every session.
**Task:** Write (or rewrite) your global CLAUDE.md to reflect your Field CISO context — your role, your audience, your tone, what to avoid, common tasks.
**Deliverable:** A CLAUDE.md that means Claude Code shows up ready every session.
**Reflection prompts:** What did you have to explain in Module 1 that you shouldn't have to explain again?

---

### Module 3 — Calendar + Meeting Workflow
**Concept:** You have Google Calendar MCP connected. Use it to build a pre/post-meeting workflow.
**Tools introduced:** `gcal_list_events`, `gcal_get_event`, draft writing
**Task:** Pick a real upcoming meeting. Have Claude Code pull the event details, generate a prep brief, and draft a post-meeting follow-up template.
**Deliverable:** A repeatable pre/post-meeting workflow you'll actually use.
**Reflection prompts:** What would make this faster next time? What context does it still need from you?

---

### Module 4 — Jira + Atlassian Workflow
**Concept:** You have Atlassian MCP connected. Ticket creation, status updates, Confluence pages — from conversation to Jira without copy-paste.
**Tools introduced:** Atlassian MCP tools (search, create issue, add comment, get page)
**Task:** Pick a real piece of work that should be in Jira or Confluence. Have Claude Code create or update it entirely through conversation.
**Deliverable:** One real Jira/Confluence artifact created or updated through Claude Code.
**Reflection prompts:** Where did you have to intervene? What would a template for this look like?

---

### Module 5 — Multi-Step Tasks
**Concept:** Chain actions together. Give Claude Code a goal with multiple steps and let it work through them. Learn when to supervise closely vs. let it run.
**Task:** Pick a real task that has 3+ steps (e.g., pull meeting notes → extract action items → create Jira tickets → draft follow-up email). Run it end-to-end.
**Deliverable:** A real multi-step task completed end-to-end with minimal intervention.
**Reflection prompts:** Where did it go off-track? What instructions would prevent that next time?

---

### Module 6 — Agents & Parallel Work
**Concept:** Dispatch agents to work in parallel or in the background. You define the goal; they execute while you do something else.
**Task:** Define a non-trivial research or coordination task. Dispatch it as an agent. Review the result.
**Deliverable:** One non-trivial task delegated to an agent and returned with usable results.
**Reflection prompts:** How much did you trust the output? What review step do you always need?

---

### Module 7 — Research Pipelines: Threat & CVE Analysis
**Concept:** Structured research: given a CVE, threat actor, or threat campaign — produce a Field CISO-grade briefing using web search + synthesis + structured output.
**Tools introduced:** `WebSearch`, `WebFetch`, structured output prompting
**Task:** Pick a real CVE or threat actor relevant to a current customer conversation. Have Claude Code produce a briefing you'd actually send or present.
**Deliverable:** A real threat brief or CVE analysis at Field CISO quality.
**Reflection prompts:** What sections did you have to rewrite? What prompt would get it right next time?

---

### Module 8 — Research Pipelines: Vendor & Competitive Intel
**Concept:** Same research engine, different input. Customer asks about a competitor or technology — Claude Code does the legwork, you review and present.
**Task:** Pick a real competitive or vendor question you've received recently. Have Claude Code produce a brief.
**Deliverable:** A real competitive or vendor analysis brief.
**Reflection prompts:** What's your repeatable prompt template for this type of request?

---

## Success Criteria

By the end of Module 8, you should be able to:
- Give Claude Code a file and get back something useful without re-explaining your context
- Run a multi-step workflow (calendar → notes → Jira → email) end-to-end with minimal intervention
- Run a repeatable research pipeline (threat, CVE, or vendor) that produces a Field CISO-quality brief in under 30 minutes, using a saved prompt template
- Have a CLAUDE.md that means every session starts with full context

---

## Out of Scope (for now)

- Hooks and custom automation (post-Module 8 territory)
- Code writing (not a Field CISO priority)
- MCP server configuration (already set up — MCP *usage* is in scope for Modules 3–4)
- Modules B, C (customer-facing, security operations) — addressed in a future plan
