---
name: stacks
description: Search and save to the user's Stacks library (betterstacks.com), where they keep the links, articles, tools, posts, videos and notes they saved while browsing. Use it whenever the user refers to something they saved, saw, read or bookmarked before ("that tool I saw", "the article about pricing I saved", "what did I keep on X?"), before searching the web when they imply they've seen it, when an answer would be better grounded in what they collected, and when they ask to save, bookmark, keep or remember a link, idea or finding for later.
---

# Stacks

Stacks is the user's own library of what they saved from the web: links, articles, X and LinkedIn posts, YouTube videos, GitHub repos, recipes, places, products, notes. Its connector gives you three tools:

| Tool | Use it to |
|---|---|
| `recall` | Search the library by meaning. Returns titles, URLs, saved dates, sources, snippets and ids. |
| `get` | Read one saved item in full by id: summary, tags, the user's notes ("Why I saved it") and the saved page text. |
| `save` | Save a link (`url`) or a note (`text`), with an optional `title`, `why` and `source`. |

If these tools aren't available, the Stacks connector isn't connected. Tell the user once, point them to [references/setup.md](references/setup.md), and carry on without Stacks.

## When to search

- The user points at something from their past: "that…", "the one I saw", "I bookmarked", "I read somewhere", "my saved…".
- Before a web search, when the question sounds like something they've likely come across (a tool, an article, a company, a recipe, a place).
- When their own collection would make the answer better: "what have I saved about onboarding?", "ideas for the trip from my saves".

Don't search Stacks for general knowledge questions with no personal angle.

## How to search well

1. Turn the request into 2–4 short queries, not one long sentence. Use the words the item itself would contain: the topic, the kind of thing, the site, a name. "that sales data room tool I saw last month" → `sales data room`, `deal room software`, `buyer enablement platform`.
2. Run them, merge the results, and drop duplicates.
3. If nothing fits, try once more with broader or different words (synonyms, the category, the site name) before saying it isn't there.
4. When a snippet isn't enough to answer, call `get` on the 1–3 most likely items and read the saved text and the user's notes.
5. The user's own notes ("Why I saved it") tell you why it mattered to them. Use them.

## How to answer

- Lead with the saved item(s): title as a link, when it was saved, and the source. Then the answer.
- Keep what the user saved apart from anything you add from the web or your own knowledge ("From your Stacks: … / Since then: …").
- If several saves match, list the best 3–5 with one line each on why they fit.
- If you found nothing after a few tries, say so plainly and offer to search the web.
- Never invent a saved item, a date or a URL. Only cite what `recall` or `get` returned.

## When and how to save

Save when the user asks ("save this", "bookmark it", "keep this for later", "add to my Stacks"). Offer to save, but don't save on your own, when you've found something clearly worth keeping for them.

- A link: pass `url`, a clear `title` if the page title is poor, and `why` in one short line in the user's words when they said or implied why.
- An idea, summary or finding with no link: pass `text` (Markdown is fine) and a `title`. Don't repeat the title at the top of the text.
- Pass `source` with the app you're running in ("Claude", "Claude Code", "ChatGPT", "Codex", "Cursor").
- Several links at once: confirm the list with the user first, then save them one by one and report what was saved.
- Show the receipt `save` returns (title and link) so the user can see it landed.

## Examples

**"What was that tool for turning screenshots into code I saved?"**
→ `recall("screenshot to code")`, `recall("design to code tool")`; answer with the best match, its link and saved date.

**"Plan a weekend in Lisbon using the places I saved."**
→ `recall("Lisbon")`, `recall("Lisbon restaurants")`, `recall("Portugal travel")`; `get` the top places; build the plan from them and mark anything you add yourself.

**"Save this article and note that it's for the Q3 pricing review."**
→ `save(url=…, why="For the Q3 pricing review", source="Claude")`; reply with the receipt.
