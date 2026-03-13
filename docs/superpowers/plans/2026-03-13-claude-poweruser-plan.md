# Claude Code Power User — Field CISO Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build out the full 8-module Field CISO Claude Code power user curriculum as self-contained, actionable module documents the user can execute one at a time.

**Architecture:** One markdown file per module, each self-contained with concept explanation, step-by-step task instructions, and reflection prompts. Supporting templates (CLAUDE.md, prompt templates) live in a `templates/` directory. A `README.md` and `progress.md` tie it together.

**Tech Stack:** Markdown, no code, no dependencies. Everything lives in `/Users/conor.sherman/claude-code/claude-poweruser/`.

---

## Chunk 1: Project Scaffold + Modules 1–2

### Task 1: Create project scaffold

**Files:**
- Create: `claude-poweruser/README.md`
- Create: `claude-poweruser/progress.md`

- [ ] **Step 1: Create README.md**

Content:
```markdown
# Claude Code Power User — Field CISO

A self-paced, hands-on curriculum for going from chat-style Claude Code usage to power user.

## How to Use This

1. Open `progress.md` and mark your current module
2. Open the module file in `modules/`
3. Follow the instructions — use a real piece of your work, not a toy example
4. Complete the reflection at the end before moving on
5. Update `progress.md`

## Modules

| # | Module | Focus |
|---|--------|-------|
| 1 | [Files & Context](modules/module-1-files-context.md) | Read, edit, write your actual files |
| 2 | [CLAUDE.md as Co-Pilot](modules/module-2-claude-md.md) | Your standing context and instructions |
| 3 | [Calendar + Meeting Workflow](modules/module-3-calendar-meetings.md) | Pre/post-meeting automation |
| 4 | [Jira + Atlassian Workflow](modules/module-4-jira-atlassian.md) | Tickets and pages without copy-paste |
| 5 | [Multi-Step Tasks](modules/module-5-multistep-tasks.md) | Chaining actions end-to-end |
| 6 | [Agents & Parallel Work](modules/module-6-agents.md) | Delegating work to run autonomously |
| 7 | [Research: Threat & CVE Analysis](modules/module-7-threat-cve.md) | Field CISO-grade threat briefs |
| 8 | [Research: Vendor & Competitive Intel](modules/module-8-vendor-intel.md) | Competitive and vendor analysis |

## Templates

- [`templates/field-ciso-claude-md.md`](templates/field-ciso-claude-md.md) — Starter CLAUDE.md for your role (used in Module 2)
- [`templates/threat-brief-prompt.md`](templates/threat-brief-prompt.md) — Reusable prompt for Module 7
- [`templates/vendor-intel-prompt.md`](templates/vendor-intel-prompt.md) — Reusable prompt for Module 8
```

- [ ] **Step 2: Create progress.md**

Content:
```markdown
# Progress Tracker

| Module | Status | Notes |
|--------|--------|-------|
| 1 — Files & Context | Not started | |
| 2 — CLAUDE.md as Co-Pilot | Not started | |
| 3 — Calendar + Meeting Workflow | Not started | |
| 4 — Jira + Atlassian Workflow | Not started | |
| 5 — Multi-Step Tasks | Not started | |
| 6 — Agents & Parallel Work | Not started | |
| 7 — Research: Threat & CVE | Not started | |
| 8 — Research: Vendor & Competitive Intel | Not started | |

## Reflections Log

_Add a one-liner after each module: what clicked, what you'll use again._

| Module | Reflection |
|--------|-----------|
| | |
```

- [ ] **Step 3: Create modules/ directory structure**

Create the following empty placeholder so git tracks the directory:
- `claude-poweruser/modules/.gitkeep`
- `claude-poweruser/templates/.gitkeep`

- [ ] **Step 4: Commit scaffold**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/
git commit -m "feat: scaffold claude-poweruser project"
```

---

### Task 2: Module 1 — Files & Context

**Files:**
- Create: `claude-poweruser/modules/module-1-files-context.md`

- [ ] **Step 1: Write module-1-files-context.md**

Content:
```markdown
# Module 1 — Files & Context

**Phase:** Foundation
**Time:** ~1 hour
**Builds on:** Nothing (first module)
**Unlocks:** Module 2

---

## Concept (5 min)

Most people use Claude Code like a chatbot — describe what you want, read the answer. That's leaving 80% of the value on the table.

Claude Code can *work on your actual files*. It can open a document you wrote, read it, improve it, and save it back — without you copying and pasting anything. The shift from "describe the problem" to "here is the file, fix it" is the first and most important move.

