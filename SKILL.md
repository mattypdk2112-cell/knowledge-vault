---
name: knowledge-vault
description: "Knowledge Vault ingester. Turns ANY input (call/podcast transcript, YouTube video, article, PDF, book notes, thread, meeting recording, voice ramble) into a tight, reusable knowledge entry and files it into your vault under the right topic, as local markdown files or in Notion. For every input it produces four layers: a short summary, the highest-signal points, verbatim lines worth rereading, and an action-oriented 'apply this' takeaway. Enforces one rule set (one home per concept, read before filing, link don't duplicate, signal not transcript). Use when the user wants to: summarise something, pull the key points, keep the best lines, learn from a transcript/video/article, file something away, remember this, build their second brain. Triggers: vault this, file this, add to my knowledge bank, knowledge bank, second brain, summarise this, summarize this, key points, what should I remember, what should I keep, distil this, distill this, save this insight, process this transcript, process this video, learn from this, what's the signal here, break this down for my notes, put this in Notion, knowledge vault."
license: MIT
---

# Knowledge Vault

Turns anything the user feeds it into a permanent, reusable entry in their **vault**. Not a summary that gets lost in a chat, a filed asset that compounds.

**Philosophy:** the vault is for signal, not transcripts. A good entry is one they can reread in 20 seconds in two years and still act on. If it does not change what they think or do, it does not get filed. One concept, one home, forever.

---

## Step 0: Pick the target (do this first, every run)

The vault is either **markdown files on disk** or **Notion pages**. Read `references/vault-map.md` to find out which.

- **Markdown mode (the default).** No setup. The vault is a folder of `.md` files, one per topic. If `references/vault-map.md` still says `MODE: markdown`, you are in markdown mode. Needs file tools, so this is the Claude Code path.
- **Notion mode.** If `references/vault-map.md` says `MODE: notion`. Requires the Notion MCP connected.

**If you have no file tools available** (Claude Desktop, claude.ai), markdown mode cannot write anything. Say so once, and either use Notion mode if the connector is there, or give the user the digest in chat and the entries as copy-pasteable markdown. Never silently skip the filing step.

**First run in markdown mode:** if the vault folder does not exist yet, ask the user where it should go (offer `./vault/` in the current project, or a path they name, e.g. their Obsidian folder), create it with one `.md` file per top-level topic from the map, and write the chosen path into `references/vault-map.md` so later runs skip this question. Then carry on.

Everything below is identical in both modes. The only difference is whether "read the page" means reading a file or calling `notion-fetch`, and whether "write" means editing a file or calling `notion-update-page`.

Before writing anything, read `references/house-style.md` and `references/vault-map.md`.

---

## What it produces

For every input, two surfaces:

1. **A chat digest** the user reads immediately, with four layers:
   - **Summary**, 2 to 4 sentences. What this is and why it matters.
   - **Signal points**, the highest-value ideas as tight bullets. No filler.
   - **Verbatim keepers**, the exact lines worth rereading word for word, quoted.
   - **Apply**, action-oriented. What they should do differently. Not "this is interesting", but "do X".

2. **Filed entries in the vault**, each routed to its one correct home, in house style, deduped against what is already there.

---

## Workflow

1. **Pick the target** (Step 0).
2. **Ingest** the input (Step 1).
3. **Read it fully**, multi-pass for anything long. Do not skim (Step 2).
4. **Extract** the four layers per distinct idea (Step 3).
5. **Route** each idea to its one home using `references/vault-map.md` (Step 4).
6. **Read before filing**, the non-negotiable rule. Dedupe. Link, don't rewrite (Step 5).
7. **File** in house style (Step 6).
8. **Report** what was filed, extended, skipped, flagged (Step 7).
9. **Learning loop**, refine routing and the map over time (Step 8).

---

## Step 1: Ingest

**Accepted:** pasted text, uploaded `.txt/.md/.srt/.vtt/.docx/.pdf`, a meeting recording, an article URL, a YouTube transcript, a voice ramble, or a file already in the conversation.

- **Meeting recordings:** if a transcript MCP is connected (Fathom, Granola, Fireflies, Otter), pull the transcript directly with it. Never guess content, always pull it.
- **Article URLs:** use WebFetch to read the full page before extracting.
- **YouTube:** do not try to scrape the video. Ask the user to paste the transcript (the "Show transcript" panel under any video, or a browser extension). If the video's value is visual (slides, demos, screen-shares), say that the transcript alone may miss it.
- **Pasted/uploaded:** use as-is.

If the input is a link to something that cannot be fetched, say so and give the fastest way to get the text in.

---

## Step 2: Read fully

Read the whole thing. For anything over ~15 minutes of runtime or ~5,000 words, run a structured multi-pass:
- Pass 1: the load-bearing ideas, frameworks, and decisions.
- Pass 2: standalone quotable lines that pass 1 walked past.
- Pass 3: numbers, names, sources, and the "apply this" angle.

A transcript is mostly noise. Most of a one-hour call is small talk, repetition, and tangents. The job is to find the 5 to 15 ideas worth keeping and ignore the rest. Do not file a recap of the whole thing.

---

## Step 3: Extract the four layers

For each **distinct idea** worth keeping, produce:

- **Summary line:** one tight sentence stating the idea.
- **Signal:** the mechanism or detail that makes it real. Keep numbers, names, dollar figures, and sources. Specific beats vague every time.
- **Verbatim keeper (optional):** if a line is sharp enough to reread word for word, quote it exactly. This becomes the `>` blockquote in the entry. Only the genuinely good ones.
- **Apply:** what the user does with it. Tie it to their actual work, projects or life, using whatever context you have about them. Make it an instruction, not an observation.

