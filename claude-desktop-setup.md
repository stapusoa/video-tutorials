# Claude Desktop Setup

This guide walks you through installing the Claude Desktop app and signing in. Once you're done, you'll have Claude running locally and be ready to add MCP servers (Domo, Jira, etc.) in the later guides.

**Video walkthrough:** [link to YouTube video]

## What you'll need

- A Mac or Windows machine
- A Claude account (your work email should already have one — if not, sign up at [claude.ai](https://claude.ai))
- About 5 minutes

## Step 1 — Download the app

1. Go to [claude.ai/download](https://claude.ai/download).
2. Click the download button for your operating system (macOS or Windows).
3. Save the installer when prompted.

## Step 2 — Install

**On Mac:**

1. Open the downloaded `.dmg` file.
2. Drag the Claude icon into your Applications folder.
3. Open Claude from Applications. If macOS warns about an app downloaded from the internet, click **Open** to confirm.

**On Windows:**

1. Open the downloaded `.exe` installer.
2. Follow the install prompts.
3. Launch Claude from the Start menu.

## Step 3 — Sign in

1. When Claude opens, click **Sign in**.
2. Use your work email — the same one you use for [claude.ai](https://claude.ai).
3. Complete any SSO or two-factor prompts.

You should land on a chat window that looks just like the web version.

## Step 4 — Verify it's working

Type something simple like `Hello, can you confirm you're working?` and send. If you get a response, you're done with the install.

## Step 5 — Locate your config file (you'll need this later)

The MCP server guides all edit the same config file. Find it now so you know where it lives:

**Mac:**

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

You can open it in Finder with:

```bash
open ~/Library/Application\ Support/Claude/
```

**Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

If the file doesn't exist yet, that's fine — it gets created the first time you add an MCP server.

## Troubleshooting

**The app won't open on Mac ("damaged or unverified developer").**
Right-click the app in Applications, pick **Open**, then click **Open** in the dialog. macOS only asks once.

**Sign-in loops back to the login screen.**
Quit Claude fully (Cmd+Q on Mac, right-click the tray icon → Quit on Windows) and reopen. If it still fails, sign in to [claude.ai](https://claude.ai) in your browser first, then retry the desktop app.

**I don't see an option for SSO.**
Make sure you're entering your work email. The SSO option only appears after Claude detects your email domain.

**Where do app updates come from?**
Claude Desktop auto-updates in the background. You can manually check via the menu bar: **Claude → Check for Updates**.

## Next step

Now that Claude Desktop is running, head to the [Claude Code Setup](./claude-code-setup.md) guide or jump straight to [Domo MCP Server Setup](./domo-mcp-server-setup.md) to start adding integrations.