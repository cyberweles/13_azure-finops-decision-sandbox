# Governance

## Model A — IaaS
Boundary:
- weak → infra-level choices
Requirements:
- tagging, IaC, cleanup policies
Failure modes:
- drift, unowned VMs, zombie disks

## Model B — PaaS
Boundary:
- service-level → platform emerges
Requirements:
- IaC, SKUs, identity, resource groups
Failure modes:
- SKU inflation, dependency sprawl

## Model C — SaaS-ish
Boundary:
- identity + repo + product controls
Requirements:
- role management, org policies
Failure modes:
- per-seat creep, pipeline overuse