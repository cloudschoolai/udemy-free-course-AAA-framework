# AI Augmented Administration (AAA): AI Skills to Agent Swarms

Course files for Cloud School's free Udemy course on **AI Augmented Administration (AAA)**: using AI skills, AI employees, MCP (Model Context Protocol) and agent swarms in IT operations, **safely**.

> **AAA in one sentence:** AI does the repetitive reading, drafting and checking. A human expert approves every change.
> (Not the identity "AAA" of authentication, authorization and accounting.)

Everything here is free to use and adapt. All lab data is **synthetic**: no real servers, accounts or secrets.

## Start here

1. **Download the 30-day roadmap** ([downloads/30-day-aaa-roadmap.pdf](downloads/30-day-aaa-roadmap.pdf)) and write today's date on it.
2. **Do Lab 1** ([labs/lab-01-write-your-first-skill.md](labs/lab-01-write-your-first-skill.md)). You need a browser and a free account with one AI assistant.
3. Keep the **cheatsheet** ([downloads/aaa-cheatsheet.pdf](downloads/aaa-cheatsheet.pdf)) next to you.

## What's in this repository

| Folder | What you'll find |
|---|---|
| [`labs/`](labs/) | Three lab walkthroughs and their files: sample data, skills, a charter, MCP configuration |
| [`labs/lab-01/skills/`](labs/lab-01/skills/) | Ready-to-use AI skills in the open Agent Skills format (`SKILL.md`): `windows-event-triage`, `disk-space-report` |
| [`labs/lab-01/skill-template/`](labs/lab-01/skill-template/) | The seven-part skill template |
| [`labs/lab-02/charter/`](labs/lab-02/charter/) | AI employee charter template and the WinServer Ops example |
| [`labs/lab-03/`](labs/lab-03/) | The `aaa-lab3` folder and Claude Desktop MCP configuration for Linux, macOS and Windows |
| [`agents/`](agents/) | A mini swarm: triage analyst, script drafter and safety reviewer, plus the orchestrator prompt |
| [`downloads/`](downloads/) | Accessible PDF checklists and templates |
| [`self-check/`](self-check/) | Quiz questions with explanations, and the AI role play to practise on your own |

## The labs

| Lab | You will | Time | Tools |
|---|---|---|---|
| [1. Write your first skill](labs/lab-01-write-your-first-skill.md) | Write, test and fix a disk space report skill | 20 to 30 min | Any AI assistant (free tier) |
| [2. Build an AI employee](labs/lab-02-build-an-ai-employee.md) | Turn a charter and two skills into a WinServer Ops AI employee and test its limits | 20 min | Any AI assistant (free tier) |
| [3. A guarded agent run over MCP](labs/lab-03-guarded-agent-run-over-mcp.md) | Let an agent investigate read-only, then approve only a dry-run proposal | 25 to 40 min | Claude Desktop and Node.js 24+, or watch along |

## Downloads

| File | Use it for |
|---|---|
| [AAA cheatsheet](downloads/aaa-cheatsheet.pdf) | The pillars, guardrails and terms on one page |
| [Context engineering prompt template](downloads/context-engineering-prompt-template.pdf) | Turning a vague request into a reliable one |
| [Responsible AI guardrails checklist](downloads/responsible-ai-guardrails-checklist.pdf) | Six checks before AI touches a system |
| [AI skill template](downloads/ai-skill-template.pdf) | Writing a portable `SKILL.md` |
| [AI employee charter template](downloads/ai-employee-charter-template.pdf) | Giving an AI a role, limits and an owner |
| [MCP safety checklist](downloads/mcp-safety-checklist.pdf) | Before you connect any MCP server |
| [30-day AAA roadmap](downloads/30-day-aaa-roadmap.pdf) | Your plan: one task, thirty days, measured |

## Safety rules for everything in this repo

1. Use only AI tools your organisation has approved.
2. Never paste passwords, keys, customer data or internal names into an AI tool. Use placeholders such as `__LAB_ADMIN_PASSWORD__`.
3. Read first, dry run second (`-WhatIf`, `--check`), change only after a human approves.
4. Give MCP servers the narrowest access possible, and pin their versions.

## Questions and fixes

- **Questions, or want to share what you built?** Use the [Discussions](https://github.com/cloudschoolai/udemy-free-course-AAA-framework/discussions) tab. Free Udemy courses have no Q&A, so this is where we talk.
- **Found a mistake or a tool that changed?** Please open an issue. AI products change monthly, and we keep these files current.

## About

Created by Stefanos Evangelou, Cloud Architect and Microsoft Certified Trainer, founder of [Cloud School](https://cloudschool.ai).
Product names such as Claude, ChatGPT, Microsoft Copilot, Gemini and Windows Server are trademarks of their owners. This is independent training; no vendor sponsors or endorses it.

Code, skills and templates are released under the [MIT License](LICENSE).
