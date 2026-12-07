# Stacks skill

Lets any AI agent search and save to your [Stacks](https://betterstacks.com) library: the links, articles, posts, videos, repos and notes you saved while browsing.

It's an [Agent Skill](https://agentskills.io) (`skills/stacks/SKILL.md`) that teaches the agent when to look in your Stacks, how to search it well, how to cite what you saved, and how to save new things. It works through the Stacks connector (`https://app.betterstacks.com/api/mcp`, sign-in with your Stacks account).

## Install

**Claude Code** (connector + skill in one step):

```
/plugin marketplace add BetterStacks/stacks-skill
/plugin install stacks@betterstacks
```

Then run `/mcp` and sign in to Stacks.

**Any agent that reads skills** (Claude Code, Codex, Cursor and others):

```
npx skills add BetterStacks/stacks-skill
```

and connect Stacks in that app: see [setup](skills/stacks/references/setup.md).

**Claude (web and desktop):** download [stacks-skill.zip](https://github.com/BetterStacks/stacks-skill/releases/latest/download/stacks-skill.zip), then Settings → Capabilities → Skills → Upload skill. Add the connector under Settings → Connectors (see [setup](skills/stacks/references/setup.md)).

## What it does

- "What was that screenshot-to-code tool I saved?" → searches your Stacks a few ways and answers with the save, its link and when you saved it.
- "Plan my Lisbon weekend from the places I saved" → pulls your saved places and builds the plan from them.
- "Save this and note it's for the pricing review" → saves it with your note.

## License

MIT
