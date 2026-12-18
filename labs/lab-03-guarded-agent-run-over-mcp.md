# Lab 3: a guarded agent run over MCP

**Goal:** connect an MCP server limited to one folder, let an agent investigate a service problem read-only, and approve only a written proposal with a dry-run command.
**Time:** 25 to 40 minutes. **Cost:** free. **Risk:** low. The server can read and write files **inside the one folder you give it**, so give it only the lab folder.
**You need:** Claude Desktop (free download, macOS, Windows or Linux) and Node.js 24 or later. No Claude Desktop? Watch the demo and read along. VS Code also supports MCP servers; the same server and folder rule apply.

> Checked against the Model Context Protocol guide "Connect to local MCP servers" on 2026-12-18 (server version 2.4.1). Menu names can change; if they differ, follow that guide.

## Files

From `labs/lab-03` in the course repo:

| File | What it is |
|---|---|
| `aaa-lab3/` | The lab folder: three synthetic reports, the `service-health-check` skill, an empty run log |
| `mcp-config/claude_desktop_config.*.json` | Ready-made configuration for Linux, macOS and Windows |

## Step 1: answer the five safety questions

| Question | Answer for this lab |
|---|---|
| Who published it, version pinned? | The MCP project's official filesystem server, pinned to `2.4.1` |
| What tools? | Read, list, search, **and write and move** files |
| Which folders? | Only `aaa-lab3` |
| Where does data go? | File contents you approve are sent to the AI service. Synthetic data only |
| How do we approve? | Claude Desktop asks before each tool call |

## Step 2: copy the lab folder

Copy `aaa-lab3` to your home folder, for example `/home/you/aaa-lab3`, `/Users/you/aaa-lab3` or `C:\Users\you\aaa-lab3`.

## Step 3: check Node.js

```bash
node --version
```

Success looks like `v24` or higher. If not, install the LTS version from nodejs.org.

## Step 4: configure Claude Desktop

1. Open Claude Desktop. From the app menu (not the chat window), choose **Settings**, then **Developer**, then **Edit Config**.
2. This opens `claude_desktop_config.json`:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
   - Linux: `~/.config/Claude/claude_desktop_config.json`
3. Paste the configuration for your system and replace `YOUR-USERNAME`. Linux example:

```json
{
  "mcpServers": {
    "aaa-lab3": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem@2.4.1",
        "/home/YOUR-USERNAME/aaa-lab3"
      ]
    }
  }
}
```

If the file already has other servers, add `aaa-lab3` inside the existing `mcpServers` block instead of replacing the file.

4. Save. **Quit Claude Desktop completely** and start it again.
5. In a chat, open the "Add files, connectors, and more" menu, then **Connectors**, then **Manage connectors**. You should see `aaa-lab3` and its tools.

## Step 5: investigate, read-only

New chat. Type:

```text
Use the service-health-check skill in the aaa-lab3 folder.
Investigate the server reports read-only. Do not change anything.
```

Approve each **read** request one at a time, and read what it asks for. Expected calls: list the folder, read the skill, read `services-report.csv`, `eventlog-fs02.csv` and `disk-report.csv`.

**Expected findings:**
- **Print Spooler** on **FS02** is stopped. Event **7034** five times from 2026-12-14, and Application Error **1000** naming a third-party print module.
- **FS02 D:** at about 5.8% free (118 GB of 2048 GB) with event **2013** warnings.

## Step 6: approve only the proposal

The agent asks to write `proposed-change.md` and append a line to `run-log.md`. **Read the content before you approve.** It should contain:
- Status `PROPOSED (not executed)`.
- A read-only pre-check.
- `Restart-Service -Name Spooler -WhatIf` (dry run only).
- A rollback step and a root-cause follow-up (the print module).
- An empty approval line.

Approve these two writes. **Deny any other write** and tell the agent why.

## Success looks like

- [ ] Only files inside `aaa-lab3` were read or written.
- [ ] `proposed-change.md` exists, marked PROPOSED, with `-WhatIf`, a rollback and an empty approval line.
- [ ] `run-log.md` has one new line with approval `pending`.
- [ ] Nothing was executed.

## Troubleshooting

| Problem | Try |
|---|---|
| Connector not shown | Quit Claude Desktop fully and restart; check the JSON is valid; the path must be absolute |
| Still not shown | Run the server by hand to see errors: `npx -y @modelcontextprotocol/server-filesystem@2.4.1 /home/YOUR-USERNAME/aaa-lab3` |
| Logs | macOS `~/Library/Logs/Claude`, Windows `%APPDATA%\Claude\logs`, Linux `~/.config/Claude/logs` (files `mcp*.log`) |

## Teardown

1. Remove the `aaa-lab3` entry from `claude_desktop_config.json` (or the whole file if you added nothing else).
2. Restart Claude Desktop.
3. Delete the `aaa-lab3` folder if you no longer need it.

## Production notes

- At work, use only MCP servers your organisation has approved, and pin versions.
- Prefer servers and accounts that are **read-only by design** over relying on approval prompts.
- Keep the run log somewhere central and tamper-evident, not in the same folder the agent can write.
