# Figma MCP Server Setup

This guide connects Claude Desktop to Figma so Claude can read frames, extract design tokens, generate code from designs, and pull component specs into conversations.

**Video walkthrough:** [link to YouTube video]

## What you'll need

- [Claude Desktop installed and signed in](./claude-desktop-setup.md)
- A Figma account with access to the files you want Claude to use
- The Figma desktop app (required for the official Dev Mode MCP server) **or** Node.js 18+ if you're using a community alternative
- For Dev Mode MCP: a **Professional, Organization, or Enterprise** Figma plan with Dev Mode access

> Heads up: Figma offers an official **Dev Mode MCP server** built into the desktop app. If you have Dev Mode access, use that — it's the most reliable option. If you're on a Starter plan or want something lightweight, the community `figma-developer-mcp` works with just a Personal Access Token.

This guide covers both. Pick the path that fits your setup.

---

## Option A — Official Figma Dev Mode MCP server (recommended)

### Step 1 — Enable Dev Mode MCP in the Figma desktop app

1. Open the **Figma desktop app** (this won't work in the browser).
2. Go to the **Figma menu** in the top-left → **Preferences**.
3. Find **Enable Dev Mode MCP Server** and toggle it on.
4. You should see a confirmation that the server is running on `http://127.0.0.1:3845/sse`.

Keep the Figma desktop app open whenever you want Claude to access Figma — the MCP server only runs while the app is running.

### Step 2 — Open your Claude Desktop config file

**Mac:**

```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

### Step 3 — Add the Figma MCP server config

Add this entry inside the `mcpServers` object:

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://127.0.0.1:3845/sse"
      ]
    }
  }
}
```

This uses `mcp-remote` as a bridge between Claude Desktop's stdio-based config and Figma's local SSE server.

Save the file.

### Step 4 — Restart Claude Desktop

Fully quit Claude Desktop (Cmd+Q on Mac, right-click the tray icon → Quit on Windows) and reopen.

### Step 5 — Verify Figma is connected

1. Make sure the Figma desktop app is open.
2. In Claude Desktop, click the tools icon at the bottom of the chat input.
3. You should see Figma listed with tools like `get_code`, `get_image`, and `get_variable_defs`.

Test it by selecting a frame in Figma, then in Claude:

```
I have a frame selected in Figma. Get the code for it and explain the structure.
```

Claude will pull the selected frame's data through the MCP server and respond.

---

## Option B — Community `figma-developer-mcp` (no Dev Mode required)

Use this if you're on a Starter plan or just want read-only access without running the Figma desktop app.

### Step 1 — Create a Figma personal access token

1. Sign in to [figma.com](https://figma.com).
2. Click your avatar → **Settings**.
3. Go to the **Security** tab.
4. Scroll to **Personal access tokens** → **Generate new token**.
5. Give it a name like `claude-mcp`.
6. Set the scopes — at minimum, **File content: Read-only**. Add **Dev resources** and **Variables** if you want richer data.
7. Copy the token immediately — Figma only shows it once.

### Step 2 — Open your Claude Desktop config file

**Mac:**

```bash
open ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows:**

```
%APPDATA%\Claude\claude_desktop_config.json
```

### Step 3 — Add the Figma MCP server config

Add this entry inside the `mcpServers` object:

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp", "--stdio"],
      "env": {
        "FIGMA_API_KEY": "your-token-from-step-1"
      }
    }
  }
}
```

Save the file.

### Step 4 — Restart Claude Desktop

Fully quit and reopen Claude Desktop.

### Step 5 — Verify Figma is connected

Click the tools icon in Claude. You should see Figma listed with tools like `get_figma_data` and `download_figma_images`.

Test it by grabbing a Figma frame URL (right-click a frame → **Copy/Paste as → Copy link**) and asking:

```
Pull the data from this Figma frame and summarize the design: <paste URL>
```

---

## Useful prompts to try

- "Look at the frame I have selected in Figma and generate React + Tailwind code for it."
- "Extract all color variables from this Figma file and give me a design tokens JSON."
- "Compare the spacing in this Figma frame to our design system — flag anything off-spec."
- "Get the dimensions and font properties of every text layer in the selected frame."
- "What components are used in this Figma file? List them with their variants."

## Troubleshooting

**Figma doesn't appear in the tools menu.**
Fully quit Claude Desktop (Cmd+Q, not just close window) and reopen. If you're using Option A, make sure the Figma desktop app is also running.

**"Connection refused" or "ECONNREFUSED 127.0.0.1:3845" (Option A).**
The Figma desktop app isn't running or the Dev Mode MCP toggle is off. Open Figma, go to **Preferences**, and confirm the toggle is on.

**"401 Unauthorized" (Option B).**
Your Personal Access Token is wrong, expired, or missing scopes. Regenerate it with **File content: Read-only** at minimum and update the config.

**Claude can't see the selected frame.**
Make sure a single frame is actually selected in Figma (not the whole page). For Option A, you may need to click into the frame in the Figma desktop app first.

**"Cannot find module" or `npx` errors.**
Run `node --version` and `npx --version`. If either fails, install Node.js. If they work, double-check the package name in `args`.

**Claude says it can't render Figma images.**
The MCP server returns image data but Claude's ability to render it depends on the tool's output format. Try asking Claude to "describe the image" or "save the image to a file" instead.

**Dev Mode MCP is missing from Figma Preferences.**
You need a Professional, Organization, or Enterprise Figma plan with Dev Mode. Check your seat assignment with whoever manages your Figma org.

**View the raw logs:**

Mac:

```bash
tail -f ~/Library/Logs/Claude/mcp*.log
```

Windows: `%APPDATA%\Claude\logs\`

## Security notes

- Don't commit `claude_desktop_config.json` to any repo — your Figma token (Option B) is in there.
- Use read-only scopes when possible. Avoid write scopes unless you genuinely want Claude to modify Figma files.
- Rotate the token on the same cadence as your other credentials.
- Revoke tokens you're no longer using from Figma Settings → Security.

## Which option should I use?

| If you... | Use |
| --- | --- |
| Have a Pro/Org/Enterprise plan and use the Figma desktop app | **Option A** — official Dev Mode MCP |
| Want code generation that matches Figma's official Dev Mode output | **Option A** |
| Are on a Starter plan or don't want to keep the desktop app open | **Option B** — community server |
| Want headless access (e.g. from a CI script or Claude Code on a server) | **Option B** |

## Next step

You can keep stacking MCP servers using the same pattern — token, config block, restart, verify. Head back to the [README](./README.md) for the full list of guides.