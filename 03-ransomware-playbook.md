# 03 — Ransomware Playbook

Step-by-step actions once ransomware is suspected. Each phase maps to the **NIST CSF 2.0** Respond (RS) and Recover (RC) functions. Times are targets, not limits: safety and evidence come before speed.

## Phase 1 — Detect and report (first 15 minutes)

| # | Action | Owner |
|---|---|---|
| 1.1 | Employee or night dispatcher reports warning signs (see [02 — Severity levels](02-severity-levels.md)) | Anyone |
| 1.2 | Confirm signs of ransomware: encrypted files, ransom note, mass lockouts | IT Manager |
| 1.3 | Set the severity level and start the incident log (time, who, what was seen) | IT Manager |
| 1.4 | For SEV-2 or SEV-1, call the Owner and activate the response team | IT Manager |

*NIST CSF 2.0: RS.MA (incident management), RS.AN (analysis)*

## Phase 2 — Contain (first hour)

| # | Action | Owner |
|---|---|---|
| 2.1 | **Disconnect** infected machines from the network. **Do not power off or wipe** them; they hold evidence | IT Manager |
| 2.2 | Disable any account that may be compromised; reset all admin passwords | IT Manager |
| 2.3 | Block office access to shared drives and the backup system so encryption cannot spread to them | IT Manager |
| 2.4 | Ask vendors to reset Lone Star logins and review recent activity: TMS, FleetLink portal, fuel card portal, payroll, load boards | IT Manager |
| 2.5 | Confirm the offline backup copy is untouched and keep it disconnected | IT Manager |

*NIST CSF 2.0: RS.MI (incident mitigation)*

## Phase 3 — Notify and protect money (first hour)

| # | Action | Owner |
|---|---|---|
| 3.1 | Call the cyber insurer's breach hotline; they assign the IR firm | Owner |
| 3.2 | Engage outside counsel | Owner |
| 3.3 | **Freeze all bank-detail and payment changes.** Any request to change where money goes is verified by phone to a known number, no exceptions | Controller |
| 3.4 | **Fuel cards: tighten, don't freeze.** Lower per-transaction and daily limits to normal fuel-up levels, block non-fuel purchases, and watch transactions daily. Cards stay active so no driver is stranded | Controller / Fleet Manager |
| 3.5 | Lock FleetLink and load board admin settings to the 3–4 named admins only | Operations Lead |
| 3.6 | Notify drivers through ELD messaging (backup: group text, phone tree): systems issue, keep running safely, follow paper-log instructions, ignore any unusual payment or login requests | Operations Lead |

*NIST CSF 2.0: RS.CO (communication and reporting), RS.MI*

## Phase 4 — Keep operating (hour 1 onward)

Switch to manual procedures in [04 — Keeping trucks moving](04-continuity.md): paper dispatch board, paper logs where ELDs are affected, phone and ELD messaging for drivers, manual billing records.

*NIST CSF 2.0: RC.RP (recovery plan execution)*

## Phase 5 — Keep drivers paid

Drivers who are not told about pay problems may quit. Pay is protected as a priority.

| # | Action | Owner |
|---|---|---|
| 5.1 | **Pay on time.** If payroll or settlement systems are down, repeat the last pay run manually through the bank (or payroll provider) and true up differences on the next cycle | Controller |
| 5.2 | **If pay will be late, tell drivers before payday**, not after, through ELD messaging and driver managers, with the expected pay date | Controller / Operations Lead |
| 5.3 | Owner-operator settlements: pay a documented advance based on recent averages if exact settlements cannot be calculated | Controller |
| 5.4 | Verify that no one changed driver pay rates or bank details in payroll or the TMS during the incident | Controller |

## Phase 6 — Investigate (days 1–3)

| # | Action | Owner |
|---|---|---|
| 6.1 | IR firm identifies how attackers got in, what they touched and whether data was copied out | IR firm |
| 6.2 | Check that load, rate, settlement and pay records in the TMS and payroll were not altered | Operations Lead / Controller |
| 6.3 | Report to CISA and/or the FBI's Internet Crime Complaint Center (IC3), as advised by counsel | Owner / Counsel |

*NIST CSF 2.0: RS.AN*

## Phase 7 — Eradicate and recover (days 2–5)

| # | Action | Owner |
|---|---|---|
| 7.1 | Rebuild infected machines from clean images; do not just "clean" them | IT Manager / IR firm |
| 7.2 | Restore data from the offline backup, most critical first: dispatch and billing, then payroll, then shared drives | IT Manager |
| 7.3 | Reset every password; require MFA on email, remote access and all vendor portals **before** reconnecting | IT Manager |
| 7.4 | Reconnect in stages and watch closely for 72 hours | IT Manager / IR firm |
| 7.5 | Re-enter manual records (dispatch, logs, billing) into restored systems; reconcile against paper | Operations Lead / Safety Lead |

*NIST CSF 2.0: RC.RP*

## Phase 8 — Notify affected parties (as required)

| # | Action | Owner |
|---|---|---|
| 8.1 | **Customers and brokers:** notify of any delays (see [02](02-severity-levels.md)) **and of any impact to their data**, such as shipment details, rates or contacts, as soon as counsel and the IR firm confirm it | Owner / Counsel |
| 8.2 | **Drivers and employees:** if personal data (SSNs, bank details, driver qualification files) was stolen, counsel manages required legal notices and credit-monitoring offers | Counsel / Owner |
| 8.3 | Check customer contracts for required notice terms and deadlines | Counsel |

*NIST CSF 2.0: RS.CO, RC.CO (recovery communication)*

## Phase 9 — Learn (within 2 weeks)

| # | Action | Owner |
|---|---|---|
| 9.1 | After-action review with the full team: what worked, what didn't, what to change | Incident Lead |
| 9.2 | Update the [risk register](https://github.com/washburn766/fleet-cybersecurity-risk-assessment/blob/main/04-risk-register.csv) and this plan | Incident Lead |
| 9.3 | Share a short summary with staff and drivers | Owner |

*NIST CSF 2.0: ID.IM (improvement)*
