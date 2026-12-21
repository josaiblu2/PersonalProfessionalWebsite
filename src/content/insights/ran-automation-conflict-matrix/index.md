---
title: "The SON-to-rApp Conflict Matrix and a Closed-Loop Guardrail Checklist"
pubDate: 2026-12-08
description: "Two closed loops want the same cell. This conflict matrix maps SON and rApp collisions to 3GPP and O-RAN terms, with a 16-point checklist for live networks."
coverImage: "./ran-automation-conflict-matrix.jpg"
imageAlt: "RF coverage prediction plot in dark blue and teal: one sector lobe highlighted as contested, a solid path applying a CCO tilt and power change, a dashed path from MRO blocked at the edge of the locked influence zone"
featured: true
linkedinUrl: "https://lnkd.in/p/eKXjUSRa"
fieldKit: "/assets/field-kit/ran-automation-conflict-matrix-field-kit.pdf"
---

Every closed-loop project eventually reaches the same question: what happens when two automations want to move the same cell in opposite directions?

It is an old question. 3GPP wrote requirements for it more than a decade ago under the name SON coordination. O-RAN is writing about it again under the name conflict mitigation. The vocabulary changed. The problem did not.

This page puts both vocabularies side by side, adds what I learned operating a C-SON platform that had a precedence arbiter, and ends with a checklist you can use before letting any loop act on a live network. It assumes you already know which loops are running: if you do not, [the automation inventory](/insights/automation-inventory-ran-governance/) comes first, and this page comes second.

## What a conflict is, in standard terms

3GPP defines "SON functions in conflict" as the situation where several SON functions try to change the same or associated configuration parameters of the same or associated nodes, so that at least one of them cannot reach its target (TS 28.627, clause 4.3). "Associated" matters: it covers a cell and its neighbours, or the power, azimuth and tilt of one cell.

SON coordination is then defined as detecting, preventing or resolving those conflicts so that the functions follow the operator's policy (same clause).

O-RAN describes three classes of conflict between applications in the Near-RT RIC architecture (O-RAN.WG3.TS.RICARCH-R004-v07.00), and has also published a technical report dedicated to conflict mitigation in the Near-RT RIC, scoped to E2-related conflicts between xApps (O-RAN Conflict Mitigation, v1.00):

- **Direct:** contradicting decisions on the same parameters.
- **Indirect:** decisions on different parameters that influence the same area of RAN operation.
- **Implicit:** influences that are hard to observe and attribute.

The useful difference between the three is what you can do about each, and the architecture document is explicit. Direct conflicts are mitigated by pre-action coordination: something decides whether a change is applied at all, or in which order. Indirect conflicts are resolved by post-action verification: the actions execute, the effect on the target metric is observed, and one of them may be rolled back. Implicit conflicts are the hardest, because the dependency is difficult or impossible to observe in the first place; the practical escape is to design around them, keeping applications on different parameters.

## The conflict matrix

One thing before the table. The O-RAN class in the fifth column is my own mapping. Neither 3GPP nor O-RAN assigns these labels to the 3GPP cases below: O-RAN defines the classes for applications in the RIC. I use them here because they name the kind of coupling in each row better than anything in the 3GPP text does.

| Functions | What they share | How they collide | 3GPP reference | O-RAN class | Minimum guardrail |
|---|---|---|---|---|---|
| Handover optimization (MRO) and load balancing (MLB) | Handover parameters: CIO, hysteresis, time-to-trigger | Opposite directions, or same direction at different scale. One lowers the CIO from cell A to B to stop too-early handovers; the other raises it to offload A | TS 28.628, 4.7.3.4 | Direct | Priority or weights set by operator policy. The standard notes prevention is hardly possible unless one function is switched off |
| Cell outage compensation (COC) and energy saving | Coverage of a cell that is asleep | The cells meant to cover a sleeping cell go into outage, so nobody covers it | TS 28.628, 4.7.3.1 | Indirect | The sleeping cell must wake up, or not enter energy saving, until the compensating cells recover. The standard says prevention is hardly possible, except making the cells as outage proof as possible |
| COC, Capacity and Coverage Optimization (CCO) and energy saving | RF settings of the same cell: TX power, tilt, azimuth | All three want to change coverage of the same cell in the same period; after an outage recovers, CCO and energy saving can push tilt in opposite directions | TS 28.628, 4.7.3.2; Annex B.1 to B.3 | Direct | Priority between the functions, or decisions based on cell state (for example, no reconfiguration of a cell that is compensating an outage). On the standard's own terms this is a should and a may, not a must: the coordination function should check whether the cell can serve both roles at once, and may disallow the second if it cannot. On prevention the standard is blunt: hardly possible, with no exception offered |
| COC and automatic neighbour relations (ANR) | Neighbour relations | Compensation changes the topology and creates new neighbour relations; if ANR was switched off to save resources, they are never learned and handover suffers | TS 28.628, 4.7.3.3 | Indirect | ANR watches for outage and compensation in its area, checks the affected neighbour relations and is reactivated if needed. Here too the standard says prevention is hardly possible, except making the cells as outage proof as possible |
| Capacity and Coverage Optimization and handover optimization | The handover boundary and the overlap between adjacent coverage areas | CCO moves the boundary physically, by changing tilt and TX power; handover optimization and load balancing move it only nominally, by changing CIO, hysteresis and time-to-trigger. Both act on the same boundary by different means. Because each loop decides on a KPI window that looks backwards, a CCO change leaves the other loops optimizing against coverage that no longer exists. The damage is twofold: the loops work from a stale picture, and attribution breaks, so neither an improvement nor a degradation can be assigned to either loop | TS 28.627, 4.3 (dependency example) | Indirect | Precedence by arrival: the first loop to open an action on the cell holds it, and other loops acting on the same neighbourhood are locked out of that cell or zone until it is released. A settling period after release, long enough for the next loop's KPI window to reflect the new coverage |
| Antenna tilt and cell individual offset | The handover boundary | Different parameters, same boundary | Example from the research literature | Indirect | Parameter grouping before the change is accepted |
| A loop maximizing quality for a user group and a loop minimizing handovers | Nothing explicit | No shared parameter; the effect only shows in KPIs | Example from the research literature | Implicit | Last-resort detection, not prevention: monitor the agreed KPIs against a defined stop condition. What that condition has to contain is below the table |

The first row is the one most teams meet first, and it is written into the standard. That is worth remembering the next time someone presents MRO against MLB as a new discovery. Whether two functions in the same row ever actually meet is a separate question, and a measurable one: [how many hours a day a cell sits under two loops at once](/insights/automatizaciones-red-menos-predecible/).

The CCO row deserves a note on method, because its guardrail does not follow the mapping. O-RAN assigns the indirect conflict to post-action verification: let the actions execute, observe the target metric, roll one back if needed. In this row that remedy has nothing to stand on. Once CCO has moved real coverage, neither the improvement nor the degradation can be attributed to either loop, so no measurement tells you which one to revert. That is why the guardrail there is a pre-action one, borrowed from the direct-conflict playbook: lock the cell, grant precedence by arrival, and let the KPI window catch up before the next loop is allowed in. The class is still indirect. What fails is the remedy the class suggests.

The last row needs the opposite caveat. It is an implicit conflict, and O-RAN is candid about that class: the dependency is difficult or impossible to observe, so the suggested escape is to design around it and keep the applications on different parameters. Those two loops are already on different parameters, and they interfere anyway. Once a loop of that kind is running on a live network, neither escape is available. What is left is to watch the KPIs and stop, which is detection and not prevention, and the attribution is as weak here as in the CCO row. It stays in the table because a declared weak guardrail beats an undeclared one, not because it resolves the class.

A stop condition worth the name has three parts, and this is how it worked on the platform I operated. First, the KPIs and their degradation thresholds are agreed before the loop is allowed to act, never chosen after the fact. Second, there are two speeds: a severe degradation triggers an emergency rollback without waiting for the evaluation window to close, while a mild or intermittent one waits for the full window, whose length depended on the application. Third, because a mild degradation can be noise, the decision at the end of the window rests on a significance test, a t-test in the implementation I knew, and not on the raw delta. The change is rolled back when the degradation survives that test and can be tied to it.

## What a precedence arbiter does

The C-SON platform I worked with from 2014 to 2024, on Samsung, Nokia and Ericsson networks and in part on Huawei and Airspan, did not leave this to chance. It had a module called the arbiter, which decided which application had precedence over the others on a given cell.

This is how it behaved in practice:

- **Precedence was configuration, not code.** It was not hardcoded. An everyday operator could not change it, but someone with administration rights could. By default, the order was the same in every market.
- **The losing change was dropped, not queued.** If an application proposed a change on a cell where a higher-precedence application had an open action, the proposal was discarded for that cycle. It only came back if the application proposed it again in a later cycle and the blocking condition was gone.
- **The lock lasted as long as the action was open.** There was no extra cool-down, not even after a revert; on that last point see the recommendation further down. Once the feedback period ended and the action was either reverted or committed, the cell was released automatically for other applications.
- **Every action ended in one of two states: reverted or committed.** If the KPIs the application was watching degraded during the feedback period, the change was reverted; otherwise it was committed. There was no single threshold or duration: the feedback period depended on the application, from less than a day to 24 or 48 hours, or as long as a week.
- **Rejections were visible.** There were events you could query that said, in effect: this change should be made here, but it cannot, because there is an open action from the application with precedence.
- **The order never had to change.** In my experience it was well thought out from the start. It could have been changed; it was not necessary.

## How that maps to the standard

When I read the 3GPP text now, the arbiter is recognizable in it.

| What the arbiter did | What 3GPP describes |
|---|---|
| One module decided precedence | A SON coordination function that can be a separate entity acting as a central control point (TS 28.628, 4.7.4.1) |
| Applications did not act on a cell freely | A SON function requests permission before changing parameters, and the coordination function may confirm, suspend or reject the request (TS 28.628, 4.7.4.2) |
| The losing change was dropped | In the standard's examples the lower-priority action is suspended, and once the higher-priority one finishes the coordination function decides whether to resume or reject it (TS 28.628, Annex B.1 and B.2) |
| Precedence set by an administrator | Capability to configure the priority of SON functions in case of conflicts (TS 28.627, REQ-SON_COORD-FUN-5, a "should") |
| Cell locked while an action was open | Impact time, and blocking other functions from changing a parameter for a period (TS 28.628, 4.7.4.2) |
| Queryable events explaining a rejection | Informing which functions modified parameters, and informing when a conflict could not be resolved (TS 28.627, REQ-SON_COORD-FUN-2 and FUN-6, both "shall") |
| Each action evaluated, then reverted or committed | Not covered in the prevention clause I read |

Two rows deserve a comment. The arbiter dropped the losing change, where the standard's examples suspend it and decide later. Dropping is simpler and avoids applying a change computed for conditions that no longer exist; the cost is that a valid change waits until the application proposes it again.

The last row is the most interesting one. The standard describes how to stop two functions from colliding. It does not describe, in that clause, what to do after a change has been applied and turns out to be wrong. The platform did. In my view that evaluation step is what makes automation trustworthy: a loop that cannot undo itself needs a human watching it.

## What an arbiter solves, and what it does not

A precedence arbiter works on requests. It sees that two applications want the same cell, or the same parameter, and lets one go first. That is exactly the direct conflict, and it is why I do not have war stories about MRO and MLB fighting for days: on that platform they were not allowed to.

It does not see the other two classes by itself.

- **Indirect conflicts** need knowledge of which parameters are related. An arbiter that locks by cell covers part of this; one that locks only by parameter does not. The one I used normally excluded the whole cell from other applications while an action was open, and the whole zone when the application's influence reached beyond the cell. It could allow a change to a different parameter on the same cell, but only when the arbiter judged that the two parameters did not affect each other.
- **Implicit conflicts** cannot be arbitrated in advance, because nothing collides at request time. They only show up as a KPI moving the wrong way. What catches them is the evaluation step, run with the discipline set out above: thresholds agreed in advance, a window, and a significance test before anything is undone.

So the two mechanisms are not alternatives. Precedence prevents the conflicts you can predict. Evaluation with revert catches the ones you cannot.

Revert is not a simple write-back, and the two questions it raises are worth stating. Does the action still own the parameter it is about to restore, and is the stored value still valid against the cell as it stands now? Ownership here is meant in the register sense: one writer, one write path and one change window per [parameter class](/insights/parameter-ownership-automated-ran/).

On the platform I operated the first question was answered by the lock rather than by a check. An action stayed open for the whole evaluation window, and the lock held for all of it. The scope of that lock was not always a single cell. For a tilt change the platform worked out which cells were involved, the near neighbours and also the more distant ones that mattered because of the traffic exchanged between them, and locked the zone. Other applications acted on a single relation and locked accordingly. The scope followed the application and the influence, not the geometry.

What a lock cannot cover is anything outside the platform's view: a manual change by an engineer, a parameter touched elsewhere that affects the same area, or a second automation running in parallel, such as a vendor D-SON resident in the node alongside the C-SON. When one of those lands inside the window, attribution is lost and no measurement will recover it. The platform rolled back anyway, on the reasoning that you cannot leave a live network degraded while you work out whose change caused it.

That leaves a gap the platform did not fill, and on this last point I am recommending rather than reporting. When an action closes in a revert, the loop that proposed it should not act on the same cell or zone again straight away. Other loops can: the pause belongs to the one whose change went wrong, not to the cell. How long is not a constant and I would not write it as one, because it follows the nature of the loop. A capacity or coverage loop can sit out a day, two days, a week, long enough for fresh KPI data to accumulate and for conditions to have moved on. A load balancing loop decides on a handful of KPIs close to real time, and the same rule would paralyse it; there what should trigger the pause is a run of consecutive bad outcomes rather than a single one, and the pause itself is shorter. When the outcome is positive there is no pause at all, and the next cycle may act within the hour. So the sequence I would design for is not measure, revert, retry. It is lock, measure, revert, pause the loop that lost for a period set per loop, and only then reconsider.

This is also where rApps and xApps inherit the problem rather than solve it. Moving the logic into an SMO does not remove the need for precedence, locks, visibility and revert. It moves the place where they must be designed. Which of those a programme can actually enforce depends on where it sits between scripted changes and [governed closed loops](/insights/net-automation-maturity/).

## The closed-loop guardrail checklist

Before a loop is allowed to act on a live network, it should be possible to answer these in writing. They are guardrails, not autonomy levels; [where the human sits](/insights/human-in-the-loop-autonomy-levels/) is a separate decision that these answers inform.

**Scope**
1. Which parameters can this loop change, and on which cells?
2. What are the limits for each parameter, and who approved them?
3. Which other loops can touch the same parameters, or parameters related to them?

**Precedence**
4. When two loops want the same cell, which one goes first?
5. Who is allowed to change that order, and is the change recorded?
6. What happens to the request that loses: dropped, delayed or retried?

**Locks**
7. How long is a cell or parameter protected after a change, and what releases it?
8. Is the lock per cell, per parameter or per group of related parameters?

**Evaluation**
9. Which KPIs decide whether a change stays?
10. How long is the observation window?
11. What triggers an automatic revert, and to which state?
12. Before a revert, is it checked that the stored value is still valid against the cell's current configuration?
13. After a revert, how long before the same loop may act on that cell or zone again?

**Visibility**
14. Can an engineer see every change, which loop made it and why?
15. Can an engineer see every change that was blocked, and what blocked it?
16. Who is notified when a conflict cannot be resolved automatically?

Items 4, 5 and 16 have a direct counterpart in 3GPP requirements. Items 9 to 13 do not appear in the clauses I reviewed; I include them because, in practice, they are what kept the loop safe, and item 13 because I think it should.

## What is standard and what is practice

To keep this page honest about its sources:

- **Requirement in 3GPP ("shall"):** reporting which SON functions are active and which modified parameters; notifying when a conflict could not be resolved; SON coordination allowing prevention and resolution of conflicts.
- **Recommendation in 3GPP ("should"):** configuring the priority of SON functions; reporting how long parameters should stay unchanged.
- **Described as a solution in 3GPP:** permission request before a change; confirm, suspend or reject; temporary blocking of a parameter.
- **Practice, from my own experience:** locking the whole cell by default, with parameter-level exceptions only when the arbiter judged the parameters independent; extending the lock to the whole zone when the application's influence reached beyond the cell, with the scope derived from the traffic exchanged between cells rather than from adjacency alone; dropping the losing request instead of queuing it; feedback periods that vary by application; an emergency rollback when the degradation was severe, without waiting for the window to close; a significance test, a t-test in the implementation I knew, rather than the raw delta, when the degradation was mild or intermittent; releasing the lock when the action closes; ending every action in revert or commit; queryable rejection events.
- **My own recommendation, not observed practice:** pausing the loop whose action was reverted before it may act on the same cell or zone again, with the duration set per loop, and with a run of consecutive bad outcomes rather than a single one as the trigger for loops that decide close to real time.

One more observation. The 5G SON specification, TS 28.313, lists the functions it covers (RACH optimization, MRO, ANR management, PCI configuration, load balancing, conditional handover and DAPS handover management, and centralized Capacity and Coverage Optimization) and states, in clause 4.1.1, that "the SON algorithm is not standardized by 3GPP". It has no clause dedicated to coordination: in the whole specification the word appears once, in a sentence noting that the management system and the network functions work together in a coordinated manner to build up a SON algorithm. Nothing says which function yields when two of them reach for the same parameter.

## References

- 3GPP TS 28.627, "Self-Organizing Networks (SON) Policy Network Resource Model (NRM) Integration Reference Point (IRP); Requirements", clauses 4.3, 5.1.7 and 6.1.7. Verified in V19.0.0 (ETSI TS 128 627 V19.0.0, 2025-10), the version in force; clause numbering and the REQ-SON_COORD requirements cited above are unchanged.
- 3GPP TS 28.628, "Self-Organizing Networks (SON) Policy NRM IRP; Information Service (IS)", clauses 4.7.3.1 to 4.7.3.4, 4.7.4 and Annex B. Verified in V19.0.0 (ETSI TS 128 628 V19.0.0, 2025-10), the version in force; the structure and wording of clause 4.7 and Annex B are unchanged since V11.3.0 (2013-09).
- 3GPP TS 28.313, "Self-Organizing Networks (SON) for 5G networks", clause 4.1.1. Verified in V19.2.0 (ETSI TS 128 313 V19.2.0, 2026-01), the version in force.
- O-RAN Alliance, WG3, "Near-RT RIC Architecture", O-RAN.WG3.TS.RICARCH-R004-v07.00. Read in the ETSI publicly available specification of the same document, ETSI TS 104 301 V7.0.0 (2026-10).
- O-RAN Alliance, WG3, "O-RAN Conflict Mitigation", Technical Report O-RAN.WG3.TR.ConMit-R004-v01.00 (October 2024); scope: E2-related conflict mitigation between xApps in the Near-RT RIC.
- C. Adamczyk and A. Kliks, "Conflict Mitigation Framework and Conflict Detection in O-RAN Near-RT RIC", IEEE Communications Magazine, 2023.

Designing a closed loop or an rApp and want a second opinion on its guardrails before it touches a live network? [Let's talk](/#contact).
