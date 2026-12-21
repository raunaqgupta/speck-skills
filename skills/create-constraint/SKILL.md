---
name: create-constraint
description: Write a single constraint note into an Obsidian vault's `constraints/` folder, using the canonical constraint shape (frontmatter `tags: [constraint]` + `applies_to:` links to the functional notes it binds, a 1–3 sentence boundary statement, a Rationale section that links the research note behind it when there is one, and an optional Implications section). Use when the user wants to add one product-level requirement to an existing vault — "add a constraint that capture works offline", "record that nothing is published without approval", "pin down that members sign in with their organization's account" — and as the file-writing primitive that the `model-constraints` skill delegates to once a confirmed constraint set has been agreed. This skill owns the artifact shape; the parent `model-constraints` skill owns the conversation and the multi-constraint proposal. A constraint states what must hold for the person using the product, as a requirement they can observe — never an implementation decision (where data is stored, what syncs, hosting, vendors, protocols, libraries), which belongs in the code or the implementation issue, not the model.
---

# Create Constraint

Writes one constraint note to `<vault>/constraints/<Constraint statement>.md` with the canonical shape used across this design system. Self-contained: can be invoked directly by a user (`/create-constraint "<statement>"`) or delegated to by `model-constraints` once a confirmed constraint has been chosen.

## When to use

- The user names a single requirement to pin down: "add a constraint that capture has to work with no signal", "record that the person chooses when their files are sent to the AI".
- A parent skill (`model-constraints`) has confirmed a constraint set and needs to write each file.
- A research note's Decision sets a requirement the person can observe, and it needs capturing as a constraint (see [[create-research]]).
- The user is iterating in an existing vault and wants one more constraint captured quickly — typically reactive, when a specific requirement is being settled, not part of a bulk brainstorming pass.

Do **not** trigger from cold context where the user hasn't yet identified a vault or agreed on the constraint set — that's `model-constraints`'s job. This skill assumes those decisions are made.

