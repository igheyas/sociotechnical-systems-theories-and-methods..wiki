# what is cognitive task analysis and how it is done say step by step
Cognitive Task Analysis (CTA) is a set of methods for making expert thinking visible: how people notice cues, form hypotheses, manage uncertainty, and decide under time pressure. In AiTASHA terms, CTA is how you elicit analysts’ mental models so you can design the checklist, DBN structure/priors, and interface prompts.

What CTA produces

A map of decisions (what choices analysts make)

The cues/evidence they rely on (and what they ignore)

Their reasoning steps (how they combine cues)

Uncertainty handling (what “enough confidence” looks like)

Failure modes (where errors/overload happen)

Collaboration & accountability (handoffs, oversight, authority)

CTA step-by-step (practical, interview-ready)
Step 1 — Define the target task and boundary

Pick 1–2 representative tasks (e.g., triage incoming reports; decide whether to request more collection).

Define scope: inputs, timeframe, what “good performance” means.

Step 2 — Select experts and scenarios

Recruit experienced analysts (different levels if possible).

Choose 3–6 realistic scenarios (routine, ambiguous, adversarial/degraded source, time-critical).

Prepare artefacts: example reports, timelines, dashboards, message snippets (sanitised/synthetic if needed).

Step 3 — Elicit “task flow” first (what happens)

Use a short structured interview to capture:

Stages of work (screen → interpret → corroborate → escalate)

Key decision points

What triggers escalation or acquisition

Deliverable: a first-pass workflow / decision map.

Step 4 — Do “knowledge elicitation” (how they think)

Use 2–3 CTA techniques (choose based on access):

A) Critical Decision Method (CDM) interview

Ask them to recall a specific challenging case.

Walk through a timeline: What happened? What did you notice? What did you rule out? What would you have needed to be more confident?

B) Think-aloud on scenario walkthrough

Give a scenario and ask them to verbalise reasoning in real time.

Capture cues, hypothesis changes, and confidence shifts.

C) Structured probing questions (very effective)
Ask repeatedly:

“What cues mattered most here?”

“What would make you change your mind?”

“What would you do if this source was new/untrusted?”

“What is the cost of being wrong in each direction?”

“When do you stop and escalate?”

Step 5 — Capture uncertainty + credibility judgements explicitly

This is the AiTASHA-critical part:

How do they judge the credibility of reported feature values (provenance, corroboration, novelty, contradiction)?

What does “epistemic uncertainty” look like (missing info) versus “aleatoric” (genuine ambiguity)?

What thresholds or rules-of-thumb trigger “collect more” vs “act now”?

Deliverable: candidate checklist dimensions + confidence/uncertainty rules.

Step 6 — Model the outputs into structured artefacts

Turn transcripts into:

Decision Requirements Table (decision → required cues → uncertainty factors → accountability owner)

Cue–Hypothesis mapping (which cues support which hypotheses)

If–then rules / prompts (refinement questions that the interface can ask)

Failure modes (automation bias risk points, overload points)

Step 7 — Validate with participants (member checking)

Show the extracted maps back to analysts.

Ask: “Is this accurate? What’s missing? What’s wrong?”

Iterate until they agree it represents real practice.

Step 8 — Translate into system design inputs

Use CTA outputs to:

Define DBN nodes/edges (hypotheses, indicators, context, analyst state)

Define which features go into the due-diligence checklist (feature-level credibility inputs)

Define interface elements (uncertainty boundaries, contradictions, “what would change this?”)

Define VoI triggers (“collect more when epistemic dominates and impacts hypothesis”)

One sentence you can say in the interview

“CTA is how I elicit analyst mental models—decisions, cues, and uncertainty handling—using CDM and scenario think-aloud, then validate the resulting decision landscape and translate it into DBN structure, checklist design, and interface refinement prompts.”

If you want, I can also give you a 10-bullet CTA slide version (very compact) for Slide 4.