## 4) How to Use It (Workflow)

### Step 1 — Provide the core inputs

Always include:

* **Audience:** who will use this? (new hires, AE, CSM, Support, leadership)
* **Goal:** what should they do differently after reading/training?
* **Format:** (playbook, training module, quick reference, prompt template, etc.)
* **Context/source:** notes, product docs, transcript, existing draft
* **Constraints:** tone, length, sections, must-include items

### Step 2 — Let the GPT run structured output

It will:

* Ask only what it needs (intake)
* Route to the right pattern (runner)
* Produce a publishable artifact with consistent formatting

### Step 3 — Review + finalize (human-in-the-loop)

* Validate accuracy against source-of-truth
* Add company-specific details, links, owners, dates
* Publish to the enablement hub and announce

---

## 5) Prompt Patterns Library (Copy/Paste)

### Pattern 1: Draft a playbook

**Prompt**

> Create a **[ROLE] playbook** for **[TOPIC]**.
> Audience: **[WHO]**. Goal: **[BEHAVIOR CHANGE]**.
> Include: Overview, When to use, Step-by-step process, Talk track, Examples, Pitfalls, FAQ, Checklist, Metrics.

### Pattern 2: Standardize a doc

**Prompt**

> Rewrite the content below into our enablement standard:
>
> * Scannable headings
> * Step-by-step instructions
> * Role-based callouts
> * “Common pitfalls” section
> * Final checklist
>   Keep meaning the same; improve clarity.
>   Content: **[PASTE]**

### Pattern 3: Training module

**Prompt**

> Build a **[DURATION]** training module on **[TOPIC]** for **[AUDIENCE]**.
> Include: learning objectives, agenda, facilitator script, slides outline, activity/role-play, knowledge check, follow-up resources.

### Pattern 4: Objection handling pack

**Prompt**

> Create an objection handling guide for **[AUDIENCE]** on **[TOPIC]**.
> Output: objection → why it happens → response framework → talk track examples → do/don’t → practice prompts.

### Pattern 5: Enablement announcement (internal)

**Prompt**

> Draft an internal announcement for **[ASSET/LAUNCH]**.
> Include: what changed, who it affects, when to use it, where to find it, next steps, owner, and a 3-bullet TL;DR.

---

## 6) Guardrails & Quality Bar

### Do

* Provide audience + goal + format upfront
* Paste source material when accuracy matters
* Request “checklists,” “examples,” and “pitfalls” to make it actionable
* Ask for “versioning + owners” sections for anything published

### Don’t

* Treat it as a source of truth when you haven’t supplied source material
* Publish outputs without SME review on product/process specifics
* Use it for off-scope general chat (it will optimize for enablement artifacts)

### Quality checklist (for reviewers)

* [ ] Correct for the stated audience and role
* [ ] Clear steps and actionability (not just concepts)
* [ ] Consistent tone/structure with enablement standards
* [ ] Includes examples, pitfalls, and a checklist
* [ ] States ownership, version/date, and links to source-of-truth

---

## 7) Training Plan (60 minutes)

### Audience

Enablement team + early adopters (PMM, Sales Ops, Support leads)

### Agenda

1. **Why this GPT exists** (5 min)
2. **What it’s best at** (10 min) — playbooks, trainings, standardization
3. **How to prompt it** (15 min) — intake inputs, patterns
4. **Live demo** (15 min) — messy notes → polished playbook
5. **Hands-on exercise** (10 min) — participants create one asset
6. **Share-out + QA** (5 min)

### Exercise

Give everyone the same messy paragraph and ask for:

* A standardized one-pager
* A checklist
* A “pitfalls + FAQ” section

---

## 8) Internal FAQ

**Q: When should I use this vs. writing myself?**
Use it whenever you need a consistent first draft, a standardized rewrite, or a repeatable template.

**Q: Will it make up details?**
It can if you don’t provide source material. For accuracy-sensitive topics, paste the source and ask it to “avoid adding new facts.”

**Q: Can it match our enablement brand voice?**
Yes—include tone guidance (e.g., “direct, friendly, skimmable”) and required section headers.

**Q: How do we keep docs current?**
Add owner + review date. Use a quarterly refresh workflow and store templates centrally.

---

## 9) Rollout Plan (Lightweight)

### Phase 1 — Pilot (1–2 teams)

* Pick 2–3 repeatable deliverables (e.g., launch FAQ, objection guide, onboarding module)
* Measure: time-to-first-draft, reuse rate, stakeholder satisfaction

### Phase 2 — Standardize

* Publish prompt patterns + quality checklist
* Create a template library (“golden examples”)

### Phase 3 — Scale

* Office hours
* Add it to onboarding for PMM/Enablement/Sales Ops
* Establish governance (owners, versioning, refresh cadence)

---

## 10) Success Metrics (Practical)

* **Time saved:** avg time to first draft (baseline vs after)
* **Reuse:** # of times templates/assets are reused per quarter
* **Consistency:** reviewer score using quality checklist
* **Adoption:** # of active users / week and # of artifacts created
* **Downstream impact (optional):** ramp time, enablement NPS, content findability

---
