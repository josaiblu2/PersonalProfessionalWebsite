---
title: "Closed-Loop Automation in the RAN: From Scripts to Governed Loops"
pubDate: 2026-03-03
updatedDate: 2026-12-14
description: "What a closed loop in the RAN actually is, the four maturity levels from scripts to governed loops, and where each decision belongs: rApp, xApp or the node."
coverImage: "./ran-closed-loop-governance-map.jpg"
imageAlt: "Row of cellular towers at night with luminous paths converging above them toward a single lit site, closed-loop automation maturity cover"
linkedinUrl: "https://www.linkedin.com/posts/salvador-ibarra-luna_this-article-presents-a-simple-4-level-model-activity-7434621114875817984-ZmBF"
---

Most telecom leaders agree that automation is no longer optional. The disagreement starts one level down, because we put very different things under the same word. A Python script that saves two hours a week is automation. A system that detects a degradation and corrects it before customers notice is also automation.

Same word. Completely different maturity.

This page is the entry point to everything I have written about closed loops in the RAN. It defines what a closed loop actually is, gives a maturity model that lets engineers and executives use the same vocabulary, sets out where each kind of decision belongs, and ends with a map that routes you from a symptom you are seeing in operations to the question behind it.

## What closed-loop automation means in the RAN

A closed loop is not a feature. It is a writer with standing privileges on the live network, and almost everything that matters follows from that one fact rather than from what the loop claims to optimise.

The term is often used to mean "AI runs the network without humans". That is not what it means. What closes the loop is verification.

### Observe, decide, act, verify

Four steps, and the fourth is the one that separates a closed loop from an automation script:

- **Observe.** Detect a condition from counters, traces, alarms or configuration state.
- **Decide.** Choose an action within policy and context, not just within a rule.
- **Act.** Execute the change safely, inside a window, with a scope someone has bounded.
- **Verify.** Measure the effect, decide whether it worked, and reverse it if it did not.

An automation that stops at *act* is a scheduled change. Only the fourth step makes the system accountable for its own outcome, and it is the step most programmes postpone, because it is the expensive half. Acting is cheap. Waiting long enough for a metric to settle, defining what counts as failure, and having a reversal that someone has actually timed rather than described: that is where the work is.

## The four maturity levels: from scripts to closed loops

A practical model that works for RAN, core, transport and OSS environments.

**Level 1 — Scripts and manual automation.** Where most teams begin. Engineers write scripts to pull counters, generate recurring reports, normalise data sources and automate repetitive configuration. The value is real: time saved and fewer human errors. So are the limits. Automation depends on individuals and tribal knowledge, there is little governance or lifecycle control, and scripts break when the environment changes. At this level automation helps productivity, but it does not change the operating model.

**Level 2 — Workflow automation and orchestration.** The focus shifts from scripts to repeatable processes: triggered by an event or a schedule, executed the same way every time, logged and auditable, integrated with approvals and change management. Automated neighbour audits that open a ticket. Parameter rollouts with staged validation. Self-healing workflows for alarms, with guardrails. Friction drops and consistency rises, but the decisions are still human: the workflow executes steps, people decide what to do.

**Level 3 — Policy-driven automation.** This is where automation starts to scale. Instead of deciding actions, teams define intent: keep call setup success above a threshold, keep PRB utilisation below another, protect enterprise SLA customers in a given area, hold QoE above a floor for key applications. The system then selects actions within boundaries, adjusting mobility parameters, rebalancing load, tuning power, tilts or feature settings. People stop issuing commands and start managing policies, and the same intent can be applied consistently across markets.

**Level 4 — Closed loop.** The goal state and the most misunderstood. The cycle includes verification: detect, decide within policy, execute safely, verify impact and roll back if needed, refine. It is what makes operation stable at scale, and it becomes necessary rather than desirable in multi-vendor environments, under continuous software upgrades, with enterprise SLAs, and in dense networks where manual operation cannot keep up.

A caution that belongs here rather than at the end: the biggest mistake is jumping to Level 4 without building governance and observability first. Closed loops require trust, and trust requires discipline.

## From SON to rApps: what changed and what did not

