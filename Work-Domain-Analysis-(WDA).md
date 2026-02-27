Good question — and you’re very close.

Work Domain Analysis (WDA) is related to system analysis, but it is more specific and more structured.

It comes from Cognitive Work Analysis (CWA) and is widely used in safety-critical systems (aviation, defence, healthcare, nuclear systems).

Let me explain it clearly.

🔷 What Is Work Domain Analysis (WDA)?

Work Domain Analysis is a method used to understand:

What the system is, what constraints it operates under, and what must be achieved — independent of any specific person or procedure.

It does NOT start with:

“What does the operator do?”

“What is the current workflow?”

Instead it starts with:

What is the purpose of the system, and what constraints shape behaviour?

🔷 Is It System Analysis?

Yes — but not just technical system analysis.

It analyses a socio-technical system, meaning:

Technology

Humans

Organisational constraints

Environment

Goals

Safety requirements

It is deeper than a simple component diagram.

🔷 Core Idea of WDA

WDA models the system using an “Abstraction Hierarchy”.

This hierarchy answers five levels of questions:

1️⃣ Functional Purpose
→ Why does the system exist?
(e.g., Protect national infrastructure)

2️⃣ Values & Priority Measures
→ What defines success?
(e.g., minimise risk, maintain availability)

3️⃣ Purpose-Related Functions
→ What must the system do?
(e.g., detect intrusion, verify credibility)

4️⃣ Object-Related Processes
→ How do components behave?
(e.g., evidence fusion, belief updating)

5️⃣ Physical Objects
→ What physical/digital components exist?
(e.g., sensors, analysts, AI modules)

🔷 What WDA Focuses On

WDA focuses on:

Constraints

Relationships between components

Dependencies

What must hold true for safe operation

It does not focus on:

Specific people

Specific tasks

Specific workflows

That comes later in Cognitive Task Analysis.

🔷 How This Relates to AiTASHA

In your project:

You could use WDA to:

Map the defence decision ecosystem

Define system purposes (e.g., defensible triage)

Identify constraints (uncertainty tolerance, accountability)

Map relationships between credibility layer, DBN ensemble, and human teams

Clarify authority boundaries

That would strengthen your human-factors alignment.

🔷 Simple Interview Answer

If they ask:

“What is Work Domain Analysis?”

You can say:

“Work Domain Analysis is a human factors method used to model the structure and constraints of a socio-technical system. It focuses on system purposes, functions, and relationships rather than specific tasks. It helps ensure that system design aligns with operational goals and safety constraints.”

🔷 Even Shorter Version

“Work Domain Analysis examines the goals, constraints, and structure of a socio-technical system to ensure design supports safe and effective decision-making.”

# WDA
Work Domain Analysis (WDA) is a method from Cognitive Work Analysis used to understand a complex sociotechnical system by modelling the constraints and purposes that shape work — independent of any single person’s preferred procedure.

In AiTASHA terms: CTA captures how analysts currently think.
WDA captures what the system must achieve and what constrains decisions (missions, risks, resources, rules, information flows). It’s ideal for defence because tasks and tools change, but constraints remain.

What WDA produces (the key output)

A structured model (usually an Abstraction Hierarchy) that links:

Why (mission goals, values)
→ What (functions the system must perform)
→ How (processes/resources/objects that enable it)

This becomes a requirements backbone for:

DBN structure (states, constraints, transitions)

Due diligence checklist dimensions

Interface design (EID)

Authority/oversight boundaries

WDA step-by-step (practical, interview-ready)
Step 1 — Define the work domain boundary

Pick the domain slice: “intelligence triage and acquisition support for national security assessments”.

Define scope: organisations involved, time horizon, decision points, security constraints.

Deliverable: a 1-page scope statement.

Step 2 — Collect domain data (triangulate)

Use multiple sources:

Policy/procedures (where available)

Interviews/workshops with analysts and stakeholders

Observations or scenario walk-throughs

Artefacts: example reports, dashboards, handover notes, escalation forms

Deliverable: evidence pack + notes on constraints.

Step 3 — Build the Abstraction Hierarchy (AH)

This is the core WDA model. Build it top-down, then refine bottom-up.

Level 1: Functional purpose (Why do we exist?)

e.g., protect national security, reduce risk, support defensible judgements

Level 2: Values & priorities (What “good” means)

timeliness, accuracy, defensibility, proportionality, minimising harm, resource efficiency

Level 3: Purpose-related functions (What must the system do?)

triage, corroborate, assess credibility, manage uncertainty, recommend acquisition, audit reasoning

Level 4: Object-related processes (General how)

fuse sources, check provenance, assess contradictions, update belief, allocate analyst attention

Level 5: Physical objects/resources (With what)

data sources (SIGINT/IMINT/HUMINT/OSINT), tools, databases, staff roles, secure environments, time budget

Deliverable: a single-page hierarchy diagram.

Step 4 — Identify constraints and trade-offs explicitly

For each level, document constraints such as:

time pressure

limited analysts

classification/security restrictions

adversarial deception

incomplete/contradictory sources

accountability / oversight requirements

Deliverable: constraint list mapped to AH nodes.

Step 5 — Map information flow and control boundaries

Who can access what information?

Who can authorise acquisition?

Where do handovers occur?

What decisions require escalation?

Deliverable: simple information flow / authority map.

Step 6 — Validate with stakeholders (workshop)

Present the AH and constraints to analysts/managers.

Ask: “Does this represent your domain? What constraints are missing? What trade-offs dominate in practice?”

Iterate.

Deliverable: validated WDA model.

Step 7 — Translate WDA into design requirements (AiTASHA link)

Use WDA outputs to drive:

DBN design

Nodes for mission-relevant states and constraints

Variables for resource limits, risk tolerance, time pressure

Transition logic reflecting operational constraints

Due diligence checklist

Checklist categories aligned to constraints (provenance, corroboration, contradiction, source maturity, operational cost of error)

EID interface

Make constraints and trade-offs visible (uncertainty boundaries, resource/time pressure indicators, “what would change this?”)

VoI logic

Focus collection on constraints that are remediable (epistemic uncertainty) and avoid over-collection under irreducible ambiguity (aleatoric)

One-sentence interview answer

“WDA models the intelligence work domain in terms of purposes, constraints, and resources using an Abstraction Hierarchy, validated with stakeholders, then translates those constraints into DBN structure, due-diligence checklist dimensions, and ecological interface requirements.”

If you want, I can also give you a slide-sized Abstraction Hierarchy template tailored to AiTASHA (5 levels with example bullets) so you can drop it into Slide 4 or an appendix slide.