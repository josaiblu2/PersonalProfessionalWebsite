---
title: "AI Agents in the RAN: What Changes When the Decision Maker Can Reason"
pubDate: 2026-12-14
description: "Compare rule-based SON, trained models and reasoning AI agents in the RAN across eight governance dimensions, and see what changes before granting write access."
coverImage: "./ai-agents-ran-reasoning-decision.jpg"
imageAlt: "Cinematic deep blue and teal render of three abstract decision structures side by side, a rigid lattice, a flowing layered field and an open branching form, labeled reasoning"
linkedinUrl: "https://lnkd.in/p/ex3-nikX"
---

The term AI agent is being applied to several quite different things in the RAN, and the differences matter more than the label. A traffic prediction model is not an agent. A recommendation engine that produces a ranked list for an engineer to approve is not an agent either. What makes something an agent is that it receives an objective rather than an instruction, decides for itself which steps to take, and composes an action that was not specified in advance.

That capability is real and it is useful. It also breaks a quiet assumption that every automation governance framework in the RAN has relied on until now: that the set of things an automated function can do is known before it runs.

## Three kinds of decision maker

Most networks will operate all three of these at once for years. They are not successive generations where the newest replaces the rest; they have different properties and different governance needs.

| Dimension | Rule-based SON function | Trained model | Reasoning agent |
|---|---|---|---|
| What it receives | A condition and a threshold | A feature vector | An objective and access to state |
| Action space | Finite and enumerated at design time | Finite, a prediction mapped to a fixed action | Composed at runtime, not enumerable |
| How it is validated | Walk the rule set, test each branch | Hold-out data, accuracy against a labelled set | Bound the outcome, since the path cannot be pre-tested |
| Reproducibility | Same input gives same output | Same input gives same output per model version | Same input may give a different path |
| Explanation | The rule is the explanation | Feature attribution, approximate | Fluent natural language, and unverified |
| Typical failure | Correct behaviour in a situation nobody anticipated | Confident output on data unlike its training set | A sound-looking chain of steps built on a wrong premise |
| What governs it | Thresholds and the parameter bounds in its logic | Retraining policy, drift monitoring, confidence gating | The harness around it: scope, write path, freeze, rollback |
| What a version change alters | The rule, visibly | The decision surface, invisibly | The reasoning style, unpredictably |

The row worth sitting with is reproducibility. A RAN organisation diagnoses by reproduction: the same conditions should produce the same behaviour, and when they do not, something changed. An agent that can take a different path through the same situation weakens that method. It does not make diagnosis impossible, but it shifts the evidence from the decision to the record of the decision, which has to be captured at the time because it cannot be regenerated afterwards.

## Explanation is a capability, not a proof

The most seductive property of a reasoning agent is that it answers the question that trained models never could: why. The explanation is fluent, structured and usually relevant, which is exactly what makes it risky. A well-constructed rationale persuades the reader regardless of whether the causal model behind it was correct.

The practical discipline is to treat the explanation as documentation and the KPI as evidence. The explanation tells you what to inspect and makes a post-incident review tractable. It never substitutes for observing the measured effect of the action over a verification window sized for the metric in question. Where the two disagree, the measurement wins, and the explanation becomes a lead rather than a conclusion.

## Guardrails move outside the function

With a rule-based function, the limits are part of the logic: a maximum step, a minimum interval, a list of allowed objects. The function cannot exceed them because the bound and the behaviour are the same piece of code. That coupling is what makes the earlier rungs of automation feel safe, and it is the first thing to go as a network moves from scripts to governed loops, the progression traced in [Closed-Loop Automation in the RAN: From Scripts to Governed Loops](/insights/net-automation-maturity/).

An agent inverts that. The bound cannot live inside a decision process that composes itself, so it has to live in the environment the agent acts through:

- **A declared write path.** The agent reaches the network through one provisioning interface, not through whatever route it finds. If it can write by more than one path, the governance applies to none of them.
- **A scope ceiling per run.** How many cells one execution may touch, enforced by the harness rather than requested in the objective.
- **Bounded parameters.** The agent proposes within a range it cannot widen, which is the same discipline [Parameter Ownership in an Automated RAN: Who Is Allowed to Write What](/insights/parameter-ownership-automated-ran/) applies to every other writer.
- **A freeze that interrupts a sequence.** Stopping a rule-based function between executions is enough. An agent acts in multi-step sequences, so the stop has to take effect mid-sequence and leave the network in a defined state.
- **A record written at decision time.** Objective, observed state, chosen action, stated reasoning, timestamp. Not reconstructable later.

## Where this leaves the engineer

The question of whether to let a machine decide is not new, and the useful framing has not changed much: it depends on reversibility, blast radius and how fast a wrong decision becomes visible. That framing is developed in [When Should AI Make The Decision?](/insights/when-ai-should-make-decision/), and the eight checks a loop should pass before touching the live network are in [Closed-Loop Readiness Scorecard: 8 Checks Before a Loop Touches the Live Network](/insights/closed-loop-readiness-scorecard/).

What an agent changes is not the criteria. It changes which of them you can satisfy by inspecting the function and which you can only satisfy by constraining its environment. The engineering work moves from writing the decision to designing the space in which a decision is allowed to happen, and that is a design skill the RAN community already has, under a different name: it is what a change window, a maintenance boundary and a rollback plan have always been.

Evaluating agent-based automation for a live RAN? [Let's talk](/#contact).
