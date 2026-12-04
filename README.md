# Ransomware Incident Response Plan

**An incident response plan and tabletop exercise for a fictional 150-truck carrier, mapped to NIST CSF 2.0 and NIST SP 800-61 Rev. 3**

> Lone Star Freight Lines and FleetLink Telematics are fictional companies. All names, figures and events are invented, and nothing comes from any real employer, vendor or incident.

## The problem

Ransomware can stop a trucking company's dispatch, billing and payroll overnight, while trucks are still on the road and drivers still need to stay legal on hours of service. Most incident response plans are written for office IT and ignore how a carrier actually keeps freight moving.

This project completes a series. My [fleet cybersecurity risk assessment](https://github.com/washburn766/fleet-cybersecurity-risk-assessment) found that **Lone Star Freight Lines** faced a High ransomware risk (R2) and had **no incident response plan** (R13). My [telematics vendor risk review](https://github.com/washburn766/telematics-vendor-risk-review) secured breach-notice terms from its ELD vendor. This plan is the next step on the roadmap.

## What I did

1. Defined scope, guiding decisions (including **no ransom payment**) and a response team with backups
2. Built severity levels, an after-hours escalation path for night dispatchers and an extended-outage timeline
3. Wrote a 9-phase ransomware playbook mapped to NIST CSF 2.0 Respond and Recover
4. Wrote trucking-specific continuity procedures: manual dispatch, **ELD malfunction rules (49 CFR 395.34)** and a reefer plan based on the November 5, 2026 federal advisory on refrigeration controller attacks
5. Designed and documented a 5-inject tabletop exercise, with gaps found and an after-action plan

## Key points

- **Keep trucks moving legally:** paper logs, 8 days of records at roadside, the 8-day ELD repair clock and extension requests
- **Protect drivers' pay:** pay on time, or tell drivers before payday, never after
- **Don't strand drivers:** tighten fuel card limits instead of freezing cards
- **Reefer loads assume readings may be wrong:** independent probes and manual checks every 2 hours
- **Tabletop findings:** an outdated contact sheet, a night dispatcher without the IT Manager's cell number, trucks missing blank logs and an untested backup, each with an owner and due date

## Project files

| File | Contents |
|---|---|
| [01-setup.md](01-setup.md) | Purpose, scope, guiding decisions, response team, driver communications |
| [02-severity-levels.md](02-severity-levels.md) | Severity levels, extended outage, after-hours detection, customer communications |
| [03-ransomware-playbook.md](03-ransomware-playbook.md) | 9-phase playbook mapped to NIST CSF 2.0 |
| [04-continuity.md](04-continuity.md) | Manual dispatch, ELD/HOS rules, reefer plan, reporting, record keeping |
| [05-tabletop-exercise.md](05-tabletop-exercise.md) | "Friday Night Lockout" scenario, findings, after-action plan, message templates |

## Skills demonstrated

- Incident response planning and playbook development
- Ransomware response, containment and recovery
- Business continuity for transportation operations
- Tabletop exercise design and after-action reporting
- NIST CSF 2.0 (Respond, Recover) and NIST SP 800-61 Rev. 3
- FMCSA hours-of-service and ELD malfunction compliance (49 CFR 395.34)
- Crisis communications for drivers, customers and leadership

## About me

I'm Scott Washburn, a transportation operations and compliance professional with 10+ years in freight brokerage, carrier management and DOT/FMCSA compliance, now moving into cybersecurity. [LinkedIn](https://www.linkedin.com/in/scottwashburn9) · [GitHub profile](https://github.com/washburn766)
