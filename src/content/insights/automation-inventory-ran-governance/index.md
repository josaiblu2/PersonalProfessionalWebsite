---
title: "The Automation Inventory: You Cannot Govern Loops You Have Not Listed"
pubDate: 2026-12-07
description: "Build an automation inventory for the RAN with the twelve fields every loop entry needs and the six places unlisted loops hide in a live network."
coverImage: "./automation-inventory-ran-governance.jpg"
imageAlt: "Cinematic deep blue and teal render of a dark grid of identical network nodes where a few scattered nodes glow brightly and the rest stay unlit, labeled unlisted"
linkedinUrl: "https://lnkd.in/p/eaiwpRD6"
---

Every governance conversation about RAN automation starts one step too late. Teams discuss precedence, guardrails, rollback and approval gates, all of which are useful, and all of which assume a list of loops that in most networks does not exist in a usable form.

The list that does exist is usually the procurement list: the platforms that were bought, integrated and named in a project plan. That list is accurate and incomplete. It covers the functions somebody decided to deploy. It misses the ones that accumulated.

## What an inventory has to contain

A loop entry with only a name is a label, not a governance artifact. The entry becomes useful when it answers the questions a governance decision actually needs. These are the twelve fields worth standardising.

| # | Field | What it answers | Example value |
|---|---|---|---|
| 1 | Loop ID | How this loop is referenced everywhere else | LP-014 |
| 2 | Name and purpose | What outcome it exists to produce | Mobility robustness tuning |
| 3 | Accountable team | Who answers for its behaviour | RF optimization |
| 4 | Writer entity | Which system performs the write | cSON platform |
| 5 | Parameter classes written | What it can change | CIO, hysteresis, TTT |
| 6 | Write path | Which interface the change travels through | SMO O1 / CM provisioning |
| 7 | Trigger | Schedule, KPI threshold, or event | Schedule |
| 8 | Cadence | How often it may act | Every 6 hours |
| 9 | Verification window | How long before the result is judged | 4 hours |
| 10 | Scope per run | How many cells one execution may touch | 50 cells, one cluster |
| 11 | Guardrails | The bounds it may not cross | Max 2 dB step, 3 changes per cell per day |
| 12 | Freeze and rollback control | How it is stopped and reversed, and by whom | NOC freeze flag, automatic revert at 24 h |

Fields 8 and 9 are the ones most often missing, and they are the pair that makes the inventory analytically useful rather than merely descriptive. Once every loop declares its cadence and its verification window, you can calculate which loops share a cell at the same time instead of discovering it during an incident. Field 10 is what bounds the damage of a wrong decision, and field 12 is what determines whether a bad night lasts an hour or a weekend.

Two fields deliberately absent: approval status and performance. An inventory records what exists. Whether a loop should keep its write access is a separate judgement, and the criteria for it are in [Closed-Loop Readiness Scorecard: 8 Checks Before a Loop Touches the Live Network](/insights/closed-loop-readiness-scorecard/). Keep the two artifacts separate or the inventory turns into a review document that nobody updates.

The inventory is what makes every later governance decision possible, which is why it belongs before the move to [policy-driven and closed-loop operation](/insights/net-automation-maturity/), not after it.

## Where the unlisted loops hide

Discovery by interview produces the loops people remember. These six categories are where the rest tend to sit, and they are worth checking explicitly.

- **Vendor features enabled by default.** D-SON functions that came switched on at integration, with their original parameters, reviewed once at acceptance and never since.
- **Provisioning templates.** A cell creation template is an automation: it writes a full parameter set on every new cell, and whoever last edited it changed the network's behaviour for every site built afterwards.
- **Desired-state enforcement.** Audit and compliance tools that do not just report a deviation but correct it. A tool that reapplies a value nightly is a closed loop whether or not anyone calls it one.
- **Orphaned scripts.** Scheduled jobs on jump servers and management hosts, often written for a specific campaign, still running after the campaign and after the author.
- **Loops inside other loops.** An rApp that calls a vendor function rather than writing directly. The write appears under the vendor's identity, so the rApp is invisible in the change log.
- **The manual path that behaves like a loop.** A recurring correction that an engineer applies every week by hand. It has a cadence, a trigger and a scope, so it belongs in the inventory even though no software runs it.

The reliable discovery method is evidence rather than testimony. Take a month of CM change records for a representative cluster, group the writes by source, and account for every group. Each one that cannot be matched to a known function is either an undocumented loop or an undocumented person, and both need an entry.

## Why this sits before everything else

The downstream artifacts of automation governance all depend on this list being complete. Precedence rules cannot arbitrate between a known loop and one that is not declared. A freeze during an incident only stops the loops someone knows how to stop. Multivendor governance assumes a common view of what is active, which is precisely what [SON Is Not Dead: Why Closed Loop Needs SMO Guardrails](/insights/son-is-not-dead/) describes as the condition for safe closed-loop operation, and the architectural placement of each function is covered in [De SON a rApps: dónde vive hoy cada función de automatización RAN](/insights/de-son-a-rapps-mapeo-funciones/).

There is also a practical reason that has nothing to do with architecture. An inventory with these twelve fields is the artifact an operator can hand to a new engineer, an auditor or a vendor and have them understand the network's automated behaviour in an afternoon. Very few organisations have that document, and the ones that build it usually find the first three or four surprises in the first week of looking.

Once the loops are listed, the next question the inventory raises is which of them collide. [The SON-to-rApp Conflict Matrix](/insights/ran-automation-conflict-matrix/) maps the known collisions to their names in 3GPP and O-RAN, with the minimum guardrail for each and a checklist to run before a loop acts.

Building or auditing an automation inventory for a multivendor RAN? [Let's talk](/#contact).
