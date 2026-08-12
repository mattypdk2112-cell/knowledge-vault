# Knowledge Vault

A Claude skill that turns anything you feed it into a filed, permanent note in your Notion knowledge bank. Calls, podcasts, articles, PDFs, book notes, a voice ramble. One idea per note, routed to one home, deduped against what you already saved.

Notes are where information goes to die. Everyone has a folder full of highlights they will never reopen. This is the opposite: every entry has to survive a test before it gets written, and every entry ends with what to actually do about it.

## What it does

For every input you get two things:

**A digest in chat**, so you get the value without opening Notion:
- a 2 to 4 sentence summary
- the highest-signal points, tight, no filler
- verbatim lines worth rereading, quoted exactly
- what to actually do about it

**Filed entries in Notion**, each routed to its one correct page, written in a consistent house style, and checked against what is already there so you never end up with four versions of the same idea.

## The rules it enforces

- **Signal, not transcripts.** Most of a one-hour call is small talk. It looks for the 5 to 15 ideas worth keeping and drops the rest.
- **Search before filing.** It reads the target page before it writes to it. If the concept is already there it extends it or skips it, never duplicates.
- **One concept, one home.** Relevant in two places means file once and cross-link, not write twice.
- **Every entry ends with an instruction.** If it cannot write one, the idea probably was not worth filing.
- **Skeptic pass.** Hype and grey-hat claims get flagged as unverified or dropped. Your bank stays trustworthy.

## Install

Drop the folder into your skills directory:

```
~/.claude/skills/knowledge-vault/
```

Claude Code and Claude Desktop both pick it up from there. Then:

1. Connect the **Notion MCP** so it can read and write your pages.
2. Open `references/vault-map.md` and fill in your page IDs. Fastest way is to ask Claude: *"search my Notion for my knowledge bank and fill in references/vault-map.md."*

That is it. Say *"vault this"* and paste something.

## Optional

A transcript MCP (Fathom, Granola, Fireflies, Otter) lets it pull meeting transcripts directly instead of you pasting them.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The skill. Eight steps, ingest to learning loop. |
| `references/house-style.md` | The exact entry format, with good and bad examples. |
| `references/vault-map.md` | Your topic tree and page IDs. Fill this in first. |

## Licence

MIT. Take it, change it, ship it.

---

Built by [Matt Pham](https://instagram.com/mattphxm) at Converter Studios, where it runs against a vault of 7,685 notes.
