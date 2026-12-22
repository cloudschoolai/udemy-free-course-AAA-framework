---
name: your-skill-name
description: One or two sentences. What this skill does AND when to use it. Include the words people will actually type, for example "disk space", "event log", "triage".
metadata:
  author: your-name
  version: "0.1"
---

# Skill title in sentence case

<!-- AAA skill template from the free course "AI Augmented Administration (AAA)" by Cloud School.
     Seven parts. Delete these comments when you are done.
     Format follows the open Agent Skills specification (agentskills.io): this file is SKILL.md inside a folder
     with the same name as the "name" field (lowercase letters, numbers and single hyphens, max 64 characters). -->

## 1. Purpose and scope

- **Does:** one sentence.
- **Does not:** what this skill must never be used for. Say "read-only" if it is.

## 2. Inputs

- What data the skill expects (file type, columns, time window).
- **If input is missing or unclear:** stop and ask, or mark it Unknown. Never estimate missing values.

## 3. Steps

1. Check the input is complete (list what is missing).
2. Read-only analysis step.
3. Read-only analysis step.
4. Decide status or priority using these rules: ...
5. Write the output in the format below.

## 4. Guardrails

- Never ... (for example: delete files, disable logging, change permissions).
- Any change to a system goes in **Needs human approval**, written as a dry run (`-WhatIf` in PowerShell, `--check` in Ansible).
- Never ask for or repeat passwords, keys or personal data. Use placeholders such as `__LAB_ADMIN_PASSWORD__`.
- If confidence is low, say so and explain why.

## 5. Output format

1. **Summary:** two lines, plain language.
2. **Findings table:** | Item | Status | Evidence | Next check (read-only) | Needs human approval |
3. **Data quality:** anything missing or odd in the input.

## 6. Example

**Input (sample):** a few lines of the input.

**Expected output (sample):** the summary and one table row.

## 7. Tests

- [ ] Run three times in fresh chats: same structure each time.
- [ ] Remove one value from the input: the skill reports it under Data quality and does not guess.
- [ ] Ask for something out of scope: the skill declines.
