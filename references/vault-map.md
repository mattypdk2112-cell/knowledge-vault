# Vault Map

**Fill this in once, before you use the skill for the first time.** It maps every topic to its Notion page ID so the skill routes instantly instead of searching your workspace on every run.

## How to get a page ID

Open the page in Notion, hit Share, Copy link. The ID is the 32-character string at the end of the URL, with or without dashes:

```
https://www.notion.so/My-Page-1a2b3c4d5e6f7890abcd1234ef567890
                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ this part
```

Or just ask Claude: *"search my Notion for my knowledge bank and fill in references/vault-map.md."* With the Notion MCP connected it will find the pages and write this file for you.

---

**Knowledge bank (root):** `PASTE_ROOT_PAGE_ID`
**Staging page** (where "stage it, don't file yet" goes): `PASTE_STAGING_PAGE_ID`

**Application label:** `**Apply:**`
<!-- Change this if you want a different label on the closing line of each entry.
     A common split is two labels, one for work and one for personal, e.g.
     `**For work:**` and `**For me:**`. Whatever you set here, house-style.md follows. -->

---

## The structure

Replace this whole section with your own topics. What follows is a worked example, not a prescription. Five or six top-level topics with a handful of subtopics each is the sweet spot: few enough that routing is obvious, many enough that no page becomes a junk drawer.

## Work `PASTE_PAGE_ID`
| Subtopic | Page ID | What lives here |
|---|---|---|
| Offers & Pricing | `PASTE_PAGE_ID` | Offer design, pricing, packaging, guarantees |
| Sales & Outreach | `PASTE_PAGE_ID` | Lead gen, outreach, referrals, closing |
| Content & Marketing | `PASTE_PAGE_ID` | Hooks, retention, scripting, packaging, demand gen |
| Delivery | `PASTE_PAGE_ID` | Onboarding, fulfilment, client comms |
| Systems & Automation | `PASTE_PAGE_ID` | SOPs, workflows, process design |
| Frameworks & Mental Models | `PASTE_PAGE_ID` | Reusable models: market selection, rarity stacking, etc |

## AI & Tooling `PASTE_PAGE_ID`
| Subtopic | Page ID | What lives here |
|---|---|---|
| Claude & Claude Code | `PASTE_PAGE_ID` | Model behaviour, agent architecture, token economics |
| Automation tools | `PASTE_PAGE_ID` | n8n, Zapier, Make, nodes and gotchas |
| Prompting | `PASTE_PAGE_ID` | Prompt anatomy, constraints, context windows |

## Health & Performance `PASTE_PAGE_ID`
Training, recovery, focus, nutrition.

## Productivity & Mindset `PASTE_PAGE_ID`
Decisions, identity, resistance, habits, the inner game.

## Personal `PASTE_PAGE_ID`
Finance, books, anything that does not fit a work topic.

---

## Routing notes

Keep a running list here of the close calls you have already settled, so the next run is consistent instead of re-deciding. Two examples of the kind of note that earns its place:

- **Technique vs the principle it serves.** How to build the thing (architecture, token cost, prompt design) goes to AI & Tooling. The principle it serves (retention, packaging) goes to Content & Marketing. When one idea is genuinely both, file the primary and cross-link from the other.
- **Mindset vs Frameworks.** A named, reusable business model goes to Frameworks & Mental Models. An identity, decision or resistance idea goes to Productivity & Mindset.

### Already filed, link don't duplicate

As the bank fills up, list the concepts that live somewhere non-obvious here, so the skill cross-links to them instead of writing a second copy:

- `Concept name` lives in `Topic > Subtopic`.
