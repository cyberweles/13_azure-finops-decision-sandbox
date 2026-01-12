# Cost Signals

## Model A — IaaS
Primary signals:
- uptime (VMs)
- class/SKU sizing
- attached storage + snapshots
- bandwidth (under-observed)

Signal clarity:
- low → attribution difficult
- idle waste high

Predictability:
- medium (sizing/uptime driven)

## Model B — PaaS
Primary signals:
- SKU tier
- consumption events
- storage

Signal clarity:
- medium-high
- idle waste lower than IaaS

Predictability:
- high (SKU-based)

## Model C — SaaS-ish
Primary signals:
- user actions (build minutes)
- identity/seat pricing
- storage

Signal clarity:
- very high (close to usage)

Predictability:
- very high (usage + seats)