# Knowledge Vault

A Claude skill that turns anything you feed it into a filed, permanent note. Calls, podcasts, articles, PDFs, book notes, a voice ramble. One idea per note, routed to one home, deduped against what you already saved.

Notes are where information goes to die. Everyone has a folder full of highlights they will never reopen. This is the opposite: every entry has to survive a test before it gets written, and every entry ends with what to actually do about it.

Files into **local markdown files** by default. No accounts, no setup. Point it at Notion instead if you prefer.

## What it does

For every input you get two things:

**A digest in chat**, so you get the value without opening anything:
- a 2 to 4 sentence summary
- the highest-signal points, tight, no filler
- verbatim lines worth rereading, quoted exactly
- what to actually do about it

**Filed entries in your vault**, each routed to its one correct home, written in a consistent house style, and checked against what is already there so you never end up with four versions of the same idea.

## The rules it enforces

- **Signal, not transcripts.** Most of a one-hour call is small talk. It looks for the 5 to 15 ideas worth keeping and drops the rest.
- **Read before filing.** It reads the target before it writes to it. If the concept is already there it extends it or skips it, never duplicates.
- **One concept, one home.** Relevant in two places means file once and cross-link, not write twice.
- **Every entry ends with an instruction.** If it cannot write one, the idea probably was not worth filing.
- **Skeptic pass.** Hype and grey-hat claims get flagged as unverified or dropped. Your vault stays trustworthy.

## Install

### Claude Code

Clone it into your personal skills folder. These go in your **terminal**, not your browser.

**macOS / Linux**
```bash
git clone https://github.com/mattypdk2112-cell/knowledge-vault ~/.claude/skills/knowledge-vault
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/mattypdk2112-cell/knowledge-vault "$env:USERPROFILE\.claude\skills\knowledge-vault"
```

Claude Code picks it up straight away, no restart needed. That is the whole install.

### Claude Desktop / claude.ai

Desktop does **not** read `~/.claude/skills/`. Download this repo as a ZIP (green **Code** button, **Download ZIP**), then in the Desktop sidebar go to **Customize > Skills** and upload it. Same on claude.ai under skills settings.

One caveat: in Desktop and claude.ai, Claude has no access to your filesystem, so markdown mode has nothing to write to. There, connect the **Notion** connector and use Notion mode (below). Markdown mode is for Claude Code.

## First run

Say **"vault this"** and paste something. Anything: a transcript, an article, notes from a book.

The first time, it asks where you want your vault folder. Give it a path (a new folder, or your existing Obsidian vault) and it remembers. Everything after that is just "vault this".

Try it on `references/sample-input.md` in this repo if you want to see the shape of the output before you feed it anything real.

## Using Notion instead

1. Connect the **Notion MCP** so it can read and write your pages.
2. Open `references/vault-map.md`, set `MODE: notion`, and fill in your page IDs. Fastest way is to ask Claude: *"search my Notion for my knowledge bank and fill in references/vault-map.md."*

The dedupe rule needs the read step, so Notion mode without the MCP connected will not work. The skill will offer to fall back to markdown rather than fail.

## Optional

A transcript MCP (Fathom, Granola, Fireflies, Otter) lets it pull meeting transcripts directly instead of you pasting them.

## Files

| File | What it is |
|---|---|
| `SKILL.md` | The skill. Eight steps, ingest to learning loop. |
| `references/house-style.md` | The exact entry format, with good and bad examples. |
| `references/vault-map.md` | Where your vault lives and what topics it has. Works as-is. |
| `references/sample-input.md` | A short transcript to test it on. |

## Licence

MIT. Take it, change it, ship it.

---

Built by [Matt Pham](https://instagram.com/mattphxm) at Converter Studios, where it runs against a vault of 7,685 notes.
