---
title: "Blast Radius in RAN Automation: How Many Cells Can One Decision Touch?"
pubDate: 2026-11-30
description: "Set a blast radius budget for RAN automation: the reach rule per change type and a worked calculation of how many cells one closed loop run may touch."
coverImage: "./blast-radius-ran-automation.jpg"
imageAlt: "Aerial night view of a hexagonal cell grid with one cell lit bright teal and concentric dimmer rings spreading to the surrounding tiers, bounded by a glowing containment ring, illustrating blast radius in RAN automation"
linkedinUrl: "https://lnkd.in/p/e2PYmgVg"
---

Every automation programme eventually agrees on a number. The loop may touch fifty cells per run, or one cluster, or one market. The number itself is rarely wrong. What is missing is the calculation that produced it, and without that calculation there is no way to say whether the number should move when anything else about the loop changes.

This is check 4 of the [Closed-Loop Readiness Scorecard](/insights/closed-loop-readiness-scorecard/), and it is the check that most often hides behind a value copied from a vendor default.

## Cells written are not cells affected

The first error is counting the wrong set. A loop knows how many objects it wrote, so that is the figure it reports. The network responds with a different set: the cells whose KPIs move because of that write.

The gap between the two is a property of the change type, not of the loop:

| Change type | Cells written | What actually moves | Reach rule |
|---|---|---|---|
| Handover offset, cell individual offset | One adjacency | Both cells of the pair, plus the alternative targets that gain or lose the traffic | The adjacency, never the cell |
| Load balancing thresholds | One cell | The co-sited layers and the neighbours absorbing the displaced traffic | The layer group at that site |
| Tilt, power, beam shaping | One cell | The first tier of neighbours, through overlap and interference | One tier out |
| Energy saving, cell sleep | One cell | Every cell expected to carry coverage while it sleeps | The coverage providing set |
| Neighbour list or blacklist edits | One cell | The mobility paths that route through that cell | The adjacency graph around it |
| PCI reassignment | One cell | Neighbours and the neighbours of those neighbours | Two tiers out |

PCI deserves the explicit note, because it is the case where intuition is furthest from the truth. A PCI assignment is confusion free only when no cell in the network has two or more neighbours carrying the same PCI, so the correctness of a PCI value depends on lists kept by cells that are two hops away from the one being changed. There are 1008 PCIs in NR, which guarantees reuse, and automatic neighbour management keeps editing the relations those checks depend on. The full set of rules behind that is in [5G PCI Is Not Just a Number](/insights/5g-pci-planning/).

The practical rule: **blast radius is the written set multiplied by a reach factor that belongs to the change type.** A function that writes several change types needs a cap per type, not one global number.

## The budget: cell hours at risk

Once reach is explicit, the cap stops being a preference and becomes arithmetic. Risk per run, measured in cell hours of degraded service, is:

```
risk = decisions x P(harm) x reach x exposure
```

Where `exposure` is the full interval a harmful decision stays live, which is dominated by detection rather than by the revert, as broken down in [what a rollback actually costs](/insights/rollback-cost-ran-automation/).

Take a loop writing tilt changes, with a reach factor of 4, a historical failure rate of one decision in twenty, and an exposure of three hours:

| Decisions per run | Harmful decisions | Cells affected | Cell hours at risk |
|---|---|---|---|
| 10 | 0.5 | 2 | 6 |
| 50 | 2.5 | 10 | 30 |
| 200 | 10 | 40 | 120 |

Now invert it. If operations accepts a budget of 10 cell hours of degradation per run, the cap is:

```
decisions = budget / ( P(harm) x reach x exposure )
decisions = 10 / ( 0.05 x 4 x 3 )
decisions = 16 cells per run
```

Sixteen, not fifty. And because the cap is the output of a product, every term is a lever. Halving exposure by finding a cheaper detection signal doubles the allowed cells. Cutting the failure rate in half does the same. Picking a change type with a reach of one instead of four quadruples it. That is a far more useful conversation than arguing about the round number itself.

Two cautions on the inputs. The failure rate has to come from the loop's own recommendation stage, not from a vendor claim, which is one more reason that stage exists. And the budget belongs to operations, because they are the ones who answer for the degradation, so it is a number to negotiate once and revisit quarterly.

## Dispersed or contiguous

A cap says how many. It does not say which, and the two obvious choices test different failure modes.

**Dispersed cells**, spread across sites and regions, keep the damage uncorrelated. No single area degrades visibly, support does not see a pattern, and per cell mistakes surface cleanly. This is the right shape for a first run.

**A contiguous cluster** is the only configuration in which neighbour interaction becomes visible. Changing fifty scattered cells tells you nothing about what happens when fifty adjacent cells all shift their tilt in the same direction, because in the dispersed run every neighbour of every changed cell stayed fixed.

Most programmes do the first run and skip the second, then scale. The pilot report is clean because the pilot was built to be clean, and the interaction effects appear for the first time at regional scale, where the blast radius is no longer bounded by anything.

A staged ladder costs one extra cycle and removes that surprise: dispersed canary, then a contiguous cluster at the same cap, then widening the cap while the reach factor and the failure rate are re-measured at each step.

## Where the cap has to live

A cap enforced inside a function protects nothing, because the function only knows its own writes. Two loops, each respecting a limit of sixteen cells, can act on overlapping sets within the same verification window and produce a combined radius neither of them can see.

Four properties make the limit real:

1. The counter increments on **attempted** writes, so rejected and failed changes still consume budget.
2. The cap is enforced above the functions, where every loop's intended write passes through.
3. A per cell cooldown prevents the same cell from being inside the radius of several consecutive runs.
4. Concurrency is capped as well as volume, because a run of sixteen cells executed at once is not the same risk as sixteen spread across a day.

The question in the title has a short answer: as many cells as the budget divided by reach, failure rate and exposure allows, and not one more because fifty looked reasonable.

Blast radius is one of four demands a loop has to answer before it earns write access. The other three, and where this one sits on the way from scripts to governed loops, are in [Closed-Loop Automation in the RAN](/insights/net-automation-maturity/).

If you are setting blast radius limits for a live automation programme and want a second opinion on the inputs, [let's talk](/#contact).
