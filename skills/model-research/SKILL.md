---
name: model-research
description: Capture the research behind a product's decisions — the question that was investigated, what was found, where it came from, and what was decided — by creating one Markdown note per piece of research inside an Obsidian vault's `research/` folder, each linked via `informs` to the notes (entities, jobs, performers, surfaces, workflows, constraints) it bears on. Use this skill when an investigation has happened and its findings need to outlive the conversation or issue thread they came from: "save this research to the vault", "we looked into how teams handle SSO — record it", "pull the findings from issue #294 into the model", "why did we decide this? write down the evidence". Also trigger during a review pass to surface research that shaped a note or a constraint but was never written down. Like constraints and unlike entities/jobs/performers/surfaces/workflows, research is captured reactively, one or a few notes at a time as real investigations finish — never brainstormed in bulk. Pairs with every other layer, and most closely with model-constraints: a research note's Decision often becomes a constraint, and that constraint's Rationale links back to the research.
---

# Research Modeling

This skill turns investigations into a navigable set of research notes in an Obsidian vault. Each note records one question that was looked into — the findings, the sources behind them, and the decision that came out of it — and links via `informs` to the notes it bears on. Research is what lets a constraint's Rationale say "see the evidence" instead of restating it, and what lets someone reading an entity or a job six months later find out *why* it's shaped the way it is.

## Why this exists

Decisions in a model rarely come from nowhere. Someone compared identity providers before the auth constraint was written; someone read through support tickets before deciding capture had to work offline. Without a research layer, that evidence lives in a GitHub issue thread, a doc, or a chat that nobody links to — the model records *what* was decided but not *why*, and the why is the first thing to go missing when the decision is questioned later.

Research notes hold that evidence inside the vault, next to the notes it shaped, with an explicit `informs` link to each — so the graph shows which parts of the model rest on research and which rest on assumption. They also keep a clean split with constraints: the research note records the investigation and the evidence, the constraint records the commitment. A constraint whose Rationale points at a research note is easy to revisit; a research note whose Decision points at a constraint is easy to trust.

This is also why research behaves like constraints rather than like the first five layers. Entities, jobs, performers, surfaces, and workflows are usually sketched together early on. Research doesn't work that way — it exists only once an actual question has actually been investigated, and forcing a bulk research pass before anyone has looked into anything would mean writing findings nobody found.

## When to use

Trigger this skill when an investigation has happened, or is happening, and its result needs to be kept. Examples:

- "Save what we found about how people capture tasks."
- "Pull the findings from this GitHub issue into the vault."
- "We compared three identity providers — record that, and why we picked delegation to the customer's own."
- A constraint is about to be written whose Rationale rests on evidence that isn't in the vault yet — capture the research first, so the constraint can link to it.
- A review pass (see `speck`'s cross-check) finds a constraint or a functional note whose reasoning cites research that has no note.

Do **not** trigger to record a commitment on its own — that's a constraint via [[model-constraints]], or an edit to the functional note it changes. Do **not** trigger to brainstorm research speculatively ("what should we research?") — a research note needs findings, and findings need an investigation behind them. Open questions nobody has looked into yet can be listed for the user, but they aren't research notes. An empty `research/` folder is a normal state, not a gap to fill preemptively.

## Workflow

### 1. Identify the vault

Delegate to [[create-vault]] with no path (unless the user named one). It resolves an already-open or already-resolved vault, finds an existing in-repo or standalone vault, or proposes and creates a new one. Don't duplicate that logic here, and don't look to any other `model-*` skill for it — `create-vault` is the one place it's written.

### 2. Gather the research and identify what it informs

Collect the material first. If the user points at a GitHub issue, read the full thread (`gh issue view <n> -R <owner>/<repo> --comments`), not just the opening post — the findings are usually in the comments. If it came up in conversation, work from that. Then check whether the notes it would inform already exist:

- If the entity/job/performer/surface/workflow/constraint notes it bears on already exist, proceed.
- If they don't exist yet, either offer to model them first via the relevant skill, or write the research with an unresolved `[[wikilink]]` if the user wants to capture it now and fill in the model later — flag it as unresolved either way, don't silently guess.

### 3. Propose the research note(s) before writing

Like constraints, this is usually a proposal of one or two notes, not a full-vault batch:

- **One question per note.** If an issue thread investigated two separable questions — "which IdPs do customers use?" and "do they need SCIM?" — those are two notes, each with its own Decision.
- **Separate findings from decisions.** Findings are what the sources showed; the Decision is what was chosen because of them. If the material mixes the two, pull them apart before proposing.
- **Name every note it informs.** A research note binds to the model through `informs`; if you can't name at least one note it bears on, it isn't ready.
- **Find where the Decision lands.** If the decision is an implementation commitment, check `constraints/` for a constraint that captures it; if there isn't one, propose it alongside the research note (via [[model-constraints]]), so the decision doesn't live only in the research. If the decision is a functional change, check the informed note actually reflects it.
- **Check for an existing research note covering the same question** before proposing a new one — read `research/` first. New findings on an old question extend that note rather than starting a second.

For each candidate, present:
- The research topic (filename)
- The question
- What it informs
- A one-line summary of the Decision, and where it's captured (or "no decision yet")

Present the list (even if it's a single note) and confirm before writing files.

**Skip-confirmation mode.** If the user has explicitly said something like "don't ask for confirmation, just write it" or "stop confirming with me," skip the wait: still show the proposed note(s) above, then move straight to writing instead of pausing for a reply. Unless they scope it narrower, treat it as a standing preference for the rest of the session — covering every `model-*` skill and `speck` call from here on. Never infer this from a fast or approving reply; it has to be requested explicitly.

### 4. Create one note at a time via `/create-research`

For each confirmed note, delegate the file-writing to the [[create-research]] skill. That skill owns the canonical artifact shape (frontmatter `tags: [research]` + `informs` + optional `source`, Question, Findings, Sources, Decision), delegates vault prerequisites (`research/` folder, `Templates/Research.md`, `.obsidian/templates.json`, graph color group) to [[create-vault]], and refuses to overwrite existing files. **Do not rewrite that template inline here.**

Call it once per note, passing:

- Vault path
- Research topic (sentence-case, used as the filename)
- Informs (one or more `[[wiki links]]`)
- Source, if the research lives somewhere outside the vault (e.g. the GitHub issue URL)
- Question, Findings, Sources, Decision

If the Decision needs a constraint that doesn't exist yet, write the research note first, then the constraint via [[create-constraint]] with a Rationale that links back to the research note — so the link runs both ways.

### 5. Show the user what was created

List the files. Offer next steps:

- Cross-check: does every research note whose Decision is an implementation commitment have a constraint that captures it, and does that constraint's Rationale link back? A decision that only lives in a research note will drift.
- Cross-check: does any constraint's Rationale, or any functional note's prose, cite evidence ("customers told us", "the benchmark showed", a link to an issue) with no research note behind it? That's research worth capturing.
- Cross-check: does every note in `informs` actually reflect the Decision? A research note that informs a job whose forces still say the opposite is a sign one of them is stale.
- List any research notes marked "No decision yet" — those are open questions the user may want to come back to.

## Style notes

- **One question per file.** The filename names the topic; the Question section asks it.
- **Filename is the topic, not a label.** `When and where people capture tasks.md`, not `Capture Research.md` — a reader should know what was investigated from the filename alone.
- **`informs` is never empty.** Research that bears on nothing in the model isn't part of the model.
- **Evidence here, commitment elsewhere.** The research note says what was found and points at the decision; the constraint or the changed note holds the decision itself.
- **Keep the original one click away.** When research is pulled in from a GitHub issue or a doc, set `source` so the full thread can still be found.
- **Don't front-load research.** It's normal for `research/` to stay empty or thin until real investigations happen. Resist writing research notes for questions nobody has looked into.
