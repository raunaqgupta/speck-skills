---
name: model-constraints
description: Model the requirements a product must always honor — promises the person using it can observe, such as "capture works without a connection" or "the person chooses when a case's files are sent to the AI" — by creating one Markdown note per constraint inside an Obsidian vault's `constraints/` folder, each linked via `applies_to` to the functional notes (entities, jobs, performers, workflows, surfaces) it binds. Use this skill when such a requirement is being pinned down and needs to be captured so it can't silently drift: "it has to work with no signal", "nothing gets published without the person approving it", "people must be able to sign in with their organization's account". Also trigger during a review pass to surface requirements that came up in conversation, or in a research note's Decision, but were never captured. Never use it for implementation decisions — where data is stored, what syncs, hosting, vendors, protocols, libraries: those belong in the code or the implementation issue, not in any note of the model. Unlike entities/jobs/performers/workflows, constraints are typically proposed reactively, one or a few at a time, rather than brainstormed in bulk up front — most products only accumulate a handful. A constraint states once what several notes must all honor. Pairs most closely with model-research: when a research note's Decision sets a requirement, a constraint holds it, and the constraint's Rationale links back.
---

# Constraint Modeling

This skill turns product-level requirements into a navigable set of constraint notes in an Obsidian vault. Each note states, as a list of rules, what must hold for the person using the product, whatever it's built with — "capture works without a connection", "the person chooses when a case's files are sent to the AI" — and links via `applies_to` to the functional notes it binds. A requirement that several entity, job, performer, workflow, or surface notes must all honor gets one note of its own, instead of being restated, slightly differently, in each of them.