For years, RAN optimisation ran on RF expertise and a library of custom scripts, often in Python, Perl or Excel macros. That library was the secret sauce. It is no longer enough, and the move to software apps inside the SMO and O-RAN ecosystem is a change of philosophy more than a change of tooling.

What industrialisation buys you is four things scripts cannot give:

- **Scale.** A script that works on 100 cells usually fails on 10,000.
- **Observability.** Apps log, monitor and trace well enough to answer *why* an action was taken and what it did.
- **Governance.** Consistent policies and guardrails, enforceable across a multi-vendor network.
- **Reliability.** Fewer failure modes introduced by a script edited by hand under pressure.

Treating RAN performance as a continuous software process means data ingested through standardised interfaces, degradation patterns detected across cells and KPIs rather than one at a time, actions coordinated across coverage, capacity, mobility and interference instead of isolated parameter changes, and each action validated against its own result.

This also changed the job. Instead of reacting to alarms and tuning parameters by hand, the engineer defines strategies, constraints and objectives that steer the automation. In my experience the most mature networks are not the ones that abandoned RF knowledge, but the ones that embedded it into software-driven workflows.

### Why SON functions fought each other

What did not change is the oldest problem in the field: two functions reaching for the same cell. 3GPP wrote requirements for it more than a decade ago under the name SON coordination, and O-RAN is writing about it again as conflict mitigation. Moving the logic into an SMO does not remove the need for precedence, locks, visibility and revert. It moves the place where they have to be designed.

Which functions actually collide, how each standard names the collision, and the minimum guardrail for each case are set out in [The SON-to-rApp Conflict Matrix](/insights/ran-automation-conflict-matrix/).

## Where each decision lives: rApp, xApp or the scheduler

The textbook answer sorts the layers by time. The scheduler decides in milliseconds. An xApp in the near-real-time RIC works between roughly 10 ms and 1 s. An rApp in the non-real-time RIC works above a second. Research is now pushing a fourth tier below 10 ms, close to the CU and DU, for things like beam management and spectrum sensing that need user-plane data the RICs cannot see in time. That tier is a proposal under investigation, not a ratified part of the architecture, and it is worth saying so plainly while vendors start to market it.

The time axis is correct and incomplete. The axis that decides in practice is **what information the decision needs**, and it cuts in both directions.

**Upward: the node sees it, the centre decides it.** Distributed SON builds neighbour relations from PCI detection. For detection there is no better place: no centralised function knows more about what a cell is hearing than the cell. But deciding whether a detected relation *deserves to stay* needs what the node cannot know, which is site coordinates, distance, position in the grid and tier criteria. When admission is left in the layer that can only detect, the result is not an algorithm failure. It is a correct decision taken with the only information available there: relations declared with cells far outside any sensible radius, neighbour lists that bloat, and PCI confusion appearing where nobody planned it. The centralised function that applies distance and tier criteria does not replace ANR. It completes it, because detection and admission are two different decisions.

**Downward: the centre sees it, the node holds the deciding fact.** A sleeping cell is found by comparing carriers on the same sector over days: if most carry traffic and one does not, something is wrong even though nothing has failed. That comparison needs a window of days and a view across carriers, so the centre is the right place for it, and the usual response is a cell reset escalating to a node reset inside a maintenance window. What that detection does not have is the fault management plane. If the cell already carries an active alarm, a hardware fault for instance, the reset will not fix anything, and the NOC already has the signal and can dispatch a crew. The window is spent on a useless action against a problem that was already identified somewhere else. The inverse is where the same detection earns its place: when there is no alarm, nothing in the NOC shows the cell is asleep, and counters are the only thing that will find it.

The principle under both: **the layer that can see the symptom is not necessarily the layer that holds the information to decide what to do about it.** In neither case is the fix to move the function. It is to give the decision the input it lacks, or to gate the action on the other layer's state. Performance management and fault management are different planes, and a loop built only on counters acts blind to faults that are already declared in the other one.

This is the same idea that governs locking: scope follows influence, not adjacency.

## Guardrails before autonomy

Before a loop is allowed to write to a live network, four demands have to be answerable. They are not good practices to adopt when there is time. They are the price of write access, whether the loop is a vendor SON feature switched on at integration, an rApp from a marketplace or an AI agent proposed for next year.

- **Who writes.** Every parameter should have one owner, and the moment two functions can write the same object something has to decide precedence. The failure mode is not a crash. It is two tools quietly undoing each other on the same cell for months while both report success. See [parameter ownership](/insights/parameter-ownership-automated-ran/).
- **What one decision can reach.** A run that touches twelve cells and a run that touches four thousand are different risks with the same architecture diagram. See [blast radius](/insights/blast-radius-ran-automation/).
- **How you know it worked.** Waiting long enough for the metric to settle, defining failure, and having a reversal someone has timed. See the [verification window](/insights/closed-loop-verification-window/) and [what a rollback actually costs](/insights/rollback-cost-ran-automation/).
- **How you stop it.** A loop you cannot freeze in one step, that is missing from the inventory, or that nothing watches except through the KPIs it is meant to move, will outlive the attention of the team that deployed it.

A programme that cannot answer all four for a given loop is running unattended changes under the name of autonomy. The [16-point guardrail checklist](/insights/ran-automation-conflict-matrix/) turns these into questions you can answer in writing before a production window.

## What to automate first: a map of the questions

The table below is not a summary of each piece. The left column is what the problem looks like from inside operations, before anyone has named it. If none of the symptoms is familiar, the matching question is probably not your priority this quarter, however good the argument for it.

| What you are seeing in operations | The question behind it | Where it is answered |
|---|---|---|
| Someone asks for a capability and nobody can say whether it already ships inside the vendor SON or has to be built. | Where does each automation function live today? | [De SON a rApps](/insights/de-son-a-rapps-mapeo-funciones/) |
| A loop is scheduled to go live next week and the review meeting has no agenda beyond confidence. | Can this loop be trusted with write access yet? | [Closed-Loop Readiness Scorecard](/insights/closed-loop-readiness-scorecard/) |
| The loop reports a win, and the KPI it was fixing drifts back some days later. | How long should it wait before judging its own result? | [Verification Window](/insights/closed-loop-verification-window/) |
| The rollback is described in the design document and nobody has ever executed it under load. | What does reversing this change actually cost? | [What a Rollback Actually Costs](/insights/rollback-cost-ran-automation/) |
| One run touched far more cells than the change ticket implied. | How wide is a single decision allowed to be? | [Blast Radius](/insights/blast-radius-ran-automation/) |
| Two functions keep writing opposite values to the same parameter on the same cell. | Who wins when two loops disagree? | [Conflict Arbitration](/insights/closed-loop-conflict-arbitration/) |
| A parameter changed overnight, three tools can write it, and every team says it was not them. | Who is allowed to write what? | [Parameter Ownership](/insights/parameter-ownership-automated-ran/) |
| Each automation behaves exactly as specified and the network is harder to predict than a year ago. | What does adding loops do to predictability? | [Automatizaciones y predictibilidad](/insights/automatizaciones-red-menos-predecible/) |
| The CM log shows writes that nobody on the call can attribute to a known function. | What is actually writing to this network? | [The Automation Inventory](/insights/automation-inventory-ran-governance/) |
| An rApp works in the lab and no one owns the path from there to production. | How does a loop get from idea to live operation? | [Ciclo de vida de un rApp](/insights/ciclo-vida-rapp-lazo-cerrado/) |
| The proposal on the table is an agent that decides, not a rule that fires. | What changes when the decision maker can reason? | [AI Agents in the RAN](/insights/ai-agents-ran-reasoning-decision/) |
| An auditor asks why one cell was changed on a given night and the answer takes two days to assemble. | Can you reconstruct what changed and why? | [Explicabilidad](/insights/explicabilidad-automatizacion-ran/) |
| Approval was kept for every action, so the queue is now the bottleneck and the approver signs without reading. | Where should the human sit in this loop? | [Human in the Loop](/insights/human-in-the-loop-autonomy-levels/) |
| A loop stopped running three weeks ago and no alarm said so. | Who watches the automation itself? | [The Loop Nobody Monitors](/insights/who-monitors-ran-automation/) |

If you want one starting point: take the last thirty days of configuration changes and try to attribute every write to a named function with a named owner. Whatever fraction you cannot attribute is the real scope of the governance work, and it is usually the number that changes the conversation with management.

## Decision latency: the metric behind the business case

5G, cloud-native cores, multi-vendor RAN and enterprise SLAs all increase operational complexity. The traditional approach of manual analysis, manual change and manual validation creates a bottleneck that grows with every new feature, band and integration layer.

I call it decision latency. Your network can deliver 10 to 20 ms on the radio link while the internal decision takes days: approvals, maintenance windows, cross-team handoffs, risk management, validation cycles. Automation maturity is fundamentally about reducing that latency safely.

As you move up the curve, three outcomes improve predictably. Operational speed improves because decision latency shrinks. Service stability improves because problems are detected and corrected earlier. Business alignment improves because policies can be written in terms of customer experience and SLA intent. This is why automation is not only an OPEX story: it is also revenue protection.

A quick self-assessment. Are optimisations dependent on individual experts, or are they repeatable processes? Do changes have auditability, guardrails and rollback built in? Are you managing through policy and intent, or through commands? Do your automations verify their own outcomes? If most answers lean manual, you are at Level 1 or 2, and the honest next step is Level 3, not Level 4.

## Frequently asked questions

**If the vendor's SON already ships with the equipment, why add a centralised layer on top?**

Because they are not doing the same job. The vendor's distributed SON is unbeatable at what it can observe directly from the node, in the time it has to observe it. A centralised layer sees across sites, carriers and vendors, and applies criteria the node has no access to. The neighbour case earlier on this page is the clearest example: detection belongs at the node, admission belongs above it. The question to ask is not which one you need. It is which decisions need information the node cannot have.

**Does this work in a multi-vendor environment?**

It has to, and that is usually where the value is. The most instructive network I worked on belonged to a Tier-1 US operator that had absorbed another carrier and ran five RAN vendors at the same time. I supported the validation of a new voice fallback optimisation capability as a new product introduction in that environment. Multi-vendor is not an edge case to support eventually. It is the reason a centralised, policy-driven layer exists: it is the only place where one intent can be expressed once and applied consistently across equipment that does not agree on anything else.

**rApp, xApp, dApp: what is the difference?**

They are separated by how fast the decision has to be made and where it runs. An rApp runs in the non-real-time RIC and works above one second: policy, planning, slow optimisation. An xApp runs in the near-real-time RIC, roughly 10 ms to 1 s: mobility and handover control, anything that has to respond to live conditions. dApps are a proposal for a tier below 10 ms, running at the CU and DU, for functions like beam management and spectrum sensing that depend on user-plane data the RICs cannot get in time. The first two are in the O-RAN specifications. The third is under investigation in O-RAN research groups, so treat it as a direction, not as something you can procure.

**How does an SMO reduce total cost of ownership?**

Not mainly by replacing headcount. It reduces TCO by removing repeated integration work, by making one optimisation policy reusable across vendors and markets instead of rebuilt per domain, and by shortening decision latency, which is where most operational cost actually hides. The savings that show up in a business case are usually in avoided truck rolls, avoided escalations and faster corrective action, not in the automation licence itself.

**Is Level 4 the target for everyone?**

No, and treating it as a target is how programmes get into trouble. Level 4 is appropriate where the volume or the speed of decisions exceeds what people can handle, and where governance and observability already exist to support it. A network operating well at Level 3, with clear intent and solid guardrails, is in better shape than one that jumped to closed loops without an inventory, an owner per parameter or a tested rollback. The right target is the lowest level that solves your actual bottleneck.

**What is a network digital twin, and do I need one?**

A model of the network faithful enough to test a decision before it reaches production. In automation terms, it is where a loop can be exercised against realistic conditions without a maintenance window, which matters most for the actions that are expensive to reverse. It is a serious engineering investment and it is early: useful for validating high-impact changes, not a prerequisite for closing your first loop. I have written about [digital twins and autonomous networks](/insights/ran-digital-twin-autonomous-networks/) and [what a RAN digital twin is for](/insights/digital-twin-ran/).

## Where to go from here

Network automation maturity is not measured by how many scripts you have. It is measured by how reliably you can turn intent into validated outcomes, at scale, across markets and across vendors.

In 5G, the most important latency is often not in the radio link. It is in the organisation, and automation maturity is how you reduce it.

If you are putting closed-loop automation on a roadmap and want a second opinion on the sequence before the first loop writes to the live network, [let's talk](/#contact).
