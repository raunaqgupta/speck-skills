---
name: model-research
description: Capture the research behind a product's decisions — the question that was investigated, what was found, where it came from, and what was decided — by creating one Markdown note per piece of research inside an Obsidian vault's `research/` folder, each a synthesis answering one question (raw interview notes and transcripts are cited as sources, not saved as notes), optionally linked via `informs` to the notes (entities, jobs, performers, surfaces, workflows, constraints) it bears on, written or not. Use this skill when an investigation has happened and its findings need to outlive the conversation or issue thread they came from: "save this research to the vault", "we looked into how teams handle SSO — record it", "pull the findings from issue #294 into the model", "why did we decide this? write down the evidence". Also trigger during a review pass to surface research that shaped a note or a constraint but was never written down. Like constraints and unlike entities/jobs/performers/surfaces/workflows, research is captured reactively, one or a few notes at a time as real investigations finish — never brainstormed in bulk. Pairs with every other layer, and most closely with model-constraints: when a research note's Decision sets a requirement the person can observe, a constraint holds it and its Rationale links back. A Decision that picks an implementation (a vendor, a protocol, where data is stored) stays in the research note. Also owns open questions, the ones nobody has investigated yet: record one in the `## Open questions` section of each note it affects, without inventing findings ("record an open question", "we don't know yet whether…", "note that this is still open"), and when it's answered, turn it into a research note and remove it from those notes.
---

# Research Modeling

This skill turns investigations into a navigable set of research notes in an Obsidian vault. Each note records one question that was looked into — the findings, the sources behind them, and the decision that came out of it — and links via `informs` to the notes it bears on. A research note synthesises findings to answer a question; the raw material behind it (interview notes, transcripts, individual observations) isn't a research note and is cited in Sources instead. Research is what lets a constraint's Rationale say "see the evidence" instead of restating it, and what lets someone reading an entity or a job six months later find out *why* it's shaped the way it is.

## Why this exists

Decisions in a model rarely come from nowhere. Someone interviewed admins before deciding members should sign in with their organization's account; someone read through support tickets before deciding capture had to work offline. Without a research layer, that evidence lives in a GitHub issue thread, a doc, or a chat that nobody links to — the model records *what* was decided but not *why*, and the why is the first thing to go missing when the decision is questioned later.

Research notes hold that evidence inside the vault, next to the notes it shaped, with an explicit `informs` link to each once those notes exist — so the graph shows which parts of the model rest on research and which rest on assumption. They also keep a clean split with constraints: the research note records the investigation and the evidence, the constraint records the requirement that came out of it. Not every Decision has one. When an investigation picks an implementation — a vendor, a protocol, where data is stored, whether it syncs — that choice stays in the research note, or moves to the code or the implementation issue. It doesn't become a constraint and doesn't appear in the functional notes, because the model records behaviour only (see [[model-constraints]]). A constraint whose Rationale points at a research note is easy to revisit; a research note whose Decision points at a constraint is easy to trust.

This is also why research behaves like constraints rather than like the five functional layers. Entities, jobs, performers, surfaces, and workflows are usually sketched together early on. Research doesn't work that way — it exists only once an actual question has actually been investigated, and forcing a bulk research pass before anyone has looked into anything would mean writing findings nobody found. When research does exist, though, it's worth capturing first: `speck` starts with it so its findings can feed the entities, jobs, performers, surfaces, workflows, and constraints proposed after it. It can be written at any point after that too, whenever an investigation surfaces.

## When to use

Trigger this skill when an investigation has happened, or is happening, and its result needs to be kept. Examples:

