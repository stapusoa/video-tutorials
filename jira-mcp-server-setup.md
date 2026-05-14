# Jira MCP Server Setup

This guide connects Claude Desktop to Jira (and Confluence, if you want it) so Claude can search tickets, read comments, create issues, update sprints, and pull project context into conversations.

**Video walkthrough:** [link to YouTube video]

## What you'll need

- [Claude Desktop installed and signed in](./claude-desktop-setup.md)
- Node.js 18+ (`node --version` to check)
- A Jira account with access to the projects you want Claude to use
- A Jira API token (we'll create one in Step 1)
- Your Jira instance URL (e.g. `yourcompany.atlassian.net`)

> Heads up: Claude will use your Jira permissions. It can only see and modify what you can see and modify.

## Step 1 — Create a Jira API token

1. Sign in to Atlassian, then go to [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens).
2. Click **Create API token**.
3. Name it `claude-mcp` or similar.
4. Copy the token immediately — Atlassian only shows it once. Save it temporarily in a password manager.

## Step 2 — Note your Jira details

You'll need three things in the next step:

- **Jira URL** — `https://yourcompany.atlassian.net` (Atlassian Cloud) or your self-hosted URL
- **Your email** — the email tied to your Atlassian account
- **The API token** from Step 1

## Step 3 — Open your Claude Desktop config file

**Mac:**

```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

If you already set up another MCP server (e.g. Domo), the file will already have an `mcpServers` object — you'll add Jira to it. If not, start with:

```json
{
  "mcpServers": {}
}
```

## Step 4 — Add the Jira MCP server

Add this entry inside the `mcpServers` object, alongside any servers you already have:

```json
{
  "mcpServers": {
    "jira": {
      "command": "npx",
      "args": ["-y", "mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://yourcompany.atlassian.net",
        "JIRA_USERNAME": "your.email@yourcompany.com",
        "JIRA_API_TOKEN": "your-token-from-step-1"
      }
    }
  }
}
```

If you also want Confluence access through the same server, add these env vars:

```json
"CONFLUENCE_URL": "https://yourcompany.atlassian.net/wiki",
"CONFLUENCE_USERNAME": "your.email@yourcompany.com",
"CONFLUENCE_API_TOKEN": "your-token-from-step-1"
```

> Confluence uses the same API token as Jira since they share an Atlassian account.

A full config with both Domo and Jira looks like this:

```json
{
  "mcpServers": {
    "domo": {
      "command": "npx",
      "args": ["-y", "@domo/mcp-server"],
      "env": {
        "DOMO_INSTANCE": "yourcompany.domo.com",
        "DOMO_ACCESS_TOKEN": "your-domo-token"
      }
    },
    "jira": {
      "command": "npx",
      "args": ["-y", "mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://yourcompany.atlassian.net",
        "JIRA_USERNAME": "your.email@yourcompany.com",
        "JIRA_API_TOKEN": "your-jira-token"
      }
    }
  }
}
```

Save the file. JSON is picky about commas and quotes — if you copy from the snippet above and the file won't load, paste it into a JSON validator first.

## Step 5 — Restart Claude Desktop

Fully quit Claude Desktop (Cmd+Q on Mac, right-click the tray icon → Quit on Windows) and reopen.

## Step 6 — Verify Jira is connected

Click the tools icon at the bottom of the Claude chat input. You should see Jira listed with tools like:

- `jira_search`
- `jira_get_issue`
- `jira_create_issue`
- `jira_transition_issue`
- `jira_add_comment`

Test it with:

```
Search Jira for any issues assigned to me that are in progress.
```

Claude will run a JQL query through the MCP server and return matching tickets.

## Step 7 — Try a write action

To make sure write permissions work, try:

```
Add a comment on issue PROJ-123 saying "tested by Claude — please ignore".
```

Claude will ask you to confirm before posting. If it shows the comment was added, you're set.

> Most MCP-capable tools in Claude Desktop will surface a "Run / Don't run" confirmation for write actions. Approve it manually the first few times so you have a clear sense of what Claude is doing on your behalf.

## Useful prompts to try

- "Summarize all open bugs in the ANDROID project that are P0 or P1."
- "What's the status of the issues in the current sprint for the Growth squad?"
- "Create a task in PROJ called 'Update onboarding doc' and assign it to me."
- "Find all tickets I commented on in the last 7 days."

## Troubleshooting

**Jira doesn't appear in the tools menu.**
You probably didn't fully quit Claude Desktop. Cmd+Q (Mac) or right-click tray icon → Quit (Windows), then reopen.

**"401 Unauthorized" or "authentication failed".**
- Confirm `JIRA_USERNAME` is the email tied to your Atlassian account, not a username.
- Confirm the API token is current (tokens don't expire by default but can be revoked).
- For self-hosted Jira Server / Data Center, use a Personal Access Token in `JIRA_API_TOKEN` and leave `JIRA_USERNAME` blank — Server uses bearer auth, not basic auth.

**"Cannot find module" or `npx` errors.**
Run `node --version` and `npx --version`. If they don't work, install Node.js. If they work, double-check the package name in `args`.

**"Project not found" or empty search results.**
You probably don't have access to the project in Jira. Verify by trying the same JQL search in the Jira web UI.

**Claude won't post a comment / create a ticket.**
Check that the dialog asking for your approval isn't hidden behind another window. Write actions always require explicit approval.

**View the raw logs:**

Mac:

```bash
tail -f ~/Library/Logs/Claude/mcp*.log
```

Windows: `%APPDATA%\Claude\logs\`

## Security notes

- Don't commit `claude_desktop_config.json` to any repo — your API token is in there.
- Rotate the token on the same cadence as your other credentials.
- Revoke the token from [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens) if you stop using it.

## Next step

You now have two MCP servers running. Adding more (Slack, GitHub, Salesforce, etc.) follows the same pattern — token, config block, restart, verify. Check back here as more guides get added.