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

The output is a Build / Do / Discard / Blocked decision table, one or more portable SKILL.md files, and a sample test. Large collections are handled in batches, and your agent should tell you what it hasn't reviewed yet.

### What it can see

Reading your bookmarks requires an agent that can read files on your computer. Without that, export them from Chrome's Bookmark manager and share the file. Seeing or closing open tabs requires a browser connector, and some connectors only see tabs you share with them.

The skill tells your agent to skip email, banking, and account pages, and to stay out of your browsing history and saved passwords. It contains no code that uploads data, but your agent sends what it reads to its AI provider as usual.

The companion Make It Tangible skill is a working starting point for explaining abstract ideas. Ask your agent to use it on an actual paragraph. It suggests a concrete example, analogy, and visual explanation, including limitations; if the writing is already clear, it recommends no change.

No API keys or accounts are included. Your agent's existing authorization and model usage limits apply.

