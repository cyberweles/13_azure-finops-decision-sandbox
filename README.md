# Project #13 — FinOps as Decision-Making & Governance

Modern engineering teams increasingly depend on cloud environments to experiment, prototype, and deliver software. Yet the majority of small teams and SMEs lack a coherent way to decide how their sandbox/platform should operate from a cost, governance, and velocity perspective.

The result is predictable:
- environments are created quickly but lack structure
- costs emerge without ownership or accountability
- governance arrives late and disruptively instead of early and lightweight
- discounts are discussed before decisions and constraints are understood
- tooling decisions are framed as “cheap vs expensive” instead of “risk vs velocity vs maintainability”
- engineering teams push for autonomy; management pushes for predictability; finance pushes for guardrails — and nobody gets what they want

This project explores a different approach:  
**FinOps as decision-making and governance rather than FinOps as discounts.**

It models how different sandbox/platform choices for a small team create different cost signals, governance boundaries, failure modes, and operating behaviors — even when the monthly bill is relatively small.

---

## Business Problem

Small teams rarely spend enough to justify classical FinOps optimization playbooks (RI/SP/EA negotiations).  
The true challenge is upstream:

1. architecture choices (IaaS / PaaS / SaaS trade-offs)
2. governance boundaries (Platform vs Engineering vs Finance)
3. lifecycle and waste patterns (creation → idle → cleanup)
4. accountability and transparency (who pays for what and why)
5. velocity vs risk (experimentation without chaos or drift)

Without clarity in these areas, cloud costs become unpredictable, political, or simply ignored until they accumulate into “surprises.”

---

## What This Project Solves

This project demonstrates how a small organization can:

- design a sandbox/platform that supports experimentation without chaos
- create **cost accountability** without bureaucracy
- align Finance + Engineering + Platform without heavy processes
- make trade-offs visible instead of implicit
- avoid click-ops drift and unowned environments
- choose services based on constraints and operating model, not hype
- shift from “cost optimization” → **decision optimization**

---

## Key Insight

> **FinOps starts at design time — not after the invoice arrives.**  
> The platform is a cost-control mechanism.

Sandbox/platform decisions define:
- which services are easy to use
- where cost signals appear
- who owns what
- how waste emerges
- how governance evolves over time

---

## Real-World Perspective

During a brief discussion on LinkedIn, Christian Forjahn highlighted that **governance and transparency** (tagging, accountability, budgets, alarming) are prerequisites for effective cost optimization — not an afterthought.

This aligns with the view that FinOps is primarily a **governance and decision-making discipline**, especially for small teams without EA-level spend.

---

## Models (A/B/C)

See: [`01_models`](./01_models)

| Dimension        | Model A — IaaS | Model B — PaaS | Model C — SaaS-ish |
|------------------|---------------|----------------|--------------------|
| Cost Signals     | uptime/sizing  | SKU/consump    | usage/seats        |
| Predictability   | medium         | high           | very high          |
| Ops Burden       | high           | medium         | low                |
| Velocity         | medium         | high           | very high          |
| Attribution      | weak           | shared         | strong             |
| Governance       | infra          | platform       | identity           |

Executive compression:

```
A: flexibility → waste risk → ops heavy
B: balanced → platform emerges → predictable
C: velocity → identity-driven → constrained customization
```

Decision heuristics: [`03_artifacts/decision_triggers.md`](./03_artifacts/decision_triggers.md)

---

## Diagrams

Preview:

![architecture + governance + cost flow](./03_artifacts/diagrams.png)

(draw.io source included)

---

## Repo Structure

```
00_context/     personas, assumptions, constraints
01_models/      A/B/C sandbox decision models
02_finops/      cost signals + governance + lifecycle
03_artifacts/   decision tables, triggers, diagrams
```

---

## Who This Is For

- Cloud/Platform teams
- Engineering managers / founders
- FinOps / Cloud governance orgs
- Consultants & boutique cloud providers
- SME/scale-up leadership

Works for buyers, hiring managers, and technical peers.

---

## License

MIT
