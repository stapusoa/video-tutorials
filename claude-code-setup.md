# Claude Code Setup

This guide gets the Claude Code CLI installed and running. Claude Code is Anthropic's command-line tool for agentic coding tasks — running Claude inside a terminal that can read your files, run commands, and edit code.

**Video walkthrough:** [link to YouTube video]

## What you'll need

- A Mac, Linux machine, or Windows with WSL
- A terminal you're comfortable using (Terminal, iTerm, Warp, Windows Terminal — any of them work)
- Node.js 18 or newer installed — check with `node --version`
- A Claude account with access to Claude Code (most paid plans include it)

If you don't have Node.js yet:

- **Mac:** `brew install node` (requires [Homebrew](https://brew.sh))
- **Windows/Linux:** Download from [nodejs.org](https://nodejs.org) or use a version manager like [nvm](https://github.com/nvm-sh/nvm)

## Step 1 — Install Claude Code

Open a terminal and run:

```bash
npm install -g @anthropic-ai/claude-code
```

This installs the `claude` command globally. If you get a permission error, either prefix with `sudo` (not ideal) or use a Node version manager so global installs don't need root.

Verify the install:

```bash
claude --version
```

You should see a version number printed.

## Step 2 — Authenticate

From any terminal, run:

```bash
claude
```

On first run, Claude Code will prompt you to authenticate. It'll open a browser window — sign in with the same work email you used for Claude Desktop. The browser hands a token back to the CLI, and you'll see Claude Code ready in your terminal.

## Step 3 — Run your first session

Navigate to any project folder and start Claude Code:

```bash
cd ~/projects/some-repo
claude
```

Try a simple prompt like:

```
What files are in this project? Give me a one-paragraph summary of what this codebase does.
```

Claude will list files, read a few, and respond. You're up and running.

## Step 4 — Useful commands to know

Inside a Claude Code session, type any of these:

| Command | What it does |
| --- | --- |
| `/help` | Lists all available commands |
| `/clear` | Clears the current conversation context |
| `/exit` | Exits Claude Code |
| `/model` | Switches between Claude models (Sonnet, Opus, Haiku) |
| `/mcp` | Manages MCP servers from inside Claude Code |

You can also start Claude Code with a one-shot prompt:

```bash
claude "explain the architecture of this repo"
```

## Step 5 — Recommended settings

A few things worth setting up early:

**Add to your shell config** (`~/.zshrc`, `~/.bashrc`, etc.):

```bash
alias cc="claude"
```

So you can just type `cc` instead of `claude`.

**Configure your editor** — Claude Code integrates with VS Code, Cursor, and JetBrains IDEs. Inside any of these, the relevant extension lets Claude Code see your current file and selection. Install the extension from the IDE's marketplace.

## Troubleshooting

**`command not found: claude`**
Your global npm bin folder probably isn't on your PATH. Run `npm config get prefix` to find it, then add the resulting path's `bin` folder to your shell PATH.

**Authentication keeps prompting on every run.**
Make sure your home directory is writable — Claude Code stores its auth token in `~/.claude/`. If that folder can't be written, the token won't persist.

**Install fails with `EACCES` permission errors.**
This is almost always a sign you should be using a Node version manager rather than the system Node. Install [nvm](https://github.com/nvm-sh/nvm) and reinstall Node with it.

**Claude Code doesn't see my MCP servers.**
Claude Code and Claude Desktop read separate config files by default. For Claude Code, run `claude` then `/mcp` to manage MCP servers from inside the session, or edit `~/.claude/settings.json`.

## Next step

Once Claude Code is running, you're ready to connect it to your data. Head to [Domo MCP Server Setup](./domo-mcp-server-setup.md) or [Jira MCP Server Setup](./jira-mcp-server-setup.md).