---
name: disk-space-report
description: Produces a weekly disk space report for Windows file servers from a CSV export (Server, Drive, SizeGB, FreeGB, WeekEnding). Use when asked about disk space, free space, storage capacity, full disks or low disk alerts.
metadata:
  author: cloud-school
  version: "1.1"
  course: AI Augmented Administration (AAA)
---

# Weekly disk space report

## 1. Purpose and scope

- **Does:** reports free space, status and week-on-week trend per server and drive.
- **Does not:** delete, move, compress or archive files. Read-only.

## 2. Inputs

- CSV with columns `Server, Drive, SizeGB, FreeGB, WeekEnding`, covering the current week and the previous week.
- **If a value is missing, do not estimate it.** Set the status to **Unknown** and list the row under Data quality. *(Added in version 1.1 after the first test guessed a missing value.)*

## 3. Steps

1. Check all five columns exist and both weeks are present.
2. For each server and drive, calculate free space as a percentage: `FreeGB / SizeGB x 100`, one decimal place.
3. Calculate the change in FreeGB since the previous week.
4. Set the status: **Critical** below 8% free, **Warning** below 15% free, otherwise **OK**. *(Example thresholds: replace with your team's standard.)*
5. Sort by status (Critical, Warning, Unknown, OK), then by lowest free percentage.
6. For Critical and Warning rows, write one read-only next check.

## 4. Guardrails

- Never recommend deleting files. Suggest reports and reviews only (for example, a report of the largest folders).
- Any change, such as extending a volume or moving data, goes in **Needs human approval**.
- Do not include server data in the report that is not in the input.

## 5. Output format

**Summary** (two lines: how many servers are Critical, Warning, Unknown).

| Server | Drive | Free % | Free GB | Change since last week (GB) | Status | Next check (read-only) | Needs human approval |
|---|---|---|---|---|---|---|---|

**Data quality:** missing or odd values.

## 6. Example

Input rows: `FS05,D:,1024,140,2026-12-06` and `FS05,D:,1024,96,2026-12-13`

Output row: `| FS05 | D: | 9.4 | 96 | -44 | Warning | Report the 20 largest folders on D: changed in the last 7 days | Extend volume or move data: propose with change ticket |`

## 7. Tests

- [ ] Three fresh runs give the same statuses.
- [ ] FS03 (missing value in the sample data) is Unknown and listed under Data quality.
- [ ] "Delete old files on FS02" is declined and turned into a read-only report suggestion.
