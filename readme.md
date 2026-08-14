# Stock Doto Zettelkasten Vault

A deliberately minimal Obsidian vault that implements Bob Doto's system from *A System for Writing* (2024) exactly as he describes it. No plugins, no database views, no category system, no frontmatter taxonomy. Eight folders, nine templates, one keyword index. Obsidian's built-in backlinks and graph view provide everything else.

## Why this vault exists

Doto's method is a writing-first zettelkasten: capture fleeting notes, keep reference notes per source, transform what matters into folgezettel-numbered main notes, keep trains of thought findable through hub notes, structure notes, and a keyword index, and drive actual writing through a journal and per-project creative logs.

This vault is that method translated to Obsidian, and nothing else. Where the book says nothing, the vault adds nothing; the next section spells out what that means in practice.

## What is deliberately absent

- **No database views or embeds.** No filtered tables, no live queries rendered inside notes.
- **No frontmatter taxonomy.** No `status`, `rating`, `type`, `topics`, `categories` properties. Frontmatter is what the method needs: a creation date, the folgezettel `id` on main notes, and source details on reference notes.
- **No category pages.** The method's stage is carried by the folder and the template you used, not by a linking system.
- **No plugins required.** Backlinks and the graph view are built into Obsidian.

When to reconsider: if the slip-box grows past roughly 50 main notes and finding orphan notes becomes a real pain, filtered views are worth adding. They can be introduced at that scale without changing the vault's structure.

## Folder structure

| Folder | Purpose |
|---|---|
| `00 inbox/` | Flat landing zone for fleeting notes. Processed weekly: main note, sleeping, or delete. Goal state: empty. |
| `05 sleeping/` | Captures that resist processing but still feel relevant. Checked every few months. |
| `07 journal/` | The daily journal: interstitial logging plus an end-of-day check-in. One file per year. |
| `10 reference/` | Reference notes, one long note per source, brief citations with locators. |
| `20 slip-box/` | Main notes (one idea + one link, folgezettel-numbered), plus hub notes, structure notes, and `01 keyword index.md`. Never archived. |
| `30 projects/` | Writing projects, one subfolder per piece: project note, draft, creative log. |
| `40 archive/` | Finished projects only. Not a home for main notes. |
| `50 templates/` | Nine templates matching the note types. |

## The five steps (Doto)

1. **Capture** - fleeting notes land in `00 inbox`; reference notes in `10 reference`.
2. **Transform** - captures become main notes in `20 slip-box`, each with a folgezettel `id`.
3. **Connect** - link main notes, with context for each link.
4. **Track** - hub notes, structure notes, and the keyword index keep trains of thought findable.
5. **Write** - pull trains of thought into `30 projects`; finished work goes to `40 archive`.

## Note types

- **Fleeting** (`fleeting.md`) - quick captures in `00 inbox`. Three fates: main note, sleeping, delete.
- **Reference** (`reference.md`) - one per source in `10 reference`. Locator + a few words per capture; the record of everything engaged with.
- **Main** (`main.md`) - the ideas themselves in `20 slip-box`. Filename is the claim; `id` is the alphanumeric folgezettel address; links carry why-context.
- **Hub** (`hub.md`) - entry points listing where trains of thought start.
- **Structure** (`structure.md`) - places to unpack a train of thought semantically.
- **Keyword index** (`keyword-index.md`) - keywords pointing at a few notes each; serendipity, not retrieval.
- **Project** (`project.md`) - one per piece of writing in `30 projects`, with task-focused management.
- **Creative log** (`creative-log.md`) - the log beside each project; the purpose prompts decide the piece's fate.
- **Journal** (`journal.md`) - the daily journal in `07 journal`.

## Getting started

1. Enable the Templates core plugin (Settings → Core plugins) and set its template folder to `50 templates`.
2. Read each folder's `00 guide.md` before working in it; the rules are stage-specific (inbox notes are processed weekly, main notes are never archived).
3. Capture a fleeting note in `00 inbox`. When it turns into an idea, promote it to a main note: name the file as the claim, give it the next folgezettel `id`, link it with context.
4. Track your trains of thought with hub notes, structure notes, and the keyword index as the slip-box grows.

## The book

**Bob Doto, *A System for Writing: How an Unconventional Approach to Note-Making Can Help You Capture Ideas, Think Wildly, and Write Constantly* (2024).** A writing-first Zettelkasten: fleeting notes capture, reference notes keep one long note per source, main notes carry single ideas under folgezettel alphanumeric IDs, hub notes and the keyword index keep trains of thought findable, and the journal plus per-project creative logs drive actual writing. This vault is that system translated to Obsidian, and nothing else.

- Author's website: https://writing.bobdoto.computer/
- Get the book: [Amazon](https://www.amazon.com/dp/B0D18J83VB)

The book works through the whole method with examples; the vault gives you the structure, the book gives you the practice.

## Resources: Bob Doto in conversation

Podcast episodes featuring the author after the book's publication:

- **Focused** (Relay FM), Episode 209: "A System for Writing, with Bob Doto" (July 2024) - the book's system, creative workflows, and why the zettelkasten matters. https://podcasts.apple.com/us/podcast/a-system-for-writing-with-bob-doto/id1138055739?i=1000663855899
- **Aidan's Infinite Play**, Episode 45: "Bob Doto: A System For Writing: Capture Ideas, Think Wildly, Write Constantly" (September 2024) - capturing ideas, thinking wildly, writing without writer's block. https://www.listennotes.com/podcasts/aidans-infinite-play/e45-bob-doto-a-system-for-NF7kE9CPas-/
- **Exam Study Expert**, Episode 205: "A Hands-On Guide To Zettelkasten Notes: Practical Advice from Expert Bob Doto" (November 2025) - practical, hands-on zettelkasten implementation advice. https://examstudyexpert.com/bob-doto/

## Credits

Method: Bob Doto, *A System for Writing* (2024) (CC BY 4.0). This stock vault is the deliberate opposite of the Kepano-layered Doto vault (https://github.com/rgtdnl/obsidian-doto-kepano-zettelkasten-vault).