Three tools make this work:
- **Read** — Claude Code opens a file and reads its contents
- **Edit** — Claude Code makes precise changes to a file
- **Write** — Claude Code creates or overwrites a file

You don't call these tools directly. You just point Claude Code at a file and describe what you want done. It uses the tools automatically.

**The key insight:** Claude Code works best when you give it context. The more it knows about what a document is for, who will read it, and what "good" looks like, the better the output.

---

## Task (45 min)

**What you'll do:** Take a real document from your current work and have Claude Code improve it.

**Choose your document.** Pick one of:
- A report or briefing draft you're working on
- A meeting follow-up email that needs polish
- An executive summary or slide notes
- Any document you'd normally spend 20+ minutes editing

**Do not use a toy example.** The point is to deliver real value today.

### Step-by-step

1. **Open Claude Code** in your terminal: `claude`

2. **Give Claude Code context before pointing at the file.** Say something like:
   > "I'm a Field CISO at Sysdig. I'm about to share a [document type]. The audience is [who will read it]. I want you to [what you want: sharpen the language / tighten the structure / make it more executive-friendly / etc.]. Please read the file and then tell me what you'd change before making any edits."

3. **Point at the file:**
   > "Read this file: /path/to/your/document.md"
   (Or drag the file into the terminal — Claude Code accepts file paths)

4. **Review Claude Code's assessment** before it edits. If the direction is wrong, correct it now.

5. **Ask it to make the changes:**
   > "Go ahead and make those edits."

6. **Review the result.** If something's off, give specific feedback:
   > "The third paragraph is too long. Break it into two shorter ones."

7. **Repeat until the document is better than what you started with.**

### What to notice

- How much context did you need to give upfront for Claude Code to get it right?
- Where did it make a change you didn't expect? Was it right or wrong?
- What would you tell it differently next time?

---

## Reflection (10 min)

Write answers to these in your `progress.md` or a scratch doc:

1. What context did Claude Code need that you had to explicitly provide?
2. What would it have gotten wrong if you'd just said "improve this"?
3. What's the one sentence you'll add to your CLAUDE.md so you don't have to explain this again? (Save it — you'll use it in Module 2.)

---

## Before You Move On

- [ ] The document is genuinely better than when you started
- [ ] You have at least one sentence ready for your CLAUDE.md (from reflection #3)
- [ ] You've updated `progress.md`

**Next:** [Module 2 — CLAUDE.md as Your Co-Pilot](module-2-claude-md.md)
```

- [ ] **Step 2: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-1-files-context.md
git commit -m "feat: add module 1 — files and context"
```

---

### Task 3: Module 2 — CLAUDE.md as Your Co-Pilot

**Files:**
- Create: `claude-poweruser/modules/module-2-claude-md.md`
- Create: `claude-poweruser/templates/field-ciso-claude-md.md`

- [ ] **Step 1: Write module-2-claude-md.md**

Content:
```markdown
# Module 2 — CLAUDE.md as Your Co-Pilot

**Phase:** Foundation
**Time:** ~1 hour
**Builds on:** Module 1 (you should have notes from your reflection)
**Unlocks:** Module 3

---

## Concept (5 min)

Every time you start a new Claude Code session, it knows nothing about you. You have to re-explain who you are, what you do, what your tone should be, what to avoid. That's friction — and it compounds across every session.

`~/.claude/CLAUDE.md` is your standing instructions file. Claude Code reads it automatically at the start of every session. A well-written CLAUDE.md means Claude Code shows up knowing:
- Who you are and what you do
- Who your audiences are and what they expect
- Your preferred tone, format, and length
- What you never want it to do
- Common tasks so it understands your context

This is the highest-leverage 1-hour investment in this curriculum. You write it once and it pays back on every future session.

**Where it lives:** `~/.claude/CLAUDE.md` (your global config, applies everywhere)

---

## Task (45 min)

### Step 1: Review your Module 1 notes (5 min)

Go back to your Module 1 reflection. You wrote down:
- Context you had to provide that you shouldn't have to explain again
- What Claude Code would have gotten wrong without that context

These are your first CLAUDE.md entries.

### Step 2: Open the starter template (10 min)

Open `templates/field-ciso-claude-md.md` in this project. It's a structured starting point — don't fill it in generically. Every line should reflect the actual truth of your role.

### Step 3: Fill it in with real specifics (20 min)

Work through each section. Use concrete details:
- Bad: "I'm a security professional"
- Good: "I'm a Field CISO at Sysdig — a customer-facing role. I spend most of my time with CISOs and security leaders at enterprise companies, helping them think through cloud-native security strategy."

### Step 4: Install it (5 min)

```bash
cp /Users/conor.sherman/claude-code/claude-poweruser/templates/field-ciso-claude-md.md ~/.claude/CLAUDE.md
```

Or if you already have a `~/.claude/CLAUDE.md`, merge your new content in:
```bash
open ~/.claude/CLAUDE.md
```

### Step 5: Test it (10 min)

Start a new Claude Code session and give it the same task you did in Module 1 — but this time, don't provide any upfront context. Just point at a file and describe what you want.

Did it get it right without prompting? If not, what's missing from your CLAUDE.md?

---

## Reflection (10 min)

1. What's in your CLAUDE.md now that you'll never have to say again?
2. What did the test in Step 5 reveal was still missing?
3. Update your CLAUDE.md with anything that was missing.

---

## Before You Move On

- [ ] `~/.claude/CLAUDE.md` exists and contains your real Field CISO context
- [ ] You've tested it on a real task and it behaved correctly without upfront prompting
- [ ] You've updated `progress.md`

**Next:** [Module 3 — Calendar + Meeting Workflow](module-3-calendar-meetings.md)
```

- [ ] **Step 2: Write templates/field-ciso-claude-md.md**

Content:
```markdown
# CLAUDE.md — Field CISO Context

<!-- Instructions: Fill this in with real specifics. Every line should reflect the actual truth of your role. Generic answers defeat the purpose. -->

## My Role

I am a Field CISO at [company]. This is a customer-facing role — I work directly with CISOs, security leaders, and technical security teams at enterprise companies.

My primary responsibilities:
- [e.g., Supporting sales cycles for enterprise security accounts]
- [e.g., Delivering executive briefings and threat landscape reviews]
- [e.g., Helping customers define cloud-native security strategy]
- [e.g., Acting as a trusted advisor post-sale]

## My Audiences

**External (customers and prospects):**
- CISOs and security executives — want strategic framing, business impact, not technical depth
- Security architects and engineers — want technical accuracy and specificity
- Procurement and legal — want clarity, risk framing, compliance language

**Internal:**
- [e.g., Sales team — need concise competitive positioning and objection handling]
- [e.g., Product team — need customer feedback framed as requirements]
- [e.g., Marketing — need case studies and proof points]

## Tone and Style

- Direct and confident, not hedged
- Executive-friendly: short sentences, clear structure, no jargon unless the audience is technical
- Prefer bullet points over prose for lists
- Documents should be skimmable — lead with the conclusion, support with detail below
- No unnecessary filler phrases ("As you know...", "It's worth noting that...", "In conclusion...")

## Common Tasks

- Drafting executive briefings and threat landscape summaries
- Writing customer-facing emails and follow-ups
- Preparing for customer meetings (agenda, prep brief, anticipated questions)
- Writing post-meeting action item summaries
- Synthesizing threat intelligence into business-relevant language
- Drafting Jira tickets and Confluence pages for internal tracking

## What to Avoid

- Never use overly cautious language ("it might be worth considering") — be direct
- Never pad documents with boilerplate openings/closings
- Don't summarize what you just did at the end of a response — I can read the output
- Don't ask clarifying questions before making a reasonable attempt — try first, ask after
- [Add anything specific you've found yourself correcting repeatedly]

## Context

- Company: [your company]
- Current focus areas: [e.g., cloud-native security, AI security, CNAPP]
- Primary products/services I work with: [list]
```

- [ ] **Step 3: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-2-claude-md.md claude-poweruser/templates/field-ciso-claude-md.md
git commit -m "feat: add module 2 — CLAUDE.md as co-pilot + starter template"
```

---

## Chunk 2: Modules 3–4

### Task 4: Module 3 — Calendar + Meeting Workflow

**Files:**
- Create: `claude-poweruser/modules/module-3-calendar-meetings.md`

- [ ] **Step 1: Write module-3-calendar-meetings.md**

Content:
```markdown
# Module 3 — Calendar + Meeting Workflow

**Phase:** Workflow Integration
**Time:** ~1 hour
**Builds on:** Module 2 (your CLAUDE.md should be in place)
**Unlocks:** Module 4

---

## Concept (5 min)

You have Google Calendar connected to Claude Code via MCP. This means Claude Code can read your calendar — it can see your upcoming events, pull details about a meeting, and use that information directly in its work.

The goal of this module is to build one repeatable workflow you'll actually use: pre-meeting prep + post-meeting follow-up.

**Pre-meeting prep:** Given a meeting on your calendar, Claude Code pulls the event details, drafts a brief covering what you need to know, and surfaces the questions you should be ready for.

**Post-meeting follow-up:** You provide rough notes; Claude Code drafts the follow-up email and action items in your voice.

---

## Task (45 min)

**Choose a real upcoming meeting** — ideally with a customer or prospect. Don't use an internal standup.

### Part 1: Pre-meeting prep (20 min)

1. **Start a Claude Code session.** Your CLAUDE.md context is already loaded.

2. **Ask Claude Code to pull your upcoming meetings:**
   > "Look at my calendar for the next 3 days and list the meetings that look like customer or external calls."

3. **Pick the meeting and ask for a prep brief:**
   > "For [meeting name] on [date], draft a pre-meeting brief. Include: who's attending and their likely perspective, what I should be ready to discuss, and 3 questions I should be prepared to answer."

4. **Refine it.** If the brief is missing context (e.g., about the customer's environment), add it:
   > "This customer is in financial services and we're in a late-stage evaluation. Add that context."

5. **Save the brief somewhere useful** (a file, a note, wherever you'd actually read it before the meeting).

### Part 2: Post-meeting follow-up (20 min)

After a meeting (real or simulated with meeting notes you have on hand):

1. **Give Claude Code your raw notes:**
   > "Here are my notes from [meeting]: [paste notes]. Draft a follow-up email to [name] that: confirms the key decisions we made, lists the action items with owners, and sets the next step."

2. **Review the draft.** Adjust tone or specifics as needed.

3. **Ask Claude Code to extract action items as Jira tickets** (preview of Module 4):
   > "List the action items from that email in the format: [owner] | [action] | [due date if mentioned]"

### Part 3: Build your template (5 min)

Write a short note (in `progress.md` or anywhere) of the exact prompt you'd use next time for pre-meeting prep. This is the beginning of your personal prompt library.

---

## Reflection (10 min)

1. What did Claude Code get right about the meeting without you explaining? (CLAUDE.md working.)
2. What did it get wrong that you had to correct?
3. What's your go-to pre-meeting prep prompt? Write it down.

---

## Before You Move On

- [ ] You have a working pre-meeting prep workflow
- [ ] You have a draft follow-up email produced by Claude Code
- [ ] You have a saved prompt you'll reuse
- [ ] You've updated `progress.md`

**Next:** [Module 4 — Jira + Atlassian Workflow](module-4-jira-atlassian.md)
```

- [ ] **Step 2: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-3-calendar-meetings.md
git commit -m "feat: add module 3 — calendar and meeting workflow"
```

---

### Task 5: Module 4 — Jira + Atlassian Workflow

**Files:**
- Create: `claude-poweruser/modules/module-4-jira-atlassian.md`

- [ ] **Step 1: Write module-4-jira-atlassian.md**

Content:
```markdown
# Module 4 — Jira + Atlassian Workflow

**Phase:** Workflow Integration
**Time:** ~1 hour
**Builds on:** Module 3 (action items from your meeting workflow are a natural input here)
**Unlocks:** Module 5

---

## Concept (5 min)

You have Atlassian MCP connected. Claude Code can search Jira, create and update issues, add comments, read Confluence pages, and create new ones — all from conversation.

The goal of this module is to eliminate the copy-paste step between "Claude Code drafted something" and "it's in Jira/Confluence." By the end, you'll have at least one real artifact in Jira or Confluence that Claude Code created entirely.

---

## Task (45 min)

**Choose your scenario.** Pick whichever fits your real work today:

**Option A — Action items from Module 3 → Jira tickets**
Take the action items from your Module 3 follow-up email and have Claude Code create them as Jira tickets.

**Option B — Meeting follow-up → Confluence page**
Take your meeting notes and have Claude Code create a Confluence page summarizing the discussion, decisions, and next steps.

**Option C — Any real piece of work that should be tracked**
Something you've been meaning to put in Jira or Confluence but haven't gotten around to.

### Step-by-step (using Option A as the example)

1. **Start a Claude Code session.**

2. **Give Claude Code the action items** (from Module 3 or your own):
   > "Here are the action items from my call with [customer]: [list]. Create these as Jira tickets in [project key]. Each ticket should have: a title, a one-paragraph description, and an assignee if mentioned."

3. **Review before it creates.** Ask Claude Code to show you what it's going to create first:
   > "Show me what you'd create before actually creating anything."

4. **Approve and create:**
   > "Looks good, go ahead and create them."

5. **Verify in Jira.** Open Jira and confirm the tickets exist and look right.

6. **Try a search and update:**
   > "Find the ticket you just created about [topic] and add a comment: 'Discussed with customer on [date]. Following up by [date].'"

### What to notice

- Did you have to provide the project key? (If so, add it to your CLAUDE.md.)
- Was the ticket description written in your voice or generic? (Refine CLAUDE.md if needed.)
- What would a template for this type of ticket look like?

---

## Reflection (10 min)

1. What Jira project details does Claude Code need to know? Add them to your CLAUDE.md.
2. What's the most common type of Jira ticket you create? Write a prompt template for it.
3. What would a Confluence page template for customer meeting notes look like?

---

## Before You Move On

- [ ] At least one real Jira ticket or Confluence artifact created via Claude Code
- [ ] CLAUDE.md updated with Jira project context (project key, common ticket types)
- [ ] You've updated `progress.md`

**Next:** [Module 5 — Multi-Step Tasks](module-5-multistep-tasks.md)
```

- [ ] **Step 2: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-4-jira-atlassian.md
git commit -m "feat: add module 4 — jira and atlassian workflow"
```

---

## Chunk 3: Modules 5–6

### Task 6: Module 5 — Multi-Step Tasks

**Files:**
- Create: `claude-poweruser/modules/module-5-multistep-tasks.md`

- [ ] **Step 1: Write module-5-multistep-tasks.md**

Content:
```markdown
# Module 5 — Multi-Step Tasks

**Phase:** Compound Tasks
**Time:** ~1 hour (may run longer — let it)
**Builds on:** Modules 3–4 (you'll chain the workflows you built)
**Unlocks:** Module 6

---

## Concept (5 min)

So far you've been asking Claude Code to do one thing at a time. That's still better than chat, but the real step change is when you give it a *goal* with multiple steps and let it work through them.

The difference:
- **Before:** "Read this file." → review → "Now edit paragraph 3." → review → "Now save it."
- **After:** "Here are my meeting notes. Extract action items, create Jira tickets for each, and draft the follow-up email. Show me a summary when done."

Multi-step tasks require more upfront clarity from you — Claude Code needs to know the goal, the constraints, and when to stop and check vs. when to keep going. The skill is writing the right initial prompt.

**Key principle:** Be explicit about what requires your approval and what doesn't.
> "Create the Jira tickets without asking me to approve each one, but show me the follow-up email draft before sending or saving anything."

---

## Task (45 min)

**Choose a real multi-step workflow.** The best candidates are things you do repeatedly that have 3+ steps. Examples:

- Meeting notes → action items → Jira tickets → follow-up email draft
- CVE alert → assess relevance to customer → draft customer advisory
- Customer question → research answer → draft response email
- Weekly status update → pull Jira tickets updated this week → draft report

### Step-by-step

1. **Write your goal prompt before starting Claude Code.** Spend 5 minutes writing the full task description:
   - What are the inputs?
   - What are the steps (in order)?
   - What is the final output?
   - What requires your approval mid-stream?

   Example:
   > "I have meeting notes from a customer call. I want you to: (1) extract all action items with owners and due dates, (2) create Jira tickets in project SEC for each action item I own, (3) draft a follow-up email to the customer that confirms decisions and next steps. Create the tickets without asking me to approve each one — just do it. Show me the follow-up email draft and wait for my approval before saving it anywhere."

2. **Run it.** Paste your goal prompt and the input (meeting notes, document, etc.) into Claude Code.

3. **Resist the urge to intervene.** Let it run until it asks for input or finishes. Note where it went off-track.

4. **Review the output.** For anything that's wrong, note: was it a bad instruction (your prompt was unclear) or a model error (it should have gotten it right)?

5. **Refine the prompt.** Run it again with the same or similar input and a better prompt.

### What to notice

- Where did Claude Code stop and ask for approval? Was that the right place?
- Where did it make a decision you didn't want it to make autonomously?
- What's the minimal set of instructions it needs to run this workflow reliably?

---

## Reflection (10 min)

1. Write down your final prompt for this workflow. This goes in your prompt library.
2. What did you learn about when to let Claude Code run vs. when to gate it?
3. What workflow in your week would you most want to automate with this approach?

---

## Before You Move On

- [ ] A real multi-step task completed end-to-end with minimal mid-stream intervention
- [ ] A saved prompt for this workflow
- [ ] You've updated `progress.md`

**Next:** [Module 6 — Agents & Parallel Work](module-6-agents.md)
```

- [ ] **Step 2: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-5-multistep-tasks.md
git commit -m "feat: add module 5 — multi-step tasks"
```

---

### Task 7: Module 6 — Agents & Parallel Work

**Files:**
- Create: `claude-poweruser/modules/module-6-agents.md`

- [ ] **Step 1: Write module-6-agents.md**

Content:
```markdown
# Module 6 — Agents & Parallel Work

**Phase:** Compound Tasks
**Time:** ~1 hour
**Builds on:** Module 5 (multi-step tasks in a single session)
**Unlocks:** Module 7

---

## Concept (5 min)

In Module 5, you chained steps together in a single Claude Code session — you were present and watching. Agents take this further: you define a goal and Claude Code dispatches sub-agents to work on parts of it, potentially in parallel, potentially while you do something else entirely.

The practical use case for a Field CISO: research tasks. "Research the top 3 competitors and give me a comparison table" is a task where Claude Code can dispatch one agent per competitor, run them in parallel, and synthesize the results — while you're in a meeting.

**How to dispatch an agent in Claude Code:**
In your prompt, use the phrase "use an agent to..." or "dispatch an agent to..." and Claude Code will use its Agent tool to handle the task as a subagent. You can also explicitly reference parallel work:
> "Dispatch three agents in parallel — one for each competitor. Have each agent research [specific questions]. Synthesize their results into a comparison table when all three are done."

**What agents are good at:** Research, analysis, drafting — anything with a clear goal and measurable output.

**What agents are NOT good at:** Tasks that require judgment calls that only you can make, tasks with ambiguous success criteria, anything where you need tight control over the path.

**The review step you always need:** Never publish, send, or file output from an agent without reviewing it. Agents work autonomously — they can go off in a direction you didn't intend. Your review is the final gate.

---

## Task (45 min)

**Choose a research or coordination task** that has multiple independent sub-tasks. Good candidates:
- Research 3 security vendors/competitors and produce a comparison
- Summarize 3 recent threat reports and synthesize key takeaways
- Pull action items from 3 different Jira projects and produce a consolidated status update

### Step-by-step

1. **Define the task clearly.** Write your prompt before starting:
   - What is the goal?
   - What are the independent sub-tasks?
   - What format do you want the result in?
   - What's your review step?

   Example:
   > "I need a competitive comparison of [Vendor A], [Vendor B], and [Vendor C] on these dimensions: [list]. Dispatch agents in parallel to research each vendor. For each vendor, find: their positioning, key differentiators, known weaknesses, and recent news. Synthesize into a comparison table when done. Do not summarize or editorialize — give me the raw facts in the table and I'll draw conclusions."

2. **Start the session and paste your prompt.**

3. **Do something else.** This is the point — you should be able to walk away while the agents work. Check back when it's done.

4. **Review the output critically.** For each fact in the result: does it seem accurate? Is it something you'd be comfortable presenting to a customer?

5. **Note what you'd verify before using it.** Agents can confidently state things that are outdated or wrong. Your calibration as a reviewer is part of the skill.

---

## Reflection (10 min)

1. What surprised you about the quality of the output? Better or worse than expected?
2. What's your minimum review checklist before using agent output in a customer context?
3. What's the most time-consuming research task in your week that you could delegate to agents?

---

## Before You Move On

- [ ] One non-trivial task delegated to agents and returned with usable results
- [ ] You have a minimum review checklist for agent output
- [ ] You've updated `progress.md`

**Next:** [Module 7 — Research: Threat & CVE Analysis](module-7-threat-cve.md)
```

- [ ] **Step 2: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-6-agents.md
git commit -m "feat: add module 6 — agents and parallel work"
```

---

## Chunk 4: Modules 7–8 + Prompt Templates

### Task 8: Module 7 — Research: Threat & CVE Analysis

**Files:**
- Create: `claude-poweruser/modules/module-7-threat-cve.md`
- Create: `claude-poweruser/templates/threat-brief-prompt.md`

- [ ] **Step 1: Write module-7-threat-cve.md**

Content:
```markdown
# Module 7 — Research: Threat & CVE Analysis

**Phase:** Research Mode
**Time:** ~1 hour
**Builds on:** Module 6 (agent-assisted research, web search)
**Unlocks:** Module 8

---

## Concept (5 min)

Customers ask Field CISOs about CVEs, threat actors, and campaigns constantly — often in real time during calls. The ability to produce a credible, business-relevant brief quickly is a core competency.

Claude Code can run a structured research pipeline: search for the CVE or threat actor, pull current information, synthesize it into a brief in your voice and format. With a good prompt template, this goes from 45 minutes of manual research to 10 minutes of review.

**The pipeline:**
1. You provide the CVE ID, threat actor name, or campaign
2. Claude Code searches for current information (NVD, vendor advisories, threat intel sources)
3. Claude Code synthesizes into a structured brief
4. You review, adjust, and use it

**The key to quality output:** A specific output template in your prompt. If you don't specify the format, you'll get a generic summary. Specify exactly what sections you want and what goes in each one.

---

## Task (45 min)

**Choose your subject.** Pick a real CVE or threat actor relevant to a current customer conversation or one you've been asked about recently.

### Part 1: First run — no template (10 min)

Run this prompt and observe the output:
> "Research [CVE-XXXX-XXXX or threat actor name] and give me a brief I could share with a CISO."

Note: what's missing? What's wrong? What's in the wrong format?

### Part 2: Structured run — with template (25 min)

Open `templates/threat-brief-prompt.md`. Fill in the subject and run the full structured prompt.

Review the output:
- Is the business impact framing correct for a non-technical CISO audience?
- Is anything factually wrong or outdated?
- What would you rewrite?

### Part 3: Calibrate your template (10 min)

Update `templates/threat-brief-prompt.md` based on what you'd change. This is the output of the module — a refined, reusable template.

---

## Reflection (10 min)

1. What sections required the most editing? Update the template prompt to get those right the first time.
2. What's your minimum fact-check before sending a Claude Code threat brief to a customer?
3. How long did Part 2 take vs. doing this manually? What's the time saving per brief?

---

## Before You Move On

- [ ] A real threat brief or CVE analysis produced and reviewed
- [ ] `templates/threat-brief-prompt.md` updated with your calibrated version
- [ ] You've updated `progress.md`

**Next:** [Module 8 — Research: Vendor & Competitive Intel](module-8-vendor-intel.md)
```

- [ ] **Step 2: Write templates/threat-brief-prompt.md**

Content:
```markdown
# Threat Brief Prompt Template

Use this prompt for CVE analysis or threat actor briefings. Replace bracketed values.

---

## Prompt

```
Research [CVE-XXXX-XXXX / threat actor name / campaign name] and produce a brief using the structure below. Use web search to find current information. Prioritize: NVD, vendor advisories, CISA KEV, and reputable threat intel sources. Note the date of any sources you use.

## Brief Structure

**Subject:** [CVE ID or threat actor name]
**Date:** [today's date]
**TLP:** WHITE (unless I specify otherwise)

### What Is This
One paragraph. No jargon. Explain it as you would to a CISO who is not a hands-on practitioner.

### Why It Matters
- CVSS score and what it means in practice (not just the number)
- Attack vector: is this exploitable remotely? Does it require authentication?
- Is it being actively exploited in the wild? (cite source and date)
- Which industries or environments are most at risk?

### Affected Environments
- What products/versions are affected?
- Are cloud-native / containerized environments affected differently than traditional?

### What To Do
Concrete actions in priority order:
1. [Immediate action, if any — within 24 hours]
2. [Short-term — within 1 week]
3. [Longer-term hardening]

### Sysdig Relevance (if applicable)
Does Sysdig detect or protect against this? If yes: which capability, which rule or policy?
If no: note that.

### Sources
List URLs and dates for all sources used.
```

---

## Notes on Using This Template

- If the subject is a threat actor (not a CVE), remove the CVSS/affected environments sections and add: TTPs (MITRE ATT&CK), known targets, recent campaigns.
- "Sysdig Relevance" section: remove if not in a customer context where this matters.
- Always verify "actively exploited" claims — Claude Code can be confidently wrong about this.
```

- [ ] **Step 3: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-7-threat-cve.md claude-poweruser/templates/threat-brief-prompt.md
git commit -m "feat: add module 7 — threat and CVE research pipeline + prompt template"
```

---

### Task 9: Module 8 — Vendor & Competitive Intel

**Files:**
- Create: `claude-poweruser/modules/module-8-vendor-intel.md`
- Create: `claude-poweruser/templates/vendor-intel-prompt.md`

- [ ] **Step 1: Write module-8-vendor-intel.md**

Content:
```markdown
# Module 8 — Research: Vendor & Competitive Intel

**Phase:** Research Mode
**Time:** ~1 hour
**Builds on:** Module 7 (same research pipeline, different domain)
**Completes the curriculum**

---

## Concept (5 min)

Field CISOs get asked competitive questions constantly — in evaluations, in QBRs, in casual customer conversations. "How do you compare to [Vendor X]?" or "What's your take on [new technology]?"

The same research pipeline from Module 7 applies here. The difference is the output format: instead of a threat brief, you're producing competitive positioning or vendor analysis. The audiences and use cases vary:

- **For yourself:** Quick background before a call where a competitor might come up
- **For a customer:** "Here's an objective analysis of the vendors you're evaluating"
- **For your sales team:** Competitive positioning and objection handling

Claude Code can do the research. You provide the judgment and the context about your own company that Claude Code can't get from the web.

---

## Task (45 min)

**Choose your subject.** Pick a real competitive or vendor question you've received recently, or one you anticipate in an upcoming customer call.

### Part 1: First run (10 min)

Run this prompt and observe:
> "Give me a competitive comparison of [Vendor A] vs [Vendor B] for a CISO evaluating [use case]."

Note: what's missing? What's wrong? What's generic vs. specific?

### Part 2: Structured run (25 min)

Open `templates/vendor-intel-prompt.md`, fill in the specifics, and run it.

Review the output:
- Is it fair and accurate, or does it have obvious bias?
- Is anything outdated?
- What would you add from your own knowledge?

### Part 3: Add your judgment layer (10 min)

The most valuable part of a Field CISO's competitive analysis is your firsthand experience — what you've actually seen in customer environments, what you know from conversations.

After Claude Code produces the brief, add your own commentary:
> "Add a section called 'Field Observations' and I'll fill it in: [your notes]."

---

## Reflection (10 min)

1. What does Claude Code get right about competitive analysis? What does it miss?
2. What's the most valuable thing *you* add that Claude Code can't?
3. What's your reusable prompt for the competitive questions you get most often?

---

## Curriculum Complete

You've finished the 8-module Skill Ladder. Check your `progress.md` and look at what you wrote in each reflection.

**What you should now be able to do:**
- Give Claude Code a file and get back something useful without re-explaining your context
- Run a meeting workflow (prep brief → follow-up email → Jira tickets) end-to-end
- Delegate research and coordination tasks to agents
- Produce a Field CISO-quality threat brief or competitive analysis in under 30 minutes using saved prompt templates

**What's next (when you're ready):**
- Module B: Customer-facing — using Claude Code in demos and live customer sessions
- Module C: Security operations — threat analysis, vulnerability triage, compliance automation
- Advanced: Hooks, custom automation, building your own tools with Claude Code
```

- [ ] **Step 2: Write templates/vendor-intel-prompt.md**

Content:
```markdown
# Vendor & Competitive Intel Prompt Template

Use this for competitive comparisons or vendor analysis. Replace bracketed values.

---

## Prompt

```
Research [Vendor A] and [Vendor B / or: the landscape for use case X] and produce an analysis using the structure below. Use web search for current information. Note the date of any sources you use. Be objective — if one vendor is stronger in an area, say so clearly.

## Analysis Structure

**Subject:** [Vendor comparison or landscape topic]
**Use Case:** [What the customer is trying to solve]
**Date:** [today's date]

### Quick Take
Two sentences. If a CISO read nothing else, what do they need to know?

### Vendor Profiles
For each vendor:
**[Vendor Name]**
- Core strength: what they are genuinely best at
- Known weaknesses: where they fall short (be specific, not generic)
- Ideal customer profile: who is this actually a good fit for?
- Recent news: funding, product launches, acquisitions, customer wins/losses (with dates)
- Pricing model: how they charge (if publicly known)

### Head-to-Head: [Use Case]
| Dimension | [Vendor A] | [Vendor B] |
|-----------|-----------|-----------|
| [Dimension 1] | | |
| [Dimension 2] | | |
| [Dimension 3] | | |

Dimensions to consider (pick the relevant ones):
- Detection coverage
- Ease of deployment
- Cloud-native support
- Kubernetes/container support
- Integration ecosystem
- Time to value
- Support and services quality
- Compliance coverage

### Bottom Line
Who wins for this use case and why? Be direct.

### Sources
List URLs and dates for all sources used.
```

---

## Notes on Using This Template

- Add a "Sysdig Position" section when you want to include your own company's positioning.
- The "Field Observations" section (added manually after Claude Code's output) is where your firsthand knowledge lives — don't skip it for customer-facing versions.
- Always sanity-check pricing and recent news — Claude Code's training data has a cutoff and web search can miss paywalled content.
```

- [ ] **Step 3: Commit**

```bash
cd /Users/conor.sherman/claude-code
git add claude-poweruser/modules/module-8-vendor-intel.md claude-poweruser/templates/vendor-intel-prompt.md
git commit -m "feat: add module 8 — vendor and competitive intel pipeline + prompt template"
```

---

## Final Step: Remove placeholder .gitkeep files

- [ ] **Step 1: Clean up**

Once modules/ and templates/ have real files, remove the placeholders:
```bash
cd /Users/conor.sherman/claude-code
rm claude-poweruser/modules/.gitkeep claude-poweruser/templates/.gitkeep
git add -u claude-poweruser/
git commit -m "chore: remove .gitkeep placeholders"
```
