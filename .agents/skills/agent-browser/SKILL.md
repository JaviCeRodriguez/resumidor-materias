---
name: agent-browser
description: Browser automation CLI for AI agents. Use when the user needs to interact with websites, including navigating pages, filling forms, clicking buttons, taking screenshots, extracting data, testing web apps, or automating any browser task.
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
hidden: true
---

# agent-browser

Fast browser automation CLI for AI agents. Chrome/Chromium via CDP with accessibility-tree snapshots and compact element refs.

Install:

```bash
npm i -g agent-browser
agent-browser install
```

## Start here

This file is a discovery stub. Before running any `agent-browser` command, load the actual workflow content from the CLI:

```bash
agent-browser skills get core
agent-browser skills get core --full
```

The CLI serves skill content that matches the installed version.

## Specialized skills

```bash
agent-browser skills get electron
agent-browser skills get slack
agent-browser skills get dogfood
agent-browser skills get vercel-sandbox
agent-browser skills get agentcore
```

Run `agent-browser skills list` to see everything available on the installed version.