**What counts as a distinct idea worth keeping** (file it):
- A named framework, mental model, or principle.
- A concrete, replicable technique or workflow (with the steps).
- A contrarian take that contradicts what most people believe.
- A specific number, result, or case study with its source.
- A decision rule ("only do X if Y").

**What does NOT get filed** (drop it):
- Small talk, scheduling, who's-on-the-call, banter.
- Vague agreement or motivation with no mechanism.
- A point already filed better elsewhere in the vault (link to it instead).
- Anything the user already obviously knows.

**Skeptic pass.** If a claim is dubious, unverified, or sounds like hype ("this will 10x overnight", grey-hat growth hacks, manipulation tactics), do not enshrine it as fact. File it with a clear `*Claim, unverified.*` flag and the defensive takeaway, or drop it. The vault is their source of truth, do not poison it.

---

## Step 4: Route

Open `references/vault-map.md`. It maps every topic and subtopic to its home: a markdown file path, or a Notion page ID.

Route each idea to the **one** home where it most belongs. If it's relevant in two places, pick the primary home and add a cross-link from the other ("see X"), never write it twice. When unsure between two homes, prefer the more specific one.

If the vault structure has changed since the map was written, re-read the vault (list the folder, or re-fetch the Notion root page) and update the map (Step 8).

---

## Step 5: Read before filing (the one rule)

**This step is mandatory. Never write to a target without reading it first.**

For each target:
1. **Read it.** Markdown mode: `Read` the target `.md` file. Notion mode: `notion-fetch` with the page ID from the map.
2. **Scan for the concept already existing.** Check headings and content. The vault dedupes on meaning, not exact wording.
3. **Decide:**
   - **Not there** → add a new entry.
   - **Already there, your version adds nothing** → skip it, note it as a duplicate in the report.
   - **Already there but your version adds a new angle, number, or source** → extend the existing entry, don't create a second one.
   - **Belongs better on another page that already has it** → add a one-line cross-link instead of duplicating.

This is what keeps the vault a single source of truth. It is the whole point.

If the target file does not exist yet, that counts as "read it, it was empty". Create it with an `# H1` title matching the topic, then add the entry.

---

## Step 6: File

Write each entry in the exact house style from `references/house-style.md`. The shape:

```
## Concept name
*Source: where it came from. Filed DD Mon YYYY.*
Tight prose or bullets carrying the mechanism. Keep numbers and names.
> The verbatim keeper, if there is one.
**Apply:** the action-oriented application. What they do with it.
```

Rules:
- H2 (`##`) heading per concept. Short, searchable, no emoji.
- Source tag in italics directly under, always. Include the date filed (today's date).
- Keep it tight. If it runs long, it's a transcript, not an entry. Cut.
- Use `> blockquote` only for genuine verbatim keepers.
- Every entry ends with an application line. Set your own label in the vault map config if you want something other than `**Apply:**` (people commonly split work and personal, e.g. `**For work:**` / `**For me:**`).
- Cross-link related entries inline ("Pairs with X", "Ties to Y", "see Z in [topic]").
- No em dashes anywhere. No emoji in entries. No hashtags.

**How to write:**
- **Markdown mode:** append to the end of the target `.md` file using `Edit`. Never overwrite existing content. Keep a blank line between entries.
- **Notion mode:** use `notion-update-page` to append. Append, never overwrite.

**Staging option:** if the user says "stage it" or "don't file yet", drop the entries into the staging target named in the vault map instead of the live topic homes, for them to triage later.

---

## Step 7: Report

After filing, give a tight report:
- **Filed:** each new entry, and where it went (file path or Notion link).
- **Extended:** existing entries you added to.
- **Skipped as duplicate:** what was already there (so they trust the dedupe).
- **Flagged:** any dubious claims you marked or dropped, and why.

Then surface the chat digest (the four layers) so they get the value immediately without opening the vault.

---

## Step 8: Learning loop (self-improving)

The vault gets sharper over time, and so does this skill.

- **Notice recurring themes.** If the same kind of insight keeps getting saved, say so. It tells them what they are actually focused on.
- **Propose structure changes.** If a subtopic is getting crowded or a new theme has no good home, propose a new subtopic and, on their ok, create it and update `references/vault-map.md`.
- **Keep the map current.** Whenever the vault structure changes, update `references/vault-map.md` so future runs route instantly without re-searching.
- **Tighten routing.** When a filing decision was a close call, leave the reasoning in the report so the next call is more consistent.
- **Relevance.** Every application line should reflect what the user is actually building right now. The more it is used, the more it should read as advice written for them specifically, not generic notes.

---

## Edge cases

- **Thin input:** if there's nothing worth keeping, say so plainly. "Read it all, nothing here clears the bar for the vault." That is a valid and useful output. Do not manufacture entries.
- **Huge input (multi-hour, multiple sources):** process one source at a time. Report per source. Do not collapse four calls into one mush.
- **Pure noise with one gem:** file the one gem, drop the rest. The vault is signal only.
- **Overlap across topics:** one home, cross-links elsewhere. Never duplicate.
- **The user disagrees with routing:** they win. Move it, and update the map's routing notes so it sticks.
- **Sensitive or risky tactics:** flag, don't enshrine. Never write a how-to for manipulation or anything that poisons the vault's trustworthiness.
- **Notion mode but the MCP is not connected:** say so and offer to fall back to markdown mode for this run rather than failing.