A constraint is not a home for implementation decisions. Nothing in the model is. See [The model records behaviour, never implementation](#the-model-records-behaviour-never-implementation) below.

## Why this exists

Some requirements don't belong to any single note. "Capture works without a connection" binds a surface and every workflow that captures something; written into one of them, the others miss it, and written into all of them, the copies drift. A constraint holds the requirement once, names exactly which functional notes it binds via `applies_to`, and stays traceable to its rationale — and, when the rationale rests on an investigation, to the research note that holds the evidence (see [[model-research]]).

This is also why constraints behave differently from entities, jobs, performers, surfaces, and workflows — and like research. Those five are usually modeled in a batch early on, because a product's nouns, motivations, roles, boundaries, and interactions mostly need to be sketched together to make sense of each other. Constraints don't work that way — they show up one at a time, at the moment a real requirement gets settled ("people have to be able to sign in with their organization's account," decided mid-conversation), and forcing a bulk constraint-brainstorm before any have been settled would mean inventing constraints nothing has actually constrained yet.

## The model records behaviour, never implementation

This rule covers every layer, constraints included. The model says what the person can do, see, and decide. How the product makes that true is decided in the code or the implementation issue, and can change without the model changing.

**Judge what a sentence decides, not which words it uses.** "Case files are kept only on the computer that added them" contains no technical term and is still a storage decision. Saying what does *not* happen decides it just as much: "chats aren't synced" is a sync decision. Any statement that settles one of these is an implementation decision, wherever it appears:

| It decides… | For example |
| --- | --- |
| Where data lives — a device, a browser, an account, a server | "Case files stay on the paralegal's device", "drafts are saved to the account" |
| What syncs, is copied, backed up, or cached | "Chat history isn't synced", "the app keeps a local copy of Lists" |
| Where or how the product is hosted or deployed | "Runs on-prem", "one shared multi-tenant instance" |
| Which vendor or service is used | "Sign-in email goes through Resend" |
| Which protocol, library, or mechanism is used, or how something is transported | "AI clients connect over MCP", "auth delegates over OIDC", "updates arrive by websocket" |

**The test.** Suppose the product were rebuilt on a completely different stack, and the person using it could do, see, and decide exactly the same things. If the statement could now be false, it was about the implementation. That a person might care where their data lives doesn't make it behaviour; what they can do, see, or decide about it does.

**Some things only look like implementation.** A place or product the person deals with directly is behaviour: "the person jots a task down on their phone", "the person picks which folder to import", "the person connects their Google Calendar". So is a surface being a web app, a CLI, or an API, since that's the door someone comes through.

**What to do with an implementation decision.** Look for a requirement underneath it. If someone actually decided one, record that and only that:

- "Case files stay on the paralegal's device" → "The paralegal chooses when a case's files are sent to the AI", *if* that's what was really being protected.
- "Auth delegates to the customer's identity provider over OIDC" → "Members sign in with their organization's account".
- "The app keeps a local copy of Lists" → "Capture works without a connection".

Don't reword the same decision in softer terms to get it past the rule, and don't invent a requirement nobody stated. If nothing is left once the implementation is taken out, the model says nothing about it: tell the user it belongs in the code or the implementation issue, and leave it out of the vault. The one exception is a research note, which may record an implementation choice as the outcome of an investigation (see [[model-research]]); it stays there and goes no further into the model.

## When to use

Trigger this skill when a requirement the person can observe is being settled or has just been settled, and needs to be captured. Examples:

- "Capturing a task has to work with no signal."
- "The paralegal decides when a case's files get sent to the AI, never the app."
- "People must be able to sign in with their organization's account, not only one they make with us."
- "Nothing goes out to a client until someone has approved it."
- A conversation settles a requirement that isn't yet a constraint note — capture it before moving on, rather than letting it live only in the conversation.
- A research note's Decision sets a requirement (see [[model-research]]) — capture it as a constraint so it doesn't live only in the research.
- A review pass (see `speck`'s cross-check) finds a requirement that several notes rely on but that was never written down as a constraint.

Do **not** trigger for implementation decisions: "this has to run on-prem", "use Postgres", "AI clients connect over MCP", "keep the files on the device", "don't sync chats". Tell the user these belong in the code or the implementation issue, and offer to capture the requirement underneath if there is one.

Do **not** trigger for functional boundaries (what a surface is or isn't responsible for) — that's the Surface template via [[create-vault]], not a constraint. Do **not** trigger to record the investigation behind a decision — the question, findings, and sources belong in a research note via [[model-research]]; the constraint links to it from its Rationale. Do **not** trigger to brainstorm constraints speculatively with no real decision behind them — unlike entities, jobs, performers, surfaces, and workflows, an empty `constraints/` folder is a completely normal state for a product with no such requirements pinned down yet, not a gap to fill preemptively. A requirement someone has raised but nobody has settled ("should capture work with no connection?") isn't a constraint yet either: record it as an open question on the notes it would bind, per [[model-research]].

## Workflow

### 1. Identify the vault

Delegate to [[create-vault]] with no path (unless the user named one). It resolves an already-open or already-resolved vault, finds an existing in-repo or standalone vault, or proposes and creates a new one. Don't duplicate that logic here, and don't look to any other `model-*` skill for it — `create-vault` is the one place it's written.

### 2. Identify what the constraint binds

Check which notes the constraint would apply to, and whether they exist yet. None of this blocks writing it:

- If the entity/job/performer/workflow/surface notes it binds already exist, link them.
- If the requirement came out of an investigation, check `research/` for the note that holds it. If there's none and the evidence is worth keeping, offer to capture it via [[model-research]], so the constraint's Rationale can link to it rather than restate it.
- If they don't exist yet, link them anyway as unresolved `[[wikilinks]]`, optionally offering to model them via the relevant skill. If what it binds hasn't been modeled at all, the requirement can still be captured now with `applies_to` filled in later — flag it either way, don't silently guess. A refinement pass (see `speck`) resolves the links.

### 3. Propose the constraint(s) before writing

Like research and unlike the other layers, this is usually a proposal of one or two constraints, not a full-vault batch:

- **State a requirement the person can observe, not a design.** "Members sign in with their organization's account" is a constraint. "Auth delegates to the customer's identity provider" and "we'll use NextAuth with a generic OIDC provider" are implementation decisions at two levels of detail, and neither belongs in the model. Run the test above on the filename, every rule, every line nested below one, and the rationale before proposing it.
- **Name every note it applies to.** A constraint binds functional notes via `applies_to`, written or not. If none can be named yet, say so; a constraint that still binds nothing by the next refinement pass is worth questioning.
- **Check for an existing constraint covering the same ground** before proposing a new one — read `constraints/` first. Two constraints that both bind the same note and say related things are a sign one should be extended instead of duplicated. To extend one, follow "Adding to an existing constraint" in [[create-constraint]]; if it's in the older shape (an opening paragraph and Implications), that means offering to move it to a Rules list and changing nothing without a yes.
- **Group main rules by reason.** Rules belong in one constraint only if they share a reason, because a constraint has one Rationale. Otherwise propose separate constraints.

For each candidate, present:
- The constraint statement (filename)
- The main rules, with what follows from each nested below it
- What it applies to
- A one-line rationale, and the research note it rests on, if any

Present the list (even if it's a single constraint) and confirm before writing files.

**Skip-confirmation mode.** If the user has explicitly said something like "don't ask for confirmation, just write it" or "stop confirming with me," skip the wait: still show the proposed constraint(s) above, then move straight to writing instead of pausing for a reply. Unless they scope it narrower, treat it as a standing preference for the rest of the session — covering every `model-*` skill and `speck` call from here on. Never infer this from a fast or approving reply; it has to be requested explicitly.

### 4. Create one constraint at a time via `/create-constraint`

For each confirmed constraint, delegate the file-writing to the [[create-constraint]] skill. That skill owns the canonical artifact shape (frontmatter `tags: [constraint]` + `applies_to`, a Rules list with what follows from each rule nested below it, Rationale with an optional link to its research), delegates vault prerequisites (`constraints/` folder, `Templates/Constraint.md`, `.obsidian/templates.json`, graph color group) to [[create-vault]], and refuses to overwrite existing files. **Do not rewrite that template inline here.**

Call it once per constraint, passing:

- Vault path
- Constraint statement (sentence-case requirement, used as the filename)
- Applies to (`[[wiki links]]`, which may point at notes not written yet)
- Rules: the main rules, each with what follows from it, if anything
- Rationale, and the research note it rests on, if any

### 5. Show the user what was created

List the files. Offer next steps:

- Check whether the notes it applies to need a one-line pointer back (most don't need an explicit callout — the graph's backlinks already surface it — but a note with several constraints stacked on it might warrant a short mention in its own prose).
- Cross-check: does any sentence in the new constraint, the other constraints, or the notes they bind decide an implementation — where data lives, what syncs or is copied, hosting, a vendor, a protocol or transport? Judge what it decides, not which words it uses. Flag it, and propose keeping only the requirement underneath, or removing it. Never move it into a constraint. `speck`'s refinement pass runs this over the whole vault, but it's worth a quick look here too.
- Cross-check: does any research note's Decision set a requirement the person can observe, with no constraint or functional note capturing it? (A Decision that picks an implementation is complete as it is.) Does any constraint's Rationale cite evidence ("customers told us", "the benchmark showed", an issue link) with no research note behind it? Either is a gap between this layer and [[model-research]].

## Style notes

- **One constraint per file, stated as requirements that share a reason.** Often that's a single main rule. Not "how we'll build it" — what must hold for the person using the product, regardless of how.
- **Filename is the statement.** `Capture works without a connection.md`, not `Offline Constraint.md` — a reader should be able to understand the requirement from the filename alone.
- **`applies_to` binds it to the model.** Links can point at notes not written yet, or be filled in later — but a constraint that still binds nothing once the model exists isn't constraining anything.
- **Don't front-load constraints.** It's normal, even expected, for `constraints/` to stay empty or thin until real requirements start getting settled. Resist proposing constraints just because the other layers are done.
- **Link the evidence, don't restate it.** If a constraint rests on research, its Rationale says why in a sentence and links the research note; the findings and sources stay there.
- **Implementation decisions stay out of the model entirely.** Words like "database," "hash," "websocket," or "heartbeat" in any note are an easy giveaway, but plain language decides things too: "kept on this computer", "isn't copied to the account". A constraint isn't the place to put them either.
