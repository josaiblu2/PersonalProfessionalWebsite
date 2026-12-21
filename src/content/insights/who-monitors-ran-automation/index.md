---
title: "The Loop Nobody Monitors: Who Watches the Automation in the RAN?"
pubDate: 2026-12-14
description: "Monitor RAN automation itself with eight meta-KPIs that measure the loops rather than the cells, what each one reveals and the symptom when it degrades."
coverImage: "./who-monitors-ran-automation.jpg"
imageAlt: "Cinematic deep blue and teal render of a dark control room wall of glowing panels all facing one unlit panel turned away from the viewer, labeled unwatched"
linkedinUrl: "https://lnkd.in/p/eiBkEevG"
---

A mature operator monitors the network continuously. There are thresholds, alarms, war rooms and people on shift. What almost no operator monitors with the same discipline is the automation layer that now writes to that network every hour.

The instrumentation that does exist tends to sit at two extremes. At the bottom there is platform health: is the cSON up, did the rApp container restart, is the O1 connection alive. At the top there are the network KPIs the loops are supposed to improve. Between those two layers there is a gap, and the behaviour of the loops themselves lives in it.

## Why network KPIs do not cover this

The gap is not an oversight, it follows from what each measurement can see.

A network KPI is an aggregate outcome. It tells you the state of the cell, not who produced it, and it averages away the activity underneath. Two loops can push the same parameter in opposite directions every few days and leave an accessibility figure that looks perfectly stable, because the oscillation cancels itself in the mean while consuming write operations, provisioning capacity and operational trust.

Platform health, at the other end, confirms that the software is running. A loop with a broken input feed is running. A loop whose policy was changed by mistake to a threshold it will never cross is running. Neither of them raises an alarm, because nothing failed in the sense the platform understands.

What is missing is a third class of measurement whose subject is the loop. That absence is also what separates a network that runs automation from one that governs it, the last step of the progression from scripts to governed loops set out in [Closed-Loop Automation in the RAN: From Scripts to Governed Loops](/insights/net-automation-maturity/).

## Eight meta-KPIs for the automation layer

These measure the automation rather than the cells. The target values below are deliberately not given as universal numbers, because they depend on the loop's cadence and purpose; the right move is to baseline each one for thirty days and then alarm on deviation from that baseline.

| # | Meta-KPI | What it measures | What a degradation usually means |
|---|---|---|---|
| 1 | Action rate per loop | Changes written per day | A jump means a new trigger condition or a drifting network; a collapse means a broken input |
| 2 | Reversal rate | Share of changes undone within a few days, by any writer | The loop is not converging, or two loops are contending over the same objects |
| 3 | Net displacement per cell | Sum of absolute steps compared with the net change over a month | A high ratio is oscillation: much movement, little progress |
| 4 | Verification verdict mix | Share of runs judged improved, neutral, degraded or inconclusive | A dominance of inconclusive means the loop acts inside the noise of its own metric |
| 5 | Guardrail hit rate | How often a proposed action is clipped by its bounds | Either the bounds are too tight for current conditions, or the loop is repeatedly trying something it should not |
| 6 | Liveness | Days since the loop last acted | Prolonged silence is a dead feed far more often than a quiet network |
| 7 | Time to freeze | Elapsed time from the decision to stop a loop to the loop actually stopping | The operational limit of your control during an incident |
| 8 | Unattributed change share | Percentage of CM writes that cannot be matched to a listed writer | The decay rate of your automation inventory |

Three of these deserve a note.

**Net displacement** is the cheapest oscillation detector available and almost nobody computes it. Take a parameter on a cell, add the absolute value of every step applied over a month, and divide by the absolute net change across the same period. A loop that moved an offset by 12 dB in total to end 1 dB away from where it started has a ratio of twelve, and that ratio is visible long before any network KPI reacts.

**Verification verdict mix** requires that loops publish their own evaluation, which is the discipline described in [Closed-Loop Verification Window: How Long to Wait Before Trusting a KPI](/insights/closed-loop-verification-window/). Once they do, the aggregate verdict distribution becomes the single most honest statement about whether an automation program is producing value.

**Unattributed change share** is the one that keeps the rest trustworthy. It measures how much of the configuration activity falls outside the catalogue, and it is the maintenance metric for [The Automation Inventory: You Cannot Govern Loops You Have Not Listed](/insights/automation-inventory-ran-governance/). An inventory built once and never remeasured is accurate for about a quarter.

## Who should own this

The ownership question is harder than the measurement question, because the automation layer sits across the usual boundaries. The pattern that tends to work places the dashboard with the team that operates the SMO and gives the NOC the authority to act on it, under three conditions.

The automation layer gets a shift view of its own, not a tab inside the network dashboard that is opened during post-incident reviews. The thresholds are set per loop against its own baseline rather than as global values. And at least one of these metrics carries an operational consequence: a loop that exceeds its reversal-rate threshold for a defined period is suspended pending review, automatically, without requiring a committee to convene.

That last condition is what separates monitoring from reporting. Without a consequence attached, meta-KPIs become a quarterly slide. The broader argument for why closed-loop automation needs this kind of supervisory structure rather than more autonomy is developed in [SON Is Not Dead: Why Closed Loop Needs SMO Guardrails](/insights/son-is-not-dead/).

An automation program reaches maturity at an unglamorous moment: when somebody is paged because a loop is behaving strangely, rather than because the network already degraded.

Instrumenting the automation layer in a multivendor RAN? [Let's talk](/#contact).
