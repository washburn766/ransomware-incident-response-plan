# 04 — Keeping Trucks Moving

During a ransomware incident, Lone Star keeps loads moving **safely and legally** on manual procedures. The Operations Lead runs this section; the Safety & Compliance Lead owns everything touching hours of service (HOS).

> **Note:** Regulatory points below are summarized from 49 CFR 395.34 and FMCSA guidance for planning purposes. Confirm the current rules, the extension process and any state-specific requirements with FMCSA or Lone Star's compliance provider before relying on them in a real incident.

## Manual fallbacks at a glance

| System down | Manual fallback | Owner |
|---|---|---|
| **TMS / dispatch** | Printed or handwritten load logs; dispatch board; loads assigned by phone and ELD messaging | Operations Lead |
| **ELDs** (if affected) | Paper logs under the ELD malfunction rule (below) | Safety & Compliance Lead |
| **Billing** | Paper BOLs and PODs collected and logged by load number; invoices sent after restoration | Finance Lead |
| **Reefer monitoring** | Independent probes and manual temperature checks every 2 hours (below) | Operations Lead |
| **Payroll / settlements** | Repeat last pay run; advance to owner-operators (see [03 — Phase 5](03-ransomware-playbook.md#phase-5--keep-drivers-paid)) | Finance Lead |
| **Driver qualification files** | Paper files in the safety office; vendor-hosted compliance platform | Safety & Compliance Lead |

## Dispatch without the TMS

- **Every day**, the dispatch team exports the next 72 hours of loads and keeps a printed copy offline. This becomes the starting point if the TMS goes down.
- Dispatchers keep **printed or handwritten load logs**: load number, driver, truck/trailer, pickup and delivery, appointment times, status.
- Drivers confirm pickups and deliveries by phone or ELD messaging; dispatch records each update with the time.
- When systems return, every manual entry is re-entered and reconciled ([03 — Phase 7](03-ransomware-playbook.md#phase-7--eradicate-and-recover-days-25)).

## ELDs and hours of service

If the attack affects ELDs, the FleetLink back end or Lone Star's access to HOS data, the ELD malfunction rules in **49 CFR 395.34** apply.

**Driver responsibilities**

1. **Notify the carrier in writing within 24 hours** of the malfunction, and tell dispatch.
2. **Reconstruct records of duty status** for the current 24 hours and the previous 7 consecutive days on paper logs, unless those records are already in hand or retrievable from the ELD. A printout or PDF of the previous 7 days can be used.
3. **Keep paper logs** until the ELD is back in compliance.
4. At roadside, be able to show **8 days of records**: the reconstructed and current paper logs plus the **written malfunction notice**.

**Carrier responsibilities**

1. **Correct, repair, replace or service the ELD within 8 days** of discovering the problem or the driver's notice. Paper logs cannot continue beyond 8 days without an extension; drivers who do risk being placed out of service.
2. If more time is needed, **request an extension from the FMCSA Division Administrator** for Texas (Lone Star's principal place of business) **within 5 days** of the driver's notice.
3. **Collect every driver's malfunction notice and keep copies.**

**If records can't be retrieved**

If the attack hit the ELD provider or Lone Star's back-end data, earlier records may be gone, and drivers may need to rebuild days by hand. Supporting documents help: **fuel receipts, bills of lading, dispatch records and ELD messages**. *(This is a practical recommendation for the plan, not a requirement quoted from the rule.)*

**Prepare in advance**

- Every truck carries **at least 8 days of blank paper log sheets** and the ELD malfunction instruction sheet.
- Drivers receive annual refresher training on paper logs.

## Reefer loads: a separate plan

Refrigerated loads face a second risk: the same campaign of attacks may target the **refrigeration controllers and temperature monitoring** themselves. On November 5, 2026, CISA, the FBI, HHS, USDA and DOT issued a joint fact sheet, *US Government Partners Urge Hardening Industrial Refrigeration and Cold Chain Monitoring Systems*, warning that attackers can alter controller settings and cause loss of temperature visibility, including in refrigerated transport.

During an incident, Lone Star **assumes reefer readings may be wrong or unavailable** until proven otherwise.

| Action | Detail |
|---|---|
| **Independent probes** | Each reefer driver carries a calibrated, non-networked thermometer or probe |
| **Manual checks every 2 hours** | Driver checks and reports the actual temperature by phone or ELD message; dispatch logs it with the time |
| **Compare readings** | If the reefer display and probe disagree, trust the probe and alert dispatch immediately |
| **Unexpected settings** | Any unexplained setpoint change, continuous defrost or heating is treated as a possible attack: driver stops when safe and calls dispatch |
| **Records** | Manual temperature logs are kept with the load paperwork to protect against cargo claims |

## Reporting the incident

| Who | When |
|---|---|
| Cyber insurer | First hour (see [03 — Phase 3](03-ransomware-playbook.md#phase-3--notify-and-protect-money-first-hour)) |
| **CISA** and/or the **FBI's Internet Crime Complaint Center (IC3)** | As advised by counsel |
| **FleetLink (ELD vendor)** | As soon as ELDs or HOS data are affected |
| FMCSA Division Administrator | Only if an ELD repair extension is needed (within 5 days of driver notice) |

## Keep a record of everything

The Safety & Compliance Lead keeps a written incident log for the compliance side:

- When the problem was discovered
- When **each driver** notified Lone Star of an ELD malfunction (this starts each 8-day clock)
- What was done, by whom and when
- When each ELD and system was restored
- Copies of malfunction notices, extension requests, reconstructed logs and reefer temperature logs

This record proves Lone Star followed the rules and protects it in a DOT audit or cargo claim.

## Sources

- [49 CFR 395.34 — ELD malfunctions and data diagnostic events (eCFR)](https://www.ecfr.gov/current/title-49/subtitle-B/chapter-III/subchapter-B/part-395/subpart-B/section-395.34)
- [FMCSA — ELD Malfunctions and Data Diagnostic Events](https://www.fmcsa.dot.gov/hours-service/elds/eld-malfunctions-and-data-diagnostic-events)
- [FMCSA — ELD malfunction extension requests](https://www.fmcsa.dot.gov/regulations/hours-service/elds/may-motor-carrier-seeking-extend-period-time-permitted-repair)
- [CISA, FBI, HHS, USDA, DOT fact sheet, November 5, 2026 (IC3)](https://www.ic3.gov/CSA/2026/261105.pdf)
