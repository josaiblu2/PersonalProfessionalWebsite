---
title: "Ten RAN Automation Questions to Take Into 2027"
pubDate: 2026-12-28
description: "Plan RAN automation for 2027 with ten questions, the evidence that closes each one, the role that owns the answer and the quarter it should be settled in."
coverImage: "./ran-automation-questions-2027.jpg"
imageAlt: "Rooftop sector antennas above a city at dawn with a geometric layer of ten nodes overhead and one node lit, RAN automation planning cover"
linkedinUrl: "https://lnkd.in/p/esFzci8k"
---

Automation plans for a new year are usually written as capabilities. More loops in production, more of the network covered, a higher autonomy level by the fourth quarter. Those are outcomes, and outcomes are the easy part of a plan to write. What determines whether any of them happens is a shorter list of questions that have a named owner and a date, and most programmes carry those questions unanswered from one year into the next.

This piece is the planning counterpart to two others. The [closed-loop maturity and governance map](/insights/net-automation-maturity/) routes you to the argument behind each question, and the [readiness scorecard](/insights/closed-loop-readiness-scorecard/) grades one loop before a production window. What follows is neither of those. It is the agenda you would hand to a programme lead in January, where the unit of work is a decision rather than a deployment.

## What a January roadmap usually leaves out

A roadmap slide commits to a destination and stays silent on three things that decide the route.

The first is attribution. A programme cannot scale what it cannot enumerate, and the number of writers in a live RAN is almost always larger than the number of platforms anybody remembers buying.

The second is ownership of the answer. Questions without a role attached get discussed in every quarterly review and settled in none of them, because discussing them costs nothing and deciding them costs somebody authority they would rather keep.

The third is a deadline that precedes the dependent work. An autonomy target for the fourth quarter depends on precedence rules agreed in the first, and that ordering rarely appears anywhere in writing.

## How to use the table

Each row is a question, the evidence that actually closes it, the role best placed to own the answer, and when it needs to be settled for the rest of the year to hold. The evidence column is the important one. A question is closed when someone can show an artefact, not when the team agrees it is probably fine. The roles are written generically, since titles differ across operators; map them to whoever holds that authority where you work.

A realistic target is the first four rows closed in the first quarter. The rest depend on them.

## The 2027 planning table

| Question | Evidence that closes it | Who owns the answer | Decide by |
|---|---|---|---|
| How many functions can write to the live network, and who maintains that list? | An inventory file with a named maintainer and a last-reviewed date. | RAN automation lead | Q1 |
| Which parameters have more than one possible writer? | A parameter-to-writer matrix built from the inventory, with collisions marked. | Configuration management owner | Q1 |
| Can the on-call engineer freeze any loop alone, without a vendor ticket? | A freeze procedure tested once per loop, with the elapsed time recorded. | Operations lead | Q1 |
| What is the widest set of cells a single run may touch? | A documented per-loop limit, enforced in the loop scope rather than in a convention. | RAN automation lead | Q1 |
| Which loops have never had a rollback executed outside a lab? | A dated rollback drill record per loop, with the real duration. | Operations lead | Q2 |
| Who reviews a loop's thresholds after it reaches production, and how often? | A recurring review in a calendar, with a named reviewer and an agenda. | Governance or architecture owner | Q2 |
| What is monitored about the loops themselves, rather than about the network? | A dashboard that shows last run, action count and failure rate per loop. | Operations lead | Q2 |
| How long does it take to answer why a given cell was changed on a given night? | One reconstruction done end to end and timed, not estimated. | Configuration management owner | Q2 |
| What autonomy level is the target, for which specific use cases? | A short list naming use cases, not domains, with the level each should reach. | Programme sponsor | Q2 |
| If an AI agent is proposed, what must it satisfy before write access? | An entry condition written before the first vendor meeting, reusing the existing checks. | Governance or architecture owner | Q3 |

## The two rows that unblock the others

Attribution and freeze capability carry the rest. Without an inventory, every other question is answered for the loops somebody happened to remember, which is the subset least likely to cause trouble. Without a tested freeze, every risk conversation ends in a decision to deploy more slowly, because slowing down is the only control available.

Both are also unusually cheap. The inventory comes out of configuration change records, and the freeze procedure is a drill, not a project. Neither requires budget approval, which is why they are good candidates for a quiet period when the change windows are closed anyway. The [automation inventory](/insights/automation-inventory-ran-governance/) piece covers the fields that make an inventory entry useful, and the [parameter ownership](/insights/parameter-ownership-automated-ran/) piece covers how to turn the collision matrix into rules somebody can enforce.

## One way to start in January

Take the planning table into the first review of the year and ask only for names and dates, not for solutions. The conversation is short, and the rows that nobody wants to own tell you more about where the programme will stall than any maturity assessment will.

If you are shaping a RAN automation plan for 2027 and want a second opinion on the sequence, [let us talk](/#contact).
