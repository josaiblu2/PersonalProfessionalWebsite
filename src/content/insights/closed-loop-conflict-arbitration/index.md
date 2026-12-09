---
title: "Conflict Arbitration: When Two Closed Loops Want Opposite Actions"
pubDate: 2026-11-30
description: "Design conflict arbitration for closed loop RAN automation with precedence rules, O-RAN conflict types and a five pair arbitration matrix."
coverImage: "./closed-loop-conflict-arbitration.jpg"
imageAlt: "Two robotic actuator arms converging on a single illuminated parameter dial beneath a raised arbiter module that grants access to one of them, cinematic deep blue and teal telecom scene illustrating conflict arbitration in closed loop automation"
linkedinUrl: "https://lnkd.in/p/gJbFNhhK"
---

Most autonomy material describes a single loop: it observes, decides, acts and verifies. A production network does not run one loop. It runs mobility optimization, load balancing, energy saving, coverage shaping, neighbor management and, increasingly, rApps and agents with objectives of their own. They coexist, and they write to an overlapping set of parameters.

3GPP has a name for what happens next. It calls it a SON conflict, and it treats the handling of that conflict as a problem in its own right, separate from any individual function. Worth noting that TS 28.313 specifies the use cases, requirements and procedures for SON functions, but not their algorithms. The standard tells you what a function is accountable for. It leaves the behaviour to the vendor, and the coexistence to you.

The classic answer predates everything we now call AI. No function writes straight to the network. Each one requests permission, and a coordination layer above them decides who proceeds. The SON platform I worked with was built on exactly that principle, with an arbiter module holding the precedence rules. That design choice is easy to overlook, because when arbitration works nobody talks about it.

## What O-RAN actually gives you

The move to O-RAN did not carry that coordination layer over automatically. The Alliance treats conflict as a first class concern: Working Group 3 published a dedicated conflict mitigation technical report in October 2024, and the Near-RT RIC architecture includes a conflict mitigation component responsible for detecting and resolving conflicts between xApp decisions. Read the status of that document carefully: it is a technical report, not a normative specification, and its scope is restricted to E2 related conflicts between xApps. That matters, because it means the coordination layer is described for you, not mandated for your vendor.

The useful part is the taxonomy. Conflicts get separated by how detectable they are:

- Direct conflict. Two functions act on the same parameter or the same object. One xApp assigns a user to a cell, another immediately assigns the same user elsewhere. This is the detectable case, and pre action resolution handles it by inspecting what a function is about to modify before the change reaches the network.
- Indirect conflict. Two functions write different parameters that influence a shared outcome. Nothing overlaps on the write path, so a parameter level check sees nothing wrong.
- Implicit conflict. The interaction only becomes visible in the KPIs, after both actions have landed, with no traceable link back to either decision.

The order matters. Your platform probably handles the first category. The failures that damage trust in automation live in the second and third, where the only evidence is a metric moving for reasons nobody can attribute.

## The arbitration matrix

Precedence is not a single global ranking. It depends on the pair and on the network state. This is a matrix worth using as a starting point when reviewing a multi loop setup.

| Conflict pair | What they share | How it surfaces in the KPIs | Who should win |
|---|---|---|---|
| Mobility optimization and load balancing | Handover offsets on the same adjacency | Offsets move back and forth across consecutive periods while cell edge throughput degrades | Load balancing inside a declared congestion window, mobility optimization outside it |
| Energy saving and capacity management | Availability of a carrier or layer | Traffic concentrates on the remaining layer and the balancing function keeps targeting a resource that is switched off | Capacity always. Energy saving acts only inside a validated low traffic envelope |
| Coverage and capacity optimization and mobility optimization | The coverage footprint that defines handover borders | Mobility tuning re-converges after every tilt or power change and never reaches a stable baseline | Coverage shaping wins, but it must trigger a mobility re-baseline and freeze that function for the verification window |
| PCI management and neighbor relation management | Cell identity and the neighbor list that depends on it | Handover failures appear in a cluster right after a reassignment, with neighbor entries pointing at an identity that moved | PCI management wins. Neighbor management waits for topology convergence |
| A Non-RT policy and a Near-RT action on the same cell | The control objective, expressed at two different time scales | A policy level target and a per cell real time decision pull in opposite directions within the same reporting period | The slower loop sets the envelope, the faster loop acts inside it |

That last row is the general rule the other four are special cases of. When two loops disagree and they operate at different time scales, the slower one owns the boundary and the faster one owns the move. A function that needs to react in milliseconds cannot also be the one that decides what is safe, and the reasoning behind that separation is laid out in [where each automation function lives](/insights/de-son-a-rapps-mapeo-funciones/).

## Writing precedence that survives production

Four properties separate a precedence rule from a preference.

It is explicit. Written down, versioned, reviewable by someone who did not build the loop. An arbitration rule that exists only in the behaviour of a platform is not auditable.

It is conditional on state. "Load balancing wins" is incomplete. "Load balancing wins while the cell is above the congestion threshold" is a rule, because it names the condition under which the other function regains control.

It is observable after the fact. When two loops disagreed, the record should show which one proceeded and why. Without that, every postmortem turns into archaeology.

It covers the deadlock. Two functions both blocked, each waiting for the other, is a real outcome. Somebody has to decide what the network does when no rule applies, and the safe answer is usually that nothing moves and a human gets notified.

## Why agents make this harder

An rApp or an agent that reasons over an objective does not arrive with a declared parameter list. That breaks the mechanism quietly, because pre action inspection assumes you can diff an intended change against what other functions own. When the action space is open ended, the arbitration layer cannot check what it cannot enumerate.

The workable approach is to invert it. Instead of inspecting every possible action, declare the envelope each agent may act within, and let the arbitration layer own the envelope rather than the action. That is the same discipline described in [what L4 autonomy actually requires](/insights/l4-autonomous-networks/), and it is the reason guardrails belong in the orchestration layer and not inside each function.

Before any of this goes near a live network, the governance questions matter more than the algorithm, and you can score a loop against them with the [closed loop readiness scorecard](/insights/closed-loop-readiness-scorecard/).

Arbitration becomes necessary at a specific point in a programme's evolution, not from day one. Where that point falls is part of [closed-loop automation maturity](/insights/net-automation-maturity/).

If you are designing arbitration for a multi loop environment and want a second pair of eyes on the precedence model, [get in touch](/#contact).
