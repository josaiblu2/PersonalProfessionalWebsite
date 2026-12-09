---
title: "Human in the Loop Is a Design Decision: Reading Autonomy Levels as an Engineering Spec"
pubDate: 2026-12-07
description: "Profile autonomy levels per function with five separate dimensions and choose where the human sits, using three insertion points and what each one really catches."
coverImage: "./human-in-the-loop-autonomy-levels.jpg"
imageAlt: "Cinematic night shot of a modern cellular tower with three sector antenna panels, overlaid with a vertical stack of luminous horizontal bands of unequal length rising beside it, labeled autonomy"
linkedinUrl: "https://lnkd.in/p/ekWRSf-4"
---

Autonomy level frameworks were written as engineering specifications. They describe, step by step, which parts of a control loop a machine performs and which a person still performs. Used that way they are genuinely useful.

In practice they circulate as scores. An operator states a level, a vendor claims a higher one, and a single number travels through strategy decks describing an entire network. The number is not wrong so much as unusable: it cannot be implemented, verified or audited, because nothing in a real network has one level.

## Autonomy is a property of a function

A network does not run at a level. Individual functions do. The same operator can reasonably run neighbor relation management with no human involvement whatsoever and keep physical tilt changes entirely manual, because the two differ in reversibility, in blast radius and in how fast a mistake becomes visible.

Averaging those into one figure destroys exactly the information an operations team needs. Worse, it creates pressure in the wrong direction: once the level becomes a target, raising it everywhere looks like progress, including in the functions that were deliberately kept manual for good reasons.

The useful replacement is a profile per function rather than a score per network. A loop is scored separately on five dimensions, because a system can be fully autonomous in one and fully manual in the next.

| Dimension | What it asks | Machine | Assisted | Human |
|---|---|---|---|---|
| Sensing | Who collects and validates the state | Automated collection with quality checks | Automated collection, human sanity check | Manual data pull |
| Analysis | Who determines what is happening | Automated root cause or classification | System proposes, human confirms | Human analysis |
| Decision | Who selects the action | System selects within policy | System proposes, human selects | Human decides |
| Execution | Who writes to the network | System writes | System writes after approval | Human writes |
| Intent | Who sets the objective and the bounds | Derived from higher-level intent | System proposes bounds, human sets | Human sets both |

A mature mobility loop might read machine, machine, machine, machine, human: it senses, analyses, decides and acts alone, within objectives a person defines quarterly. A tilt process might read machine, assisted, human, human, human. Both are correct designs. Neither is described by a single number, and the profile tells a new engineer in one line what they are allowed to expect.

The intent row is the one that stays human longest in practice, and a good deal of what gets presented as full autonomy is really a system operating at full execution autonomy under objectives a person still writes. That is worth stating plainly rather than rounding up, as [L4 Autonomous Networks: It Takes More Than Automation](/insights/l4-autonomous-networks/) argues from the architectural side.

Treating autonomy as a property of each function, rather than a grade for the whole network, is itself a marker of where a programme sits on the way from scripts to [governed loops](/insights/net-automation-maturity/).

## The three places a human can sit

"We keep a human in the loop" is treated as a safety statement. It is a placement decision, and the three available placements behave very differently.

**Approval before each action.** The human sees every proposal and authorizes it. This catches the single bad change, which is the failure most people are picturing. It scales worst of all three, and it degrades silently: an engineer asked to approve two hundred changes per day will approve two hundred changes per day, and the approval step remains on the architecture diagram, reassuring everyone who reads it.

**Exception handling.** The system acts alone and escalates only when it crosses a declared boundary: an unusual magnitude, an unusual scope, a cell on a protected list, a verification verdict that came back degraded. This scales well and it catches precisely what the boundary was drawn around, which means the design work moves into drawing the boundaries rather than into the review itself.

**Post hoc review.** Nobody intervenes in the moment; a person reviews what happened on a cadence. This catches systematic error, a loop that is slowly drifting, a policy that no longer fits the season. It will never catch the one bad Tuesday, and pretending otherwise is where most oversight theatre comes from.

The honest way to choose is by volume and by error cost together. Low volume with expensive errors supports approval. High volume with recoverable errors needs exception handling, because approval would collapse into rubber stamping. High volume with expensive errors is the uncomfortable quadrant, and the answer there is usually to reduce blast radius until the errors stop being expensive, rather than to add a reviewer who cannot keep up. The criteria for that judgement are developed in [When Should AI Make The Decision?](/insights/when-ai-should-make-decision/).

## What to write down

A placement that is not specified becomes whatever the tooling defaults to. For each loop, three statements are enough to make the design real: which of the three placements applies, what specifically triggers an escalation to a person, and how long the system waits for that person before it either proceeds or stops. That last one is the field nobody writes and everybody discovers during an incident.

These three statements belong next to the loop's entry in the automation catalogue, alongside the readiness criteria in [Closed-Loop Readiness Scorecard: 8 Checks Before a Loop Touches the Live Network](/insights/closed-loop-readiness-scorecard/). An autonomy level is then something you can calculate from the profile if a board asks for it, which is the correct direction of travel: the spec produces the number, never the other way around.

Autonomy decides who approves a change. Precedence decides which loop goes first when two of them reach for the same cell, which is a different question with its own answer: [The SON-to-rApp Conflict Matrix and a Closed-Loop Guardrail Checklist](/insights/ran-automation-conflict-matrix/).

Defining autonomy profiles for a RAN automation program? [Let's talk](/#contact).
