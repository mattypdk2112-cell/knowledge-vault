# Vault Map

This file tells the skill **where your vault lives** and **what topics it has**.

It works out of the box. You do not have to edit it before your first run. Change it when you want your own topics, or when you want to file into Notion instead of markdown.

---

## Mode

```
MODE: markdown
VAULT PATH: (not set yet)
```

- `MODE: markdown` files entries as `.md` files on disk. No setup, no accounts, works immediately.
- `MODE: notion` files entries into Notion pages. Requires the Notion MCP connected and page IDs filled in below.

**On the first run**, the skill asks where you want the vault folder, creates it, and writes the path into `VAULT PATH:` above. After that it never asks again.

**Application label:** `**Apply:**`
<!-- Change this if you want a different label on the closing line of each entry.
     A common split is two labels, one for work and one for personal, e.g.
     `**For work:**` and `**For me:**`. Whatever you set here, house-style.md follows. -->

**Staging target:** `staging.md`
<!-- Where "stage it, don't file yet" entries go. A filename in markdown mode,
     a page ID in Notion mode. -->

---

## The structure

Each topic is one file. Subtopics are `##` sections inside it, which keeps the vault small enough to actually read.

Replace this with your own topics whenever you like. Five or six top-level topics is the sweet spot: few enough that routing is obvious, many enough that no file becomes a junk drawer.

| Topic | File | What lives here |
|---|---|---|
| Work | `work.md` | Offers and pricing, sales and outreach, content and marketing, delivery, client comms |
| Systems & Automation | `systems.md` | SOPs, workflows, process design, the tools that run them |
| AI & Tooling | `ai-tooling.md` | Model behaviour, agent architecture, prompting, automation tools and their gotchas |
| Frameworks & Mental Models | `frameworks.md` | Reusable models: market selection, rarity stacking, decision rules |
| Health & Performance | `health.md` | Training, recovery, focus, nutrition |
| Mindset | `mindset.md` | Decisions, identity, resistance, habits, the inner game |
| Personal | `personal.md` | Finance, books, anything that does not fit above |

---

## Notion mode

Only fill this in if you want entries in Notion instead of files. Set `MODE: notion` above, connect the Notion MCP, then paste your page IDs.

**How to get a page ID:** open the page in Notion, hit Share, Copy link. The ID is the 32-character string at the end of the URL, with or without dashes:

```
https://www.notion.so/My-Page-1a2b3c4d5e6f7890abcd1234ef567890
                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ this part
```

Or just ask Claude: *"search my Notion for my knowledge bank and fill in references/vault-map.md."* With the Notion MCP connected it will find the pages and write this file for you.

**Knowledge bank (root):** `PASTE_ROOT_PAGE_ID`
**Staging page:** `PASTE_STAGING_PAGE_ID`

| Topic | Page ID |
|---|---|
| Work | `PASTE_PAGE_ID` |
| Systems & Automation | `PASTE_PAGE_ID` |
| AI & Tooling | `PASTE_PAGE_ID` |
| Frameworks & Mental Models | `PASTE_PAGE_ID` |
| Health & Performance | `PASTE_PAGE_ID` |
| Mindset | `PASTE_PAGE_ID` |
| Personal | `PASTE_PAGE_ID` |

---

## Routing notes

Keep a running list here of the close calls you have already settled, so the next run is consistent instead of re-deciding. Two examples of the kind of note that earns its place:

- **Technique vs the principle it serves.** How to build the thing (architecture, token cost, prompt design) goes to AI & Tooling. The principle it serves (retention, packaging) goes to Work. When one idea is genuinely both, file the primary and cross-link from the other.
- **Mindset vs Frameworks.** A named, reusable business model goes to Frameworks & Mental Models. An identity, decision or resistance idea goes to Mindset.

### Already filed, link don't duplicate

As the vault fills up, list the concepts that live somewhere non-obvious here, so the skill cross-links to them instead of writing a second copy:

- `Concept name` lives in `Topic > Section`.
