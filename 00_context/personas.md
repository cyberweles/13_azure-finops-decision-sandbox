# Personas (Short Narrative)

## Persona 1 — Engineering
Small team of developers building features and prototypes.
They want autonomy, fast iteration, and minimal friction.
Waste (idle VMs, orphaned storage) is usually accidental, not intentional.
Ownership is vague (“just sandbox stuff”).
Ops complexity is tolerated if it unblocks velocity.

Primary goal: ship & experiment  
Secondary goal: avoid bureaucracy  
Blind spot: lifecycle + waste + cost signaling  

---

## Persona 2 — Platform / Cloud
1–2 individuals responsible for platform consistency.
They care about IaC, tagging, reproducibility, guardrails, and avoiding drift.
They need to support experimentation without becoming a bottleneck.
They struggle when governance arrives too late or ad hoc.

Primary goal: consistency & governance  
Secondary goal: avoid click-ops & drift  
Blind spot: finance language + cost visibility  

---

## Persona 3 — Finance / Founder / Management
Not deeply technical. Wants predictability and accountability.
Sees cloud spend as part of execution maturity.
Dislikes surprises and unclear ownership.
Understands growth vs cost if the signals are visible.

Primary goal: predictability & accountability  
Secondary goal: cost ↔ velocity balance  
Blind spot: sandbox variability + learning cost  