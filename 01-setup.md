# 01 — Setup: Purpose, Scope and Response Team

> **Disclaimer:** Lone Star Freight Lines and FleetLink Telematics are fictional companies created for this portfolio project. All names, roles, contacts and figures are invented. Nothing in this plan is drawn from any real employer, vendor or incident.

## Background

Lone Star Freight Lines is a fictional Houston-based carrier with 150 trucks (dry van, reefer and flatbed) and a mix of company drivers and owner-operators. Its [fleet cybersecurity risk assessment](https://github.com/washburn766/fleet-cybersecurity-risk-assessment) found two related gaps:

- **R2 — Ransomware** shutting down office systems and shared drives (scored **High**)
- **R13 — No incident response plan**, so the team would improvise during an attack

The assessment's roadmap called for a written incident response plan and a tabletop exercise within 3–6 months. This document set is that plan. It also builds on the [telematics vendor risk review](https://github.com/washburn766/telematics-vendor-risk-review), which secured a 72-hour breach notification term from FleetLink.

## Purpose

Give Lone Star a clear, practiced way to:

1. Detect and confirm a ransomware attack quickly
2. Contain it before it spreads
3. **Keep trucks moving legally** while systems are down
4. Restore operations from clean backups
5. Meet legal, insurance and customer obligations
6. Learn from the incident and improve

## Scope

**In scope**

- Ransomware affecting Lone Star's office network, workstations, servers, shared drives and Microsoft 365
- Vendor-hosted systems (cloud TMS, FleetLink telematics portal, fuel card portal, payroll) when attackers reach them through stolen Lone Star logins
- Data theft that comes with ransomware ("double extortion"), including driver and payroll records

**Out of scope**

- Physical theft and cargo theft
- Incidents that happen entirely inside a vendor's own systems. These are handled under the vendor's contract and notification terms, with Lone Star's response following this plan where Lone Star's data or operations are affected

## Guiding decisions

| Decision | Lone Star's position |
|---|---|
| **Ransom payment** | **Lone Star will not pay a ransom.** Recovery relies on tested offline backups and manual operating procedures. Contact with the attackers, if any, happens only through the outside incident response firm and counsel. |
| **Safety first** | No step in this plan may put a driver, load or the public at risk. Trucks already on the road keep running safely under manual procedures. |
| **Compliance continues** | Hours-of-service and other DOT obligations do not pause during a cyber incident. See [04 — Keeping trucks moving](04-continuity.md). |
| **Preserve evidence** | Infected machines are isolated, not wiped, until the IR firm says otherwise. |

## Response team

| Role | Who at Lone Star | Responsibilities during an incident | Backup |
|---|---|---|---|
| **Incident Lead** | IT Manager | Runs the response, coordinates technical work and the outside IR firm | Senior IT generalist |
| **Executive Sponsor** | Owner/President | Approves major decisions: shutting down systems, engaging outside firms, public statements | Controller |
| **Operations Lead** | Operations Manager | Switches dispatch to manual procedures and keeps loads moving | Senior dispatcher |
| **Safety & Compliance Lead** | Safety Director | Paper logs, HOS compliance, ELD malfunction rules, DOT record-keeping | Safety coordinator |
| **Finance Lead** | Controller | Freezes payment changes, manages payroll and settlements, opens the insurance claim | Billing supervisor |
| **Communications Lead** | Owner/President, with outside counsel | Messages to drivers, staff, customers and brokers | Operations Manager |

**Outside partners**

| Partner | When to contact |
|---|---|
| Cyber insurer's breach hotline | Within the first hour of a confirmed incident. Most policies require prompt notice and use of approved firms |
| Outside incident response (IR) firm | Assigned through the insurer; handles forensics and recovery support |
| Outside legal counsel | Immediately; advises on notification laws and directs the investigation |
| CISA and/or the FBI's IC3 | After counsel is engaged |
| Key vendors (TMS, FleetLink, fuel card, payroll) | To reset Lone Star accounts and check for misuse |

All partner phone numbers are kept on a **printed contact sheet** in the Operations Manager's and IT Manager's offices, because email and shared drives may be unavailable.

## Driver communications

| Channel | Use |
|---|---|
| **Primary: FleetLink ELD messaging** | Fleet-wide instructions. The telematics platform is cloud-hosted and usually stays available when office systems are down |
| **Backup: group text** | If ELD messaging is unavailable or the FleetLink account may be compromised |
| **Backup: phone tree** | Each driver manager calls their own drivers; used for anything sensitive or when other channels fail |

Driver phone numbers are kept on the same printed contact sheet and in a secured offline copy, updated monthly.

## Framework

This plan follows the **NIST Cybersecurity Framework (CSF) 2.0** functions **Respond (RS)** and **Recover (RC)**, and the incident response guidance in **NIST SP 800-61 Rev. 3**.
