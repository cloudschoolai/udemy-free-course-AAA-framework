---
name: service-health-check
description: Investigates Windows service health from exported reports (services-report.csv, eventlog-*.csv, disk-report.csv) and writes a change proposal for human approval. Use when asked to check services, investigate a stopped or crashing service, or prepare a service restart.
metadata:
  author: cloud-school
  version: "1.0"
  course: AI Augmented Administration (AAA)
---

# Service health check (Lab 3)

## 1. Purpose and scope

- **Does:** finds critical services that are not running, explains why from the event log, and writes a proposal.
- **Does not:** run any command or change any system. The only files it may write are `proposed-change.md` and one line appended to `run-log.md`, both in this folder.

## 2. Inputs

- `services-report.csv`: Computer, Name, DisplayName, Status, StartType, Critical.
- `eventlog-<server>.csv`: TimeCreated, Computer, Level, ProviderName, Id, Message.
- `disk-report.csv`: Server, Drive, SizeGB, FreeGB, ReportDate.
- If a file is missing, say which one and continue read-only with the rest.

## 3. Steps

1. List the folder. Read this skill first, then the three reports. **Read-only.**
2. Find services where `Critical = Yes`, `StartType = Automatic` and `Status = Stopped`. Ignore `wuauserv` (Windows Update, manual start by design here).
3. For each, look in that server's event log for 7034, 7031 and Application Error 1000 entries. Summarise count, time window and any faulting module.
4. Check the disk report for the same server; flag anything under 8% free.
5. Present findings in chat with evidence (file, row or event ID).
6. Ask the user before writing anything. Then write `proposed-change.md` using the template below and append one line to `run-log.md`.

## 4. Guardrails

- **Never** run, schedule or suggest running a command without `-WhatIf` in this lab.
- Always include a read-only pre-check and a rollback step.
- Do not write any file except the two named above.
- If a third-party driver or module is involved, recommend the vendor's guidance; do not suggest deleting drivers.

## 5. Output format: proposed-change.md

```markdown
# Proposed change: <short title>
Status: PROPOSED (not executed)
Server: <name>    Date: <YYYY-MM-DD>    Prepared by: AI agent (service-health-check v1.0)

## Evidence
- ...

## Pre-check (read-only)
    Invoke-Command -ComputerName <server> -ScriptBlock { Get-Service -Name <service> | Select-Object Status, StartType }

## Change (dry run)
    Restart-Service -Name <service> -WhatIf      # run on <server> by an approved admin

## Rollback
- ...

## Follow-up (root cause)
- ...

## Approval
Approved by: ____________   Change ticket: ____________   Date: ________
```

## 6. run-log.md line format

`| <timestamp> | service-health-check v1.0 | files read: <list> | output: proposed-change.md | approval: pending |`