- "Save what we found about how people capture tasks."
- "Pull the findings from this GitHub issue into the vault."
- "We compared three identity providers — record that, and why we picked the one we did." (The choice of provider stays in this note.)
- The user brings research at the start of modeling ("here's our interview synthesis, now let's model the product") — capture it before the other layers, so their proposals can draw on it.
- A constraint is about to be written whose Rationale rests on evidence that isn't in the vault yet — capture the research too, so the constraint can link to it.
- A review pass (see `speck`'s cross-check) finds a constraint or a functional note whose reasoning cites research that has no note.

Do **not** trigger to save raw material on its own — a single interview's notes, a transcript, a survey export. Those are sources; a research note is the synthesis that answers a question from them, and cites them. Do **not** trigger to record a requirement on its own — that's a constraint via [[model-constraints]], or an edit to the functional note it changes. Do **not** trigger to brainstorm research speculatively ("what should we research?") — a research note needs findings, and findings need an investigation behind them. A question nobody has looked into yet isn't a research note either: record it as an open question on the notes it affects (see Open questions below). An empty `research/` folder is a normal state, not a gap to fill preemptively.

## Open questions

An open question is something about how the product behaves that nobody has answered yet: "which case files can change which parts of a case?", "should a list name in the subject file the task directly?". It has no findings, so it isn't a research note. It lives in an `## Open questions` section at the end of each entity, job, performer, surface, workflow, or constraint note it affects, so it sits next to the behaviour that depends on it.

### Recording one

Each item is one bullet:

```markdown
## Open questions

- **<The question, phrased so it can be answered?>** <Why it matters: what in this note depends on the answer.> Tracked in <issue URL>.
```

- **The question, why it matters, and where it's tracked.** Leave off "Tracked in" if it isn't tracked anywhere. If an investigation has started and its research note says `No decision yet.`, say `Being researched in [[Research note]].` instead of, or as well as, the issue.
- **No findings, no guessed answers.** Don't write what the answer probably is, and don't change the note's behaviour to match a guess. Something already known goes in the note itself; something learned by investigating goes in a research note.
- **Behaviour only.** The question must be about what people can do, see, or decide. "Where are case files stored?", "should chats sync?", "which email provider?" are implementation questions: they belong in the code or the implementation issue, not in the vault. If a question mixes the two, keep only the behaviour part ("can the paralegal open a case file with no connection?").
- **On every note it affects, worded the same.** If the answer would change three notes, the question goes on all three in the same words, so a reader of any of them sees it and a refinement pass can group them. Why it matters can differ per note: say what in *that* note depends on the answer. Write the bullet on notes that already exist; for one that isn't written yet, pass the question to its `create-*` skill when it is.
- **Edit in place.** Add the section if the note doesn't have one, and append to it if it does. Don't touch the rest of the note, and don't record the question as a line in Notes, Rationale, or another note's prose.
- Recording a question needs no research note and no confirmation round beyond showing the user the bullet and the notes it goes on.

### Answering one

When a question gets answered, it leaves every note it was on:

- **Answered by an investigation** (an issue thread, interviews, a comparison): write a research note via this skill's workflow below, with the question as its Question and `informs` linking every note that carried it. Apply its Decision the usual way (step 3), then remove the bullet from each of those notes, and the section if it's now empty.
- **Answered by a plain decision** (the user just decides, with nothing investigated): make the change in the notes it affects and remove the bullet. Don't write a research note with invented findings to make it look investigated.
- **Dropped** (no longer relevant): remove the bullet, after the user confirms.

## Workflow

### 1. Identify the vault

Delegate to [[create-vault]] with no path (unless the user named one). It resolves an already-open or already-resolved vault, finds an existing in-repo or standalone vault, or proposes and creates a new one. Don't duplicate that logic here, and don't look to any other `model-*` skill for it — `create-vault` is the one place it's written.

### 2. Gather the research and identify what it informs

Collect the material first. If the user points at a GitHub issue, read the full thread (`gh issue view <n> -R <owner>/<repo> --comments`), not just the opening post — the findings are usually in the comments. If it came up in conversation, work from that. If what the user has is raw (interview notes, transcripts), the research note is the synthesis of it; cite the raw material in Sources rather than turning each piece into its own note.

Then check which notes it would inform, and whether they exist yet. None of this blocks writing the research:

- If the entity/job/performer/surface/workflow/constraint notes it bears on already exist, link them.
- If they don't exist yet, link them anyway as unresolved `[[wikilinks]]` — or leave `informs` empty for now — and optionally offer to model them via the relevant skill. A refinement pass (see `speck`) resolves the links once those notes are written.
- If the research doesn't bear on the current model at all and is being kept for later, that's fine too: write it with no `informs` and say so in the Decision.

### 3. Propose the research note(s) before writing

Like constraints, this is usually a proposal of one or two notes, not a full-vault batch:

- **One question per note.** If an issue thread investigated two separable questions — "which IdPs do customers use?" and "do they need SCIM?" — those are two notes, each with its own Decision.
- **Separate findings from decisions.** Findings are what the sources showed; the Decision is what was chosen because of them. If the material mixes the two, pull them apart before proposing.
- **Name the notes it informs, where there are any.** Link the notes it bears on, written or not. If it bears on nothing in the model yet, say so; that's not a reason to hold it back.
- **Find where the Decision lands, once there is one.** Judge what the decision settles, not how it's worded. If it sets a requirement the person can observe ("capture must work with no connection"), check `constraints/` for a constraint that captures it; if there isn't one, propose it alongside the research note (via [[model-constraints]]), so it doesn't live only in the research. If it's a functional change, check the informed note actually reflects it. If it picks an implementation (storage location, sync, hosting, a vendor, a protocol, a library), it lands here: record it in the Decision, optionally linking the implementation issue, and don't propose a constraint or an edit to another note for it. If it does both, split it, and only the requirement goes further. If nothing's been decided, the Decision says `No decision yet.` and needs no link.
- **Check whether it answers an open question.** Search the vault for `## Open questions` bullets this research answers. If it does, use that question as the note's Question, put every note carrying the bullet in `informs`, and say in the proposal which bullets will be removed once it's written.
- **Check for an existing research note covering the same question** before proposing a new one — read `research/` first. New findings on an old question extend that note rather than starting a second.

For each candidate, present:
- The research topic (filename)
- The question
- What it informs (or "nothing yet")
- A one-line summary of the Decision, and where it's captured (or "no decision yet")

Present the list (even if it's a single note) and confirm before writing files.

**Skip-confirmation mode.** If the user has explicitly said something like "don't ask for confirmation, just write it" or "stop confirming with me," skip the wait: still show the proposed note(s) above, then move straight to writing instead of pausing for a reply. Unless they scope it narrower, treat it as a standing preference for the rest of the session — covering every `model-*` skill and `speck` call from here on. Never infer this from a fast or approving reply; it has to be requested explicitly.

### 4. Create one note at a time via `/create-research`

For each confirmed note, delegate the file-writing to the [[create-research]] skill. That skill owns the canonical artifact shape (frontmatter `tags: [research]` + `informs` + optional `source`, Question, Findings, Sources, Decision), delegates vault prerequisites (`research/` folder, `Templates/Research.md`, `.obsidian/templates.json`, graph color group) to [[create-vault]], and refuses to overwrite existing files. **Do not rewrite that template inline here.**

Call it once per note, passing:

- Vault path
- Research topic (sentence-case, used as the filename)
- Informs, if any (`[[wiki links]]`, which may point at notes not written yet)
- Source, if the research lives somewhere outside the vault (e.g. the GitHub issue URL)
- Question, Findings, Sources, Decision

Once a note that answers an open question is written, remove that bullet from every note it was on (see Answering one).

If the Decision sets a requirement whose constraint doesn't exist yet, write it via [[create-constraint]] with a Rationale that links back to the research note — so the link runs both ways. Either note can be written first, since each can link to the other before it exists.

### 5. Show the user what was created

List the files. Offer next steps:

- Cross-check: does any research note's Decision set a requirement the person can observe with no constraint or functional note capturing it, or captured by a constraint whose Rationale doesn't link back? A requirement that only lives in a research note will drift. A Decision that picks an implementation is not a gap: it belongs in the research note.
- Cross-check: has an implementation choice from any Decision leaked into a constraint or a functional note — where data lives, what syncs, a vendor, a protocol — in technical terms or plain ones? Flag it there; the research note keeps it.
- Cross-check: does any constraint's Rationale, or any functional note's prose, cite evidence ("customers told us", "the benchmark showed", a link to an issue) with no research note behind it? That's research worth capturing.
- Cross-check: does any `informs` or Decision link still point at a note that doesn't exist, at a point where it's expected to? Unresolved links are normal while the model is being built; they're for a refinement pass to resolve (write the note, retarget the link, or drop it), not a reason to hold back.
- Cross-check: does every note in `informs` actually reflect what the Decision changes for the person? (An implementation choice should *not* show up in them.) A research note that informs a job whose forces still say the opposite is a sign one of them is stale.
- List every open question in the vault: each bullet under an `## Open questions` heading, grouped by question, with the notes it's on and where it's tracked. Add research notes marked "No decision yet", which are questions under investigation.
- Cross-check: does a research note just written answer an open question on any note? Remove the bullet from every note it was on (see Answering one).
- Cross-check: is an open question written somewhere other than an `## Open questions` section (a stray "Open question:" line in Notes or prose), stated as an implementation question, or missing why it matters? Offer to move it, drop it, or fill it in.
- List any research notes that inform nothing yet as "available, not yet applied", so they get reconsidered as the model grows. This isn't a gap: research can be kept for later, and there's no need to push the user to link it.

## Style notes

- **One question per file.** The filename names the topic; the Question section asks it.
- **A synthesis, not raw notes.** The note answers its question from the evidence; interview notes and transcripts are sources it cites.
- **Filename is the topic, not a label.** `When and where people capture tasks.md`, not `Capture Research.md` — a reader should know what was investigated from the filename alone.
- **`informs` is optional.** Link what the research bears on, even if those notes aren't written yet. Research that bears on nothing yet can still be kept; it's available for later, not out of place.
- **Evidence here, requirement elsewhere.** The research note says what was found and points at the requirement or change it led to; the constraint or the changed note holds that itself.
- **Implementation choices stop here.** If the investigation picked a vendor, a protocol, or where data is stored, the Decision can say so, and nothing else in the model repeats it.
- **Keep the original one click away.** When research is pulled in from a GitHub issue or a doc, set `source` so the full thread can still be found.
- **Open questions go on the notes, not in `research/`.** A question with no investigation behind it is a bullet in the affected notes' `## Open questions` sections; it becomes a research note only once someone has findings.
- **Don't front-load research.** It's normal for `research/` to stay empty or thin until real investigations happen. Resist writing research notes for questions nobody has looked into.
