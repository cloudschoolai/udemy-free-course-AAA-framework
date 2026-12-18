# Orchestrator prompt (paste into the main agent)

Investigate the problem on FS02 using the files in `aaa-lab3`.

1. Ask the **triage-analyst** to find what is wrong, with evidence.
2. Give its findings to the **script-drafter** to write one change proposal as a dry run.
3. Give the findings and the proposal to the **safety-reviewer**.
4. If the reviewer finds problems, send them back to the script-drafter once, then review again.
5. Output one final proposal with the reviewer's verdict at the top.

Rules: run nothing, change nothing, write nothing. The final output is for a human to approve in the change process.
