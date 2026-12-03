# Peterdraw Framer plugins for Claude Code 

Plugins by Peterdraw Studio for building agent-ready Framer templates with Claude Code.

| Plugin | What it does |
| --- | --- |
| `figma-to-framer-template` | Two skills. `figma-to-framer-template` builds a full Framer template from a Figma design (styles, components, pages per breakpoint, then hand off). `figma-to-framer-component` builds a standalone interactive component from a Figma frame and its annotations (dummy slides in Figma, responsive variants, controls, demo page). |
| `framer-agent-template` | Turns an existing Framer template into an official Framer Agent Template: audit, componentize, build the Design System page and the design-system skill, then test. |

## Requirements

- Claude Code installed and signed in.
- The Framer MCP connector (and the Figma MCP connector for `figma-to-framer-template`) added to Claude Code.

## Install

In your terminal:

```bash
claude plugin marketplace add peterdraw/peterdraw-agent
claude plugin install figma-to-framer-template@peterdraw-agent
claude plugin install framer-agent-template@peterdraw-agent
```

Or inside a Claude Code session:

```
/plugin marketplace add peterdraw/peterdraw-agent
/plugin install figma-to-framer-template@peterdraw-agent
/plugin install framer-agent-template@peterdraw-agent
```

## Use

Start a session and ask in plain words, for example "build the Kaayu site in Framer from this Figma file: <link>", or "build this showcase component in Framer, the animation notes are in the Figma frame: <link>". You can also call a skill directly:

```
/figma-to-framer-template:figma-to-framer-template
/figma-to-framer-template:figma-to-framer-component
/framer-agent-template:framer-agent-template
```

## Update

Turn on auto-update once (recommended): in Claude Code run `/plugin`, open **Marketplaces**, select `peterdraw-agent`, then **Enable auto-update**. New versions then arrive in the background.

Manual update, inside a session:

```
/plugin marketplace update peterdraw-agent
```

or in the terminal:

```bash
claude plugin update figma-to-framer-template@peterdraw-agent
claude plugin update framer-agent-template@peterdraw-agent
```

Then restart Claude Code, or run `/reload-plugins` in a session.

## Repository layout

```
.claude-plugin/marketplace.json        marketplace catalog
plugins/<plugin>/.claude-plugin/plugin.json
plugins/<plugin>/skills/<skill>/SKILL.md
```

When a skill changes, bump `version` in that plugin's `plugin.json` (only there, not in `marketplace.json`), then push. Users only receive commits after the version changes.
