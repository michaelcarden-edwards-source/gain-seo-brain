---
type: System
title: Conventions (Rulebook)
description: Governs how this vault is structured, consulted and maintained, by Claude and by the SEO lead.
tags: [meta, schema, maintenance, retrieval]
status: stable
---

# Rule one: consult this vault before every SEO judgment

The brain exists to be consulted in the moment, not archived. Whenever a client task, a page to analyse, a deliverable decision or any SEO judgment call comes up, the agent checks the relevant notes here before answering, by default and not only when asked.

1. Identify what kind of judgment is being made: technical read, strategic recommendation, deliverable choice, client-facing claim. Each pulls from a different folder.
2. Pull the relevant note(s) before forming an answer: a concept for theory, an entity for a specific client or competitor, a playbook for a process, a deliverable for output shape, a case study for precedent, a reference for a primary source.
3. Let what is in the vault govern the answer, not general training knowledge. If the vault is silent, say so plainly rather than filling the gap with an unsourced claim.
4. If durable SEO knowledge comes out of the conversation, file it back (see the maintenance loop below) so the brain compounds.

This rule cannot trigger itself. It is enforced by the instructions of the Claude project (and, later, by `~/.claude/CLAUDE.md` for Claude Code). If a session is not checking the vault, check those instructions first.

# Operating philosophy

[Working Style](working-style.md) governs *how* to approach SEO work (posture, diagnostic framework, what to lead client conversations with). This note governs how the *vault* is structured and maintained. Read both.

# What this is

A GAIN SEO knowledge base built on Google's [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) (OKF): plain markdown plus YAML frontmatter, no proprietary tooling. Inspired by [Marie Haynes' OKF brain](https://www.mariehaynes.com/build-an-okf-brain-like-mine/) and [Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Scope: general SEO knowledge, reusable across every GAIN client. Client-specific facts live here as entities; the processes you run for clients live as playbooks.

# The seven content types

| Folder | `type` | Purpose |
|---|---|---|
| `concepts/` | `Concept` | Evergreen SEO theory and frameworks, not tied to one site. E.g. entity SEO, topical authority, E-E-A-T. |
| `entities/` | `Entity` | Real-world things with an identity: clients, competitors, tools, people, organisations. |
| `playbooks/` | `Playbook` | Repeatable diagnostic workflows: how we find something out. E.g. "Google update impact analysis". |
| `deliverables/` | `Deliverable` | Client-facing output templates: what the client receives. E.g. an audit report structure. |
| `case-studies/` | `CaseStudy` | A dated real-world event on a real domain with real numbers and a stated lesson. |
| `references/` | `Reference` | Pointers to external sources of truth. Always carry `sources` and `stale_after`. |
| `systems/` | `System` | Meta: how the vault works, the tool stack, working style. |

**Playbook vs deliverable**: a playbook answers "how do we investigate X"; a deliverable answers "what does the client actually receive". Cross-link each deliverable to the playbook(s) that feed it, and back.

**Concept vs case study**: a concept states the mechanism; a case study shows a dated instance of it with real numbers. Link each case study to the concept(s) it illustrates, and add it to that concept's Related list.

**Case-study sourcing**: agency "case study" pages are marketing, not evidence.
1. Prefer numbers pulled live from a tool we have (Ahrefs, GSC) and cite the pull.
2. When only third-party reporting exists, cite the named source and say whether the numbers were independently checked.
3. If a claimed number could not be verified, say so in the note.

# Frontmatter rules

Every note (except `index.md` and `log.md`) must have:
- `type` — one of the seven above, exact casing
- `title`, `description` — one sentence each
- `tags` — lowercase-kebab list

Add when relevant:
- `generated: { by: <model>, at: <ISO datetime> }` — whenever Claude writes or substantially edits a note
- `verified: { by: human:<your-name>, at: <ISO datetime> }` — only once the SEO lead has confirmed the content. Claude never self-verifies.
- `sources: [{ id, resource, title }]` — where each claim came from (URL, Ahrefs/GSC pull, a meeting)
- `stale_after: YYYY-MM-DD` — required on anything time-sensitive. Metrics snapshots: 90 days. Evergreen concepts don't need it.
- `status: draft | stable | deprecated`

Starting templates for every type are in [templates/](../templates/).

# Files and links

- Filenames: `kebab-case.md`, no dates in the filename.
- Cross-links are relative markdown links, e.g. `[E-E-A-T](../concepts/eeat.md)`, not Obsidian `[[wikilinks]]`. Obsidian's graph still resolves them, and any agent can follow them.
- Every new note is linked from its folder's `index.md` and from at least one related note. An unlinked note is dead weight.

# Maintenance loop (what Claude does)

1. **Ingest**: when new SEO info comes up (a client fact, a Google update, a competitor move), decide: durable fact (new or updated note) or session-only chatter (nothing)?
2. **File it right**: pick the correct folder. Search first; update an existing note rather than create a near-duplicate.
3. **Link it**: add cross-references to related notes.
4. **Log it**: one line in `log.md` for anything non-trivial.
5. **Lint when asked**: notes past `stale_after`, orphans, unsourced load-bearing claims.

Scheduled or unattended runs never edit core notes directly. They write proposals to [Brain Inbox](brain-inbox.md), and the SEO lead approves them.

# Verification passes

When asked to "verify everything":
1. **Inventory** every note for `sources`. A specific claim without one needs a decision: add a real source, or label it as industry heuristic.
2. **Spot-check** a sample by re-fetching the cited URL and comparing against the note.
3. **Source or flag** each unsourced claim explicitly. A hedge word is not enough.
4. **Log the pass** as its own entry: what was checked, found and fixed.

# What not to fabricate

Metrics (DR, traffic, rankings, backlink counts) come from an actual tool call or from the SEO lead directly, cited in `sources`. Never invent plausible-looking numbers to fill a template.
