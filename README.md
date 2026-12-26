# Tab Unwrapper

A free Agent Skills pack by Nick Quick / [Co-Write with AI](https://articles.cowritewithai.com/).

Turn the tabs you meant to revisit and the bookmarks you forgot into something you can actually use. Tab Unwrapper identifies repeatable writing techniques, builds reusable skills, and separates concrete actions from items you can leave behind. It can close the tabs it has dealt with if you ask, and it saves a list of them first. It never deletes bookmarks.

## Install

From the directory in which you want to use the skill, or ask a terminal-capable AI agent to run:

```sh
npx skills add heynickquick/tab-unwrapper --skill tab-unwrapper
```

Choose your agent in the installer. By default this is a project-scoped install. For the included editorial example:

```sh
npx skills add heynickquick/tab-unwrapper --skill make-it-tangible
```

The installer requires Node.js/npm and network access. See [skills CLI](https://github.com/vercel-labs/skills) and [Agent Skills specification](https://agentskills.io/specification). Both files are plain Markdown and contain no executable scripts. Agents with Agent Skills support can also import or copy the relevant skill folder manually.

## Try it

**Your whole browser.** In Chrome, press Ctrl+Shift+D (Cmd+Shift+D on a Mac) to save every open tab in the window to a bookmark folder. Repeat for each window. Then tell your agent:

> Use Tab Unwrapper on my Chrome browser. Look through all of my saved bookmarks and any open tabs you can see. Skip anything private. Turn the strongest idea into a working skill, test it, and install it. Then close the tabs you've dealt with, if you can, and give me a list.

**One topic.** Give your agent 5 to 15 tabs, a bookmark folder, links, or excerpts and ask for the same thing.

The output is a Build / Do / Discard / Blocked decision table that shows whether each source was read in full, in part, or not at all, plus one or more portable SKILL.md files, and a sample test. Large collections are handled in batches, and your agent should tell you what it hasn't reviewed yet.

## Optional: help with pages that won't open

Some public pages come back empty or cut off when an AI agent reads them. Add a page reader and Tab Unwrapper will use it for a second try. There's nothing to change in the skill. It checks which reader you have. Pick one, or skip this section entirely.

| | WebClaw | Firecrawl | Neither |
|---|---|---|---|
| Where it runs | Your computer | Firecrawl's servers | Nothing to set up |
| Account or key needed | No | No, within daily limits | No |
| Good fit | You want page reading kept local | You don't want anything installed | You'll paste in the odd article |

**The easy way.** Tell your agent:

> Set up WebClaw for me so Tab Unwrapper can use it.

Or swap in Firecrawl.

**WebClaw, by hand.** Run this, and press Enter when it asks for an API key. It finds your AI apps and sets them up:

```sh
npx create-webclaw
```

**Firecrawl, by hand.** For Claude Code:

```sh
claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp
```

For Codex:

```sh
codex mcp add firecrawl --url https://mcp.firecrawl.dev/v2/mcp
```

In other apps that accept a remote MCP server, add `https://mcp.firecrawl.dev/v2/mcp`. In the Claude and ChatGPT apps, use the Firecrawl connector.

Restart your AI app afterward. See the [WebClaw](https://github.com/0xMassi/webclaw) and [Firecrawl](https://docs.firecrawl.dev/mcp-server) docs if you get stuck. Both are separate projects with their own terms and pricing.

A page reader won't open paywalled or members-only articles, and the skill tells your agent not to try. Open those yourself and paste in the text.

### What it can see

Reading your bookmarks requires an agent that can read files on your computer. Without that, export them from Chrome's Bookmark manager and share the file. Seeing or closing open tabs requires a browser connector, and some connectors only see tabs you share with them.

The skill tells your agent to skip email, banking, and account pages, and to stay out of your browsing history and saved passwords. It contains no code that uploads data, but your agent sends what it reads to its AI provider as usual.

The companion Make It Tangible skill is a working starting point for explaining abstract ideas. Ask your agent to use it on an actual paragraph. It suggests a concrete example, analogy, and visual explanation, including limitations; if the writing is already clear, it recommends no change.

No API keys or accounts are included. Your agent's existing authorization and model usage limits apply.

## Updating

Already installed it? Run the install command again to get the latest version.

**v1.2** adds full, partial, and unread labels for every source, plus optional WebClaw and Firecrawl support. Thanks to the reader who asked what happens when an article only opens partway.