Do **not** use this for functional boundaries (what a surface is and isn't responsible for) — that's [[create-vault]]'s Surface template.

Do **not** use this for implementation decisions: where data is stored, what syncs or is copied, hosting and deployment, vendors and services, protocols and libraries. If asked to record one ("add a constraint that files stay on the device", "record that we use MCP"), don't write it. Say it belongs in the code or the implementation issue, and offer to capture the requirement underneath if there is one. [[model-constraints]] has the full rule and the test for telling the two apart.

## Inputs

The caller (user or parent skill) provides:

1. **Vault path** — absolute path to the Obsidian vault root. If invoked directly without one, delegate to [[create-vault]] to resolve or create it.
2. **Constraint statement** — a short declarative sentence stating the requirement, sentence-case (capitalize only the first word and proper nouns/acronyms): `Capture works without a connection`, `Members sign in with their organization's account`. Used as the filename. Phrase it as a requirement the person can observe ("X must Y" / "X is Z"), never as a design description.
3. **Applies to** — `[[wiki links]]` to the functional notes (entities, jobs, performers, workflows, or surfaces) this constraint binds. The notes don't have to exist yet — link them anyway. If what it binds hasn't been modeled at all, the requirement can still be captured now with `applies_to` filled in later; a refinement pass (see `speck`) flags a constraint that still binds nothing.
4. **Boundary statement** — 1–3 sentences stating what must hold, as something the person using the product can do, see, or decide. Not how it's achieved.
5. **Rationale** — 1 or more sentences: why this constraint exists, the need or decision behind it.
6. *(Optional)* **Research** — `[[wiki link]]` to the research note(s) in `research/` whose findings this constraint rests on. Linked from the Rationale, not repeated in it.
7. *(Optional)* **Implications** — bullets of what the constraint rules in or out, in behaviour, for the notes it applies to. Omit the section if there's nothing beyond the boundary statement worth spelling out.
8. *(Optional)* **Open questions** — questions about this note's behaviour that nobody has answered yet, each with why it matters here and where it's tracked (an issue URL), if anywhere. Write the question only; never a guessed answer. [[model-research]] owns the rule for open questions.

If any required input is missing, ask the user before writing.

## Workflow

### 1. Ensure vault prerequisites

Delegate to [[create-vault]] with this vault path. It ensures `<vault>/constraints/` exists, `<vault>/Templates/Constraint.md` exists (writing it from its canonical template if missing, never overwriting an existing one), `<vault>/.obsidian/templates.json` points at `Templates/`, and `<vault>/.obsidian/graph.json` has a color group for the `constraint` tag. It's idempotent — safe to call even if the vault is already fully set up. **Do not duplicate that setup logic here.**

### 2. Write the constraint file

Write `<vault>/constraints/<Constraint statement>.md` with this shape:

```markdown
---
tags:
  - constraint
applies_to:
  - "[[Bound note]]"
  - "[[Another bound note]]"
---

<1–3 sentences stating what must hold for the person using the product, whatever it's built with: what they can do, see, or decide. Not how it's achieved.>

## Rationale

<Why this constraint exists — the need or decision behind it. If it rests on research, say so in a sentence and link it: See [[Research topic]].>

## Implications

- <What the constraint rules in or out, in behaviour, for the notes it applies to.>

## Open questions

- **<Optional. A question about this note's behaviour nobody has answered yet?>** <Why it matters here.> Tracked in <issue URL>. Delete the section if there are none.
```

Rules for filling it in:

- **`tags`** is always `[constraint]`. Never omit.
- **`applies_to`** — `[[wiki links]]`, written or not. If nothing can be named yet, omit the key rather than writing `applies_to: []`, and say so in the report.
- **Filename** — the constraint statement itself, sentence-case: `Capture works without a connection.md`, `Members sign in with their organization's account.md`. Never a generic label like `Sign-in Constraint.md` — the filename should be readable as the requirement on its own.
- **Boundary statement** — a requirement the person can observe, not a design. "Members sign in with their organization's account" is a constraint; "we'll use NextAuth with an OIDC provider" is an implementation detail that belongs in the code, not the model.
- **No implementation decisions anywhere in the note** — filename, boundary statement, Rationale, and Implications alike. Judge what each sentence decides, not which words it uses: "files stay on the device that added them" and "chats aren't synced" are storage and sync decisions in plain language. Implications is where these creep back in: "works without a connection" doesn't license "the app keeps a local copy".
- **Rationale** — the reason, in a sentence or two. If a research note holds the evidence, link it here rather than copying its findings in; the link is what lets someone questioning the constraint later find out why it exists. If the rationale cites evidence that has no research note yet, flag it — that's a candidate for [[create-research]].
- **Implications** — omit the whole section (not just leave it empty) if the boundary statement and rationale already say everything worth saying.
- **`## Open questions`** — omit the section if there are none. Each bullet is the question in bold, why it matters for this note, and "Tracked in <issue URL>." if it's tracked anywhere. Record what's unknown, not a guess at the answer: don't fill in findings, and don't shape the rest of the note around a likely answer. A question about where data is stored, what syncs, hosting, a vendor, or a protocol doesn't go here; it belongs in the implementation issue.
- **Don't overwrite** — if the file already exists, stop and ask the user whether to replace, merge, or skip.

### 3. Report

Print the path written, the notes it applies to (or that it binds nothing yet), the research note its Rationale links (if any), and any unresolved `[[wikilinks]]` (notes that don't yet exist — candidates for the relevant `create-*`/`model-*` skill, or for a refinement pass to resolve). If a linked research note's `informs` doesn't list this constraint yet, offer to add it so the link runs both ways.

The canonical `Templates/Constraint.md` body lives in [[create-vault]]'s Reference section — it's the single source of truth, so it isn't duplicated here.
