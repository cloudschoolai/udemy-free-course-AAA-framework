# Mini swarm: three specialist agents (Lecture 5.5)

Three short agent definitions and an orchestrator prompt. They are plain Markdown, so you can use them in two ways:

1. **Claude Code subagents:** copy the three files into a project's `.claude/agents/` folder. The header (`name`, `description`, `tools`) follows the Claude Code subagent format. Check the current Claude Code documentation, because the format can change.
2. **Any assistant:** open three chats (or three custom assistants), paste one file's body into each as instructions, and pass the output from one to the next yourself. You are the orchestrator.

All three are **read-only**: they only use read tools, and the final output is a proposal for a human, never an action.

| File | Role |
|---|---|
| `triage-analyst.md` | Finds what is wrong, with evidence |
| `script-drafter.md` | Writes the fix as a dry run with pre-check and rollback |
| `safety-reviewer.md` | Challenges both, and blocks anything unsafe |
| `orchestrator-prompt.md` | The prompt that coordinates them |
