# 05 — Tabletop Exercise: "Friday Night Lockout"

A tabletop exercise is a guided discussion where the response team walks through a simulated attack, one development ("inject") at a time, to test this plan before a real incident does. The results below are from Lone Star's first exercise (fictional).

## Exercise details

| | |
|---|---|
| **Format** | 2.5-hour discussion-based exercise, in person, led by a facilitator |
| **Participants** | Incident Lead (IT Manager), Executive Sponsor (Owner), Operations Lead, Safety & Compliance Lead, Finance Lead (Controller), Communications Lead, **a night dispatcher** and **a driver manager** |
| **Objectives** | 1. Test detection and after-hours escalation 2. Test manual dispatch and HOS procedures 3. Test driver pay and communications 4. Test customer communications 5. Find gaps before attackers do |
| **Ground rules** | No real systems are touched. Answer as you would in real life, not as the plan says. Saying "I don't know" is a useful finding |

## Scenario

It is a **Friday night in late May**, the start of peak season. Freight volume is high, drivers are running full schedules, and **driver pay and owner-operator settlements go out Monday**. Attackers picked this timing on purpose: peak season maximizes pressure on Lone Star to restore systems fast.

## Injects

### Inject 1 — Friday 11:40 PM: "The load list won't open"
The night dispatcher cannot open the shared load list. File names now end in `.lckd`, and a text file titled `READ_ME_TO_RESTORE.txt` appears in every shared folder.

**Questions:** Who does the night dispatcher call? What severity is this? What should the dispatcher *not* do?

**Expected actions (plan reference):** Night dispatcher calls the IT Manager directly; backup chain after 15 minutes ([02](02-severity-levels.md#after-hours-detection)). SEV-1 (ransom note). Do not power off machines ([03 — Phase 2](03-ransomware-playbook.md#phase-2--contain-first-hour)).

### Inject 2 — Saturday 6:00 AM: "40 trucks need loads"
The TMS login fails for everyone. Forty trucks need dispatching today, including six reefer loads.

**Questions:** How does dispatch run? Where is today's load information?

**Expected actions:** Switch to printed or handwritten load logs, starting from the daily 72-hour printout; assign loads by phone and ELD messaging ([04](04-continuity.md#dispatch-without-the-tms)).

### Inject 3 — Saturday 10:00 AM: "ELDs won't sync, and a reefer is defrosting"
Three drivers report their ELDs will not sync. A reefer driver hauling frozen product reports the unit display shows continuous defrost; the setpoint looks wrong.

**Questions:** What do the three drivers do? What does the reefer driver do?

**Expected actions:** Written malfunction notice within 24 hours, reconstruct 7 prior days, paper logs, 8-day repair clock starts per driver ([04](04-continuity.md#elds-and-hours-of-service)). Reefer driver stops when safe, checks the independent probe, calls dispatch; treated as a possible attack ([04](04-continuity.md#reefer-loads-a-separate-plan)).

### Inject 4 — Sunday 2:00 PM: "They have our payroll data"
The attackers email the Owner claiming they stole payroll and driver files, and post a sample with five drivers' names and partial bank details. Settlements are due Monday. The payroll system is unreachable.

**Questions:** Do we pay? How are drivers paid on time? What do we tell drivers, and when?

**Expected actions:** No ransom payment; IR firm and counsel handle any contact ([01](01-setup.md#guiding-decisions)). Repeat last pay run, owner-operator advances; tell drivers before payday if anything will be late ([03 — Phase 5](03-ransomware-playbook.md#phase-5--keep-drivers-paid)). Counsel begins data-breach notice review ([03 — Phase 8](03-ransomware-playbook.md#phase-8--notify-affected-parties-as-required)).

### Inject 5 — Monday 8:00 AM: "Where's my freight, and is my data safe?"
Two major customers call about late loads. One asks directly whether their shipment and rate data was exposed.

**Questions:** What do we say? Who says it?

**Expected actions:** Counsel-approved email/text already sent; account owners call at start of business; facts only, no guesses about data until counsel and the IR firm confirm ([02](02-severity-levels.md#customer-and-broker-communications)).

## What the exercise uncovered

| # | Gap found | Inject | Risk if not fixed |
|---|---|---|---|
| G1 | **The printed contact sheet was out of date**: two vendor numbers and one driver manager's cell were wrong | 1, 4 | Delays reaching vendors and drivers in the first hours |
| G2 | **The night dispatcher did not have the IT Manager's cell number**, only his office extension | 1 | After-hours detection fails; attack spreads overnight |
| G3 | **Several trucks were missing blank paper log sheets** | 3 | Drivers cannot keep legal logs; out-of-service risk at roadside |
| G4 | **The offline backup had never been restore-tested** | 2, 4 | Recovery could take far longer than planned, or fail |

## After-action plan

| # | Fix | Owner | Due |
|---|---|---|---|
| G1 | Update the printed contact sheet monthly; assign an owner and add a "last verified" date | Operations Lead | 30 days, then monthly |
| G2 | Give all dispatchers a wallet card and phone contact with the IT Manager's, backup IT's and Owner's cell numbers | IT Manager | 7 days |
| G3 | Audit every truck for 8+ days of blank logs and the malfunction instruction sheet; add to the pre-trip checklist | Safety & Compliance Lead | 30 days |
| G4 | Run a full restore test from the offline backup, then repeat quarterly | IT Manager | 30 days, then quarterly |
| — | Re-run the tabletop with a new scenario | Incident Lead | 12 months |

## Pre-approved message templates

Counsel reviews and approves these in advance so they can go out fast. Bracketed fields are filled in at the time.

**Customer / broker — initial notice (email or text)**
> Lone Star Freight Lines is responding to a systems issue that may affect some deliveries. Your load(s) [load numbers] may be delayed. Our team is working to keep freight moving, and [name] will call you at the start of business hours with an update. Contact: [phone].

**Drivers — initial notice (ELD message)**
> Systems issue at the office. Keep running safely. If your ELD malfunctions, switch to paper logs and send dispatch a written notice. Do not act on any message asking you to change bank details or log in somewhere new. Call your driver manager with questions.

**Drivers — pay update (ELD message, sent before payday)**
> Pay update: [Settlements will go out on time / Settlements will be delayed until (date)]. Questions: call [name] at [phone].

## NIST mapping

This exercise supports **NIST CSF 2.0 ID.IM** (improvement from exercises and incidents) and the preparation activities in **NIST SP 800-61 Rev. 3**.
