# Domo MCP Server Setup

This guide connects Claude Desktop to Domo so Claude can search Domo content, run SQL queries against your datasets, and pull data into a conversation.

**Video walkthrough:** [link to YouTube video]

## What you'll need

- [Claude Desktop installed and signed in](./claude-desktop-setup.md)
- Node.js 18+ (`node --version` to check)
- A Domo account with access to the datasets you want Claude to use
- A Domo access token (we'll create one in Step 1)

> Heads up: the Domo MCP server lets Claude query data on your behalf. Only point it at data you're already allowed to access — Claude inherits your permissions.

## Step 1 — Create a Domo access token

1. Sign in to Domo in your browser.
2. Go to **Admin → Authentication → Access Tokens**.
3. Click **Create New Access Token**.
4. Give it a name like `claude-mcp` so you can identify it later.
5. Choose an expiration date that matches your team's policy.
6. Copy the token immediately — Domo only shows it once. Save it somewhere temporarily (a password manager is best).

## Step 2 — Find your Domo instance URL

Your Domo URL is the subdomain you sign in at, for example:

```
https://yourcompany.domo.com
```

The instance part is `yourcompany.domo.com`. You'll need this in the next step.

## Step 3 — Open your Claude Desktop config file

**Mac:**

```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

If the file doesn't exist, create it with this starter content:

```json
{
  "mcpServers": {}
}
```

## Step 4 — Add the Domo MCP server

Paste the following inside the `mcpServers` object, replacing the placeholders with your real values:

```json
{
  "mcpServers": {
    "domo": {
      "command": "npx",
      "args": ["-y", "@domo/mcp-server"],
      "env": {
        "DOMO_INSTANCE": "yourcompany.domo.com",
        "DOMO_ACCESS_TOKEN": "your-token-from-step-1"
      }
    }
  }
}
```

> Replace `@domo/mcp-server` with the exact package name your team uses if it differs — confirm in Domo's internal docs or with whoever set up the integration.

Save the file.

## Step 5 — Restart Claude Desktop

Fully quit Claude Desktop (Cmd+Q on Mac, right-click the system tray icon → Quit on Windows) and reopen it. MCP servers are only loaded at startup.

## Step 6 — Verify Domo is connected

In Claude Desktop, click the small **tools** icon (a plug or hammer, depending on version) at the bottom of the chat input. You should see Domo listed with tools like:

- `DomoSqlQueryTool`
- `FileSetQueryTool`
- `SearchTool`

Test it with a prompt like:

```
Use the Domo search tool to find any dashboards related to revenue.
```

Claude will call the MCP server, and you'll see the results inline.

## Step 7 — Try a SQL query

Try something simple:

```
Run a SQL query against the dataset called "Sales Pipeline" to count rows by stage.
```

Claude will run the query through `DomoSqlQueryTool` and return results.

## Troubleshooting

**Domo doesn't appear in the tools menu.**
Check that you fully quit and reopened Claude Desktop (not just closed the window). On Mac, the dot under the Claude icon in the dock indicates it's still running.

**"Authentication failed" or 401 errors.**
Your token is wrong, expired, or missing required scopes. Regenerate it in Domo Admin and update the config.

**"Cannot find module" or `npx` errors.**
Run `node --version` and `npx --version` in a terminal. If either fails, install Node.js. If they work, the package name in `args` might be wrong — double-check it.

**Claude responds but says the tool failed.**
Click the tool call in the chat to expand the error message. The most common causes are:

- Wrong `DOMO_INSTANCE` (no `https://`, no trailing slash)
- Dataset doesn't exist or you don't have permission
- SQL syntax that Domo doesn't accept (it uses MySQL-style syntax for most things)

**Where do I see the raw logs?**

On Mac:

```bash
tail -f ~/Library/Logs/Claude/mcp*.log
```

On Windows, check `%APPDATA%\Claude\logs\`.

## Security notes

- Treat your Domo access token like a password. Don't commit `claude_desktop_config.json` to any repo.
- Rotate the token on the same cadence your team uses for other credentials.
- If you leave the company or change roles, revoke the token from Domo Admin.

## Next step

Add another MCP server — try the [Jira MCP Server Setup](./jira-mcp-server-setup.md) next. The pattern is the same: token, config, restart, verify.