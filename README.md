# Tab Unwrapper

A free Agent Skills pack by Nick Quick / [Co-Write with AI](https://articles.cowritewithai.com/).

Turn the tabs you meant to revisit and the bookmarks you forgot into something you can actually use. Tab Unwrapper identifies repeatable writing techniques, builds reusable skills, and separates concrete actions from items you can leave behind. It never closes tabs or deletes bookmarks.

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

Ask your agent: "Use Tab Unwrapper on these selected tabs or bookmarks. Turn the most useful recurring writing technique into a reusable skill and test it."

If the agent has an authorized browser connector, it can review the tabs you explicitly select. Otherwise paste links, export a bookmark folder, or share excerpts. No browser extension, browser history access, or data upload is built into this pack. A link alone does not prove a page is accessible.

Start with 5–15 items. The output is a Build / Do / Discard / Blocked decision table, one or more portable SKILL.md files, and a sample test. Your agent should not change your drafts, close tabs, publish, or install additional tools without your permission.

The companion Make It Tangible skill is a working starting point for explaining abstract ideas. Ask your agent to use it on an actual paragraph. It suggests a concrete example, analogy, and visual explanation, including limitations; if the writing is already clear, it recommends no change.

Inspired by [Stiles Dichter's doomscroll-agent](https://github.com/stidic/doomscroll-agent), which converts saved reels into skills. This is an independently authored writing-focused workflow.

No API keys or accounts are included. Your agent's existing authorization and model usage limits apply.

