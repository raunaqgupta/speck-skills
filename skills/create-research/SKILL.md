---
name: create-research
description: Write a single research note into an Obsidian vault's `research/` folder, using the canonical research shape (frontmatter `tags: [research]` + optional `informs:` links to the entity/job/performer/surface/workflow/constraint notes it bears on, which may not exist yet, an optional `source:` pointing at where the research originally lived, and four sections — Question, Findings, Sources, Decision). Use when the user wants to save one piece of research into an existing vault — "save this research to the vault", "record what we found about offline sync", "pull the findings from issue #294 into a research note" — and as the file-writing primitive that the `model-research` skill delegates to once a confirmed research set has been agreed. This skill owns the artifact shape; the parent `model-research` skill owns the conversation and the multi-note proposal. A research note is a synthesis that answers a question — raw interview notes and transcripts are cited in Sources, not saved as research notes — and any decision it leads to still lands in the note it changes (a constraint, an entity, a job, ...), not only here.
---

# Create Research

Writes one research note to `<vault>/research/<Research topic>.md` with the canonical shape used across this design system. Self-contained: can be invoked directly by a user (`/create-research "<topic>"`) or delegated to by `model-research` once a confirmed research note has been chosen.

## When to use

- The user has investigated a single question and wants it saved: "record what we found about how people capture tasks", "save the auth-provider comparison as research".
- The user points at research that currently lives somewhere else — a GitHub issue thread, a doc, a chat — and wants it brought into the vault: "pull the findings from this issue into a research note".
- A parent skill (`model-research`) has confirmed a research set and needs to write each file.

Do **not** trigger from cold context where the user hasn't yet identified a vault or agreed on what the research covers — that's `model-research`'s job. This skill assumes those decisions are made.

Do **not** use this for raw material. A research note synthesises findings to answer a question; individual interview notes, transcripts, survey exports, and one-off observations are not research notes. They stay wherever they live and get cited in the Sources section, linked where possible.

Do **not** use this to record the commitment itself. A research note holds the evidence; the decision it leads to still has to land where it takes effect — an implementation commitment as a [[create-constraint]] note, a functional change as an edit to the entity, job, performer, surface, or workflow note it changes. The research note's Decision section points at that note; it doesn't replace it.

## Inputs

The caller (user or parent skill) provides:

1. **Vault path** — absolute path to the Obsidian vault root. If invoked directly without one, delegate to [[create-vault]] to resolve or create it.
2. **Research topic** — a short sentence-case phrase naming what was investigated, used as the filename: `When and where people capture tasks`, `Identity providers teams already use`. Not a question — `?`, `:`, and `/` aren't safe in filenames across platforms; the question itself goes in the Question section.
3. *(Optional)* **Informs** — `[[wiki links]]` to the notes this research bears on: entities, jobs, performers, surfaces, workflows, or constraints. The notes don't have to exist yet — a link to a note that hasn't been written is an unresolved link in Obsidian, and a refinement pass (see `speck`) resolves it. May be empty, either for now (the notes it bears on haven't been modeled yet) or indefinitely (the research is kept for later and doesn't bear on the current model).
4. *(Optional)* **Source** — where the research originally lived, if anywhere outside the vault: a GitHub issue URL, a doc link. Omit if the vault note is the original.
5. **Question** — the question the research set out to answer, in one or two sentences, phrased as a question.
6. **Findings** — 1 or more bullets, each one specific thing that was learned. Link the notes a finding bears on inline with `[[wiki links]]` where natural.
7. **Sources** — 1 or more bullets naming where the findings came from: interviews, a support-inbox review, a benchmark, a vendor doc, a competitor teardown, an issue comment. Each should be specific enough for a reader to find or judge it, and link the raw material (interview notes, transcripts, a doc) wherever it lives.
8. **Decision** — what was decided as a result, with a `[[wiki link]]` to the note where that decision was captured (usually a constraint, or an informed note that was changed). If the research hasn't led to a decision yet, say so plainly — `No decision yet.` plus what's still open, or that the research is being kept for later — rather than inventing one.

If any required input is missing, ask the user before writing.

## Workflow

### 1. Ensure vault prerequisites

Delegate to [[create-vault]] with this vault path. It ensures `<vault>/research/` exists, `<vault>/Templates/Research.md` exists (writing it from its canonical template if missing, never overwriting an existing one), `<vault>/.obsidian/templates.json` points at `Templates/`, and `<vault>/.obsidian/graph.json` has a color group for the `research` tag. It's idempotent — safe to call even if the vault is already fully set up. **Do not duplicate that setup logic here.**

### 2. Write the research file

Write `<vault>/research/<Research topic>.md` with this shape:

```markdown
---
tags:
  - research
informs:
  - "[[Informed note]]"
  - "[[Another informed note]]"
source: "https://github.com/<owner>/<repo>/issues/<n>"
---

## Question

<The question this research set out to answer.>

## Findings

- <One specific thing that was learned, linking the [[note]] it bears on where natural.>

## Sources

- <Where the findings came from, specific enough to find or judge.>

## Decision

<What was decided as a result, and the [[note]] where it was captured — or "No decision yet." and what's still open.>
```

Rules for filling it in:

- **`tags`** is always `[research]`. Never omit.
- **`informs`** — optional. List the notes the research bears on as `[[wiki links]]`, whether or not they exist yet, including the note the Decision was captured in if it's a separate note (typically a constraint). If it bears on nothing yet, omit the key entirely rather than writing `informs: []`; that's fine, and a later refinement pass can add links as the model grows.
- **`source`** — omit the key entirely (not a blank string) if the research has no home outside the vault. When research is pulled in from a GitHub issue, this is the issue URL, so the original thread stays one click away.
- **Filename** — the topic, sentence-case, no question mark: `When and where people capture tasks.md`. Never a generic label like `Research 1.md` or `Auth Research.md`.
- **A synthesis, not a transcript.** The note answers its Question from the evidence. Quotes and individual observations can back a finding, but the note itself isn't a dump of interview notes; those are cited in Sources.
- **Findings, not opinions.** Each bullet is something the sources actually showed. Recommendations belong in Decision; guesses nobody checked don't belong in the note at all.
- **Sources are part of the note, not decoration.** A finding with no source behind it is a hypothesis — either name where it came from or drop it.
- **Decision points, it doesn't replace.** Once a decision is recorded, link the note that holds it: an implementation commitment belongs in a constraint (written via [[create-constraint]], whose Rationale links back here), a functional change in the informed note itself. The link can point at a note that isn't written yet. Write the link here; don't duplicate the commitment's full text. With no decision yet, there's nothing to link.
- **Implementation vocabulary is allowed here.** Unlike entity/job/performer/surface/workflow notes, research may compare protocols, vendors, or libraries — that's often the point. What it may not do is let that vocabulary stand in for a constraint that was never written.
- **Don't overwrite** — if the file already exists, stop and ask the user whether to replace, merge, or skip.

### 3. Report

Print the path written, the notes it informs (or that it informs nothing yet), where the Decision was captured (or that there's no decision yet), and any unresolved `[[wikilinks]]` (notes that don't yet exist — candidates for the relevant `create-*`/`model-*` skill, or for a refinement pass to resolve). If the Decision is an implementation commitment with no constraint behind it yet, say so and offer [[create-constraint]].

The canonical `Templates/Research.md` body lives in [[create-vault]]'s Reference section — it's the single source of truth, so it isn't duplicated here.
