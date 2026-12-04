# 02 — Severity Levels and Escalation

Every suspected incident gets a severity level. The level decides who is pulled in, how fast leadership is told and when customers hear about it. When unsure between two levels, **choose the higher one**; it can always be lowered later.

## Severity levels

| Level | What it looks like | Who responds | Leadership notified |
|---|---|---|---|
| **SEV-4 Low** | A blocked phishing email; a single malware alert that antivirus stopped | IT only | No (logged for monthly review) |
| **SEV-3 Moderate** | One workstation infected and contained quickly; no spread and no sign of data theft | IT and Incident Lead | Within 24 hours |
| **SEV-2 High** | Several machines encrypted; a stolen admin or vendor-portal login; or signs that data was copied out | Full response team and the insurer's breach hotline | **Within 1 hour** |
| **SEV-1 Critical** | Dispatch, billing or shared drives are down; a ransom note is received; or driver or payroll data was stolen | Full team, outside IR firm, counsel and affected vendors | **Immediately** |

## Extended outage

Lone Star can run dispatch on paper, phones and ELD messaging for **2–3 days** before service and compliance start to break down. The clock starts when the Operations Lead switches to manual procedures.

| Time on manual operations | Action |
|---|---|
| **0–24 hours** | Manual procedures per [04 — Keeping trucks moving](04-continuity.md). Status update to the team every 4 hours |
| **24–48 hours** | Executive Sponsor and Operations Lead decide which new loads to accept, defer or decline, protecting the largest customers and time-sensitive reefer freight first |
| **48+ hours** | Declared an **extended outage**: daily leadership review, consider temporary staff for manual paperwork, and confirm restoration estimates with the IR firm |

## After-hours detection

Most ransomware starts at night or on weekends. **Night dispatchers are Lone Star's first line of detection.**

Night dispatchers call the IT Manager directly, at any hour, if they see:

- Files that will not open or have strange new extensions
- A ransom note on any screen or in any shared folder
- The TMS, email or shared drives suddenly locking them out
- Several staff or drivers reporting the same login problem at once

If the IT Manager does not answer within 15 minutes, they call the backup IT generalist, then the Owner. They **do not** shut down or restart machines themselves, but may unplug a clearly infected workstation's network cable.

## Customer and broker communications

| When | How | What |
|---|---|---|
| **As soon as Lone Star confirms loads may be delayed** (SEV-2 or SEV-1 affecting operations) | **Email or text** to affected customers and brokers | A short notice that Lone Star is handling a systems issue, which loads may be affected, and a contact for updates |
| **Start of the next business day** | **Phone call** from account owners to each affected customer | Load-by-load status and expected timing |
| **Daily until resolved** | Email update | Progress and revised timing |

To make fast notice possible, **counsel pre-approves the email and text templates** as part of this plan (see [05 — Tabletop exercise](05-tabletop-exercise.md)). Messages state facts only: no guesses about cause, data impact or the attackers until counsel and the IR firm confirm them.

## Escalation path

```
Night dispatcher / any employee
        │
        ▼
IT Manager (Incident Lead) ── no answer in 15 min ──► Backup IT ──► Owner
        │
        ▼  rates severity
SEV-3/4: IT handles, logs it
SEV-2/1: Owner + full team + insurer hotline ──► IR firm + counsel ──► vendors, law enforcement
```
