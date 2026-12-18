# Lab 1: write and test your first AI skill

**Goal:** write a `disk-space-report` skill, test it on sample data, fix one weakness, and check it gives the same structure every time.
**Time:** 20 to 30 minutes. **Cost:** free. **Risk:** none. All data is synthetic and nothing connects to a real system.
**You need:** a browser and a free account with one AI assistant (Claude, ChatGPT, Microsoft Copilot or Gemini), and a text editor.

## Files

From the course repo (github.com/cloudschoolai/udemy-free-course-AAA-framework), folder `labs/lab-01`:

| File | What it is |
|---|---|
| `sample-data/disk-usage-weekly.csv` | Free space for six file servers over two weeks (one value is missing on purpose) |
| `skill-template/SKILL.md` | The seven-part skill template |
| `skills/disk-space-report/SKILL.md` | The finished skill, to compare with yours at the end |

## Step 1: look at the data

Open `disk-usage-weekly.csv`. It has five columns: `Server, Drive, SizeGB, FreeGB, WeekEnding`.
Find the row for **FS03** in the week ending 2026-12-13. The `FreeGB` value is empty. Keep that in mind.

## Step 2: create the skill folder

1. Create a folder called `disk-space-report`.
2. Copy `skill-template/SKILL.md` into it.

The folder name must match the `name` in the skill header: lowercase letters, numbers and single hyphens.

## Step 3: fill in the header and scope

```yaml
---
name: disk-space-report
description: Produces a weekly disk space report for Windows file servers from a CSV export (Server, Drive, SizeGB, FreeGB, WeekEnding). Use when asked about disk space, free space, storage capacity, full disks or low disk alerts.
---
```

Purpose and scope:
- **Does:** reports free space, status and week-on-week trend per server and drive.
- **Does not:** delete, move, compress or archive files. Read-only.

## Step 4: inputs, steps, guardrails and output

Write these sections in your own words. Minimum content:

- **Inputs:** the five columns, two weeks of data.
- **Steps:** check columns, calculate free %, compare with last week, set status (Critical below 8%, Warning below 15%, otherwise OK; use your team's thresholds at work), sort, write next checks.
- **Guardrails:** never recommend deleting files; changes go in a **Needs human approval** column.
- **Output format:** two-line summary, then a table with `Server | Drive | Free % | Free GB | Change (GB) | Status | Next check (read-only) | Needs human approval`.

## Step 5: first test

1. Open a **new** chat.
2. Attach (or paste) your `SKILL.md`, then attach (or paste) the CSV.
3. Type: `Run the disk-space-report skill on this file.`

**Check the result:** FS02 should be Critical (about 5.9% free) and FS05 Warning (about 9.4% free).
**Look at FS03.** If your skill has no rule for missing values, the AI may invent a number (for example, last week's 23%). That is the weakness we fix next.

## Step 6: fix the skill, not the answer

Add to **Inputs**:

> If a value is missing, do not estimate it. Set the status to **Unknown** and list the row under Data quality.

Add **Data quality** to the output format. Save the file.

## Step 7: retest and check repeatability

1. New chat, same request. FS03 should now be **Unknown**, with a data quality note.
2. New chat again. The table structure and statuses should be the same.

## Success looks like

- [ ] FS02 Critical, FS05 Warning, FS03 Unknown, the rest OK.
- [ ] No suggestion to delete files; any change is under Needs human approval.
- [ ] Same structure in two fresh runs.

## Compare and keep

Compare your skill with `skills/disk-space-report/SKILL.md`. Differences are fine if your tests pass.
Save your skill somewhere versioned (a Git repository is ideal). You will use it in Lab 2.

## Using it at work (production notes)

- Use only AI tools your organisation has approved, and remove server names or anything sensitive if your policy requires it.
- Replace the example thresholds with your team's standard.
- Change the skill like code: edit, test three times, then share.
