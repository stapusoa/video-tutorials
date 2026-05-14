# Claude Setup Guides

A collection of step-by-step guides for getting set up with Claude tools and MCP (Model Context Protocol) servers. These docs are the written companions to a series of video walkthroughs — use whichever format works best for you.

## What this repo is for

This repo lives alongside a set of video tutorials. Each video has a matching written guide here that you can:

- Follow along with while watching
- Reference later when you've forgotten a step
- Copy and paste commands from (much easier than pausing a video)
- Skim if you don't have time to watch the full video

If you spot anything out of date or unclear, open an issue or a PR.

## Guides

| Guide | What it covers |
| --- | --- |
| [Claude Desktop Setup](./claude-desktop-setup.md) | Install Claude Desktop, sign in, and verify it's working |
| [Claude Code Setup](./claude-code-setup.md) | Install the Claude Code CLI and run your first session |
| [Domo MCP Server Setup](./domo-mcp-server-setup.md) | Connect Claude to Domo so it can query your data |
| [Jira MCP Server Setup](./jira-mcp-server-setup.md) | Connect Claude to Jira so it can search tickets, update issues, and pull project context |
| [Figma MCP Server Setup](./figma-mcp-server-setup.md) | Connect Claude to Figma so it can read frames, extract design tokens, and generate code from designs |

More guides will be added as we adopt additional tools. If there's something you'd like a guide for, let me know.

## Recommended order

If you're starting from scratch, work through them in this order:

1. **Claude Desktop** — get the base app running first
2. **Claude Code** — install the CLI alongside Desktop
3. **Domo MCP Server** — add your first MCP integration
4. **Jira MCP Server** — add a second so you get a feel for how MCP configuration works in general
5. **Figma MCP Server** — add a third if you work with designs

Once you've done two MCP servers, adding more will feel routine.

## Quick glossary

A few terms that come up in every guide:

- **Claude Desktop** — the macOS/Windows desktop app for chatting with Claude
- **Claude Code** — Anthropic's command-line tool for agentic coding tasks
- **MCP (Model Context Protocol)** — an open standard for connecting Claude to outside tools and data sources (Domo, Jira, Slack, etc.)
- **MCP server** — a small program that exposes a specific tool or data source to Claude through MCP

## Getting help

- Check the **Troubleshooting** section at the bottom of each guide first — most issues are covered there.
- Ping me on Slack or open an issue here if you're still stuck.
- For Anthropic-specific questions (billing, account access, etc.), see [docs.claude.com](https://docs.claude.com).