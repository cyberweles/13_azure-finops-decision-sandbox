# Lifecycle

## Model A — IaaS
Lifecycle:  
creation → running → forgotten → cleanup (late)

Cleanup:  
manual or reactive

Automation Fit:  
low-mid (requires discipline & IaC)

## Model B — PaaS
Lifecycle:  
creation → usage → idle → clean

Cleanup:  
partial automation via platform

Automation Fit:  
mid-high (IaC + schedules)

## Model C — SaaS-ish
Lifecycle:  
create → use → delete/disable

Cleanup:  
simple + identity-driven

Automation Fit:  
high (policy + org controls)