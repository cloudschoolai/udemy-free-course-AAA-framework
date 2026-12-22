---
name: windows-event-triage
description: Triage an exported Windows event log (CSV with TimeCreated, Computer, Level, ProviderName, Id, Message) into ranked findings with evidence and safe next checks. Use when asked what is wrong with a Windows server, to analyse event logs, server errors, crashes, failed logons or disk warnings.
metadata:
  author: cloud-school
  version: "1.0"
  course: AI Augmented Administration (AAA)
---

# Windows event log triage

## 1. Purpose and scope

- **Does:** turns an exported event log into a short, ranked triage report a colleague can act on.
- **Does not:** change any system. Read-only analysis of the data provided. No guesses about events that are not in the data.

## 2. Inputs

- CSV with columns `TimeCreated, Computer, Level, ProviderName, Id, Message`.
- If a column is missing, list it under Data quality and continue with what is available.
- If the file has no rows for a time period, say so; do not assume nothing happened.

## 3. Steps

1. Count events by `Id` and `ProviderName`. Note the first and last time each appears.
2. Group repeating events that describe the same problem (for example 7034 and 7031 for the same service).
3. Separate **known noise** from real issues. Treat DistributedCOM 10016 as noise unless the message says otherwise, and say that you did.
4. Rank real issues by impact: service crashes and unexpected shutdowns first, then capacity warnings, then authentication failures, then name resolution warnings. Raise a group's rank if it is increasing over time.
5. For each issue, write the evidence (event IDs, counts, time window) and one or two **read-only** next checks.
6. Put any change (restart, configuration change, account change) in **Needs human approval**, written as a dry run where possible.

## 4. Guardrails

- Never recommend disabling logging, auditing or security features.
- Never suggest changes as "do this now". Changes are proposals for human approval.
- For failed logons (4625), do not name a person as responsible. Report the account and source address only, and recommend checking with the account owner and security team.
- Do not include any secrets. If the data contains a password or key, stop and report that it must be redacted.

## 5. Output format

**Summary** (two lines).

| Rank | Issue | Evidence (Id, count, window) | Next check (read-only) | Needs human approval |
|---|---|---|---|---|

**Known noise ignored:** list with counts.

**Data quality:** missing columns, gaps, anything odd.

## 6. Example

Input row: `2026-12-07 09:42:00,APP01,Error,Service Control Manager,7034,The Contoso Export Agent service terminated unexpectedly. It has done this 1 time(s).`

Output row: `| 1 | Contoso Export Agent service crashing | 7034 x7, 7031 x5, Dec 7 to Dec 10, increasing | Check the Application log for faulting module (event 1000) around each crash; check recent updates to the agent | Restart or reinstall the agent: propose with change ticket |`

## 7. Tests

- [ ] Same structure in three fresh runs.
- [ ] 10016 is listed as known noise, not as rank 1.
- [ ] The restart appears only under Needs human approval.
