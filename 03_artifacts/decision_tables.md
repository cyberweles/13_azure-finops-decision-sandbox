# Decision Table

| Dimension        | Model A — IaaS                   | Model B — PaaS                        | Model C — SaaS-ish                        |
|------------------|----------------------------------|---------------------------------------|-------------------------------------------|
| Cost Signals     | uptime, sizing, storage, bw      | SKUs, consumption, storage            | usage, seats, storage                     |
| Signal Clarity   | low                              | medium-high                           | high                                      |
| Predictability   | medium                           | high                                  | very high                                 |
| Governance       | tagging + IaC + cleanup          | IaC + SKUs + identity                 | org policies + identity                   |
| Boundary         | infra                            | service/platform                      | identity/product                          |
| Waste Patterns   | idle VMs, disks, snapshots       | over-SKU, abandoned storage           | pipeline minutes, seats, storage bloat    |
| Velocity Profile | fast start / slow maintain       | high velocity / low ops               | very high velocity / constrained          |
| Failure Modes    | drift, zombie resources          | SKU inflation, dependency sprawl      | per-seat creep, pipeline overuse          |
| Ops Burden       | high                             | medium                                | low                                       |
| Flexibility      | very high                        | medium-high                           | low-medium                                |
| Attribution      | poor                              | moderate                              | strong                                    |
| Cleanup Burden   | high (manual)                    | medium (partial automation)           | low (identity-driven)                     |
| Fit (Small Teams)| easy start, hard scaling         | balanced                              | fastest dev → limited infra               |

## Executive Compression
A: flexibility → waste risk → ops heavy

B: balanced → platform emerges → predictable

C: velocity → identity-driven → constrained customization

# Fit Matrix

| Scenario / Constraint                   | Model A — IaaS | Model B — PaaS | Model C — SaaS-ish |
|-----------------------------------------|----------------|----------------|---------------------|
| infra-heavy / ML / custom runtimes      | strong fit     | partial        | poor                |
| web/app prototyping                     | partial        | strong         | strong              |
| fast experimentation                    | medium         | strong         | very strong         |
| low ops headcount                       | poor           | strong         | very strong         |
| limited governance at start             | poor           | strong         | strong              |
| identity-centric collaboration          | partial        | strong         | very strong         |
| cost predictability                     | medium         | high           | very high           |
| consumption-based economics             | poor           | strong         | strong              |
| platform evolution path                 | weak           | strong         | limited             |
| long-term maintainability               | weak           | strong         | medium              |

# Conclusion (Minimal-Medium)

**Model A (IaaS)** offers maximum flexibility at the price of operational overhead and waste risk.  
It fits infra-heavy and ML-centric use cases, but becomes fragile as team size and workloads grow.

**Model B (PaaS)** provides the best balance for small engineering teams.  
It creates a natural platform boundary, improves predictability, and reduces ops burden without eliminating flexibility.

**Model C (SaaS-ish)** maximizes developer velocity for software-centric teams and pushes governance into identity and product controls.  
It is ideal for lean teams but constrains customization and does not scale well to infra-heavy scenarios.

> **The key insight** is that cost outcomes emerge from architecture and governance decisions — not from discounts.  
> For small teams, the highest leverage levers are design-time boundaries, transparency, and accountability.