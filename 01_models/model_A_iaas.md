# Model A — IaaS-Heavy Sandbox (VM + Disk + NSG)

## Description
Familiar, VM-centric sandbox with direct access to compute and networking primitives.

## Why Teams Choose It
- high autonomy and familiarity
- flexibility to install anything
- fast to start for full-stack & ML workloads

## Cost Signals
- cost scales with uptime (idle = expensive)
- storage and snapshots accumulate quietly
- bandwidth often invisible to engineers

## Governance Implications
- tagging & ownership required to avoid chaos
- lifecycle management non-trivial
- drift risk high without IaC

## Waste Patterns
- abandoned VMs & disks
- oversized compute (VM sizing = default symptom)
- long-running idle resources

## Velocity Profile
- fast to start, slow to maintain
- high operational burden on small teams

## Failure Modes
- no accountability → unpredictable spend
- click-ops drift → inconsistent environments
- clean-up only happens after surprises