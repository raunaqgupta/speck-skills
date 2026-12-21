---
name: create-surface
description: Write a single surface note into an Obsidian vault's `surfaces/` folder, using the canonical surface shape (frontmatter `tags: [surface]`, `kind: product` or `service`, optional `consumes`/`consumed_by` links, a prose boundary description, a Not Responsible For section, and a Provides section naming the jobs it delivers to which performers). Use when the user wants to add one delivery surface to an existing vault — "add a surface for the mobile app", "define the CLI as a surface", "what's the API's boundary as a surface" — and as the file-writing primitive that the `model-surfaces` skill delegates to once a confirmed surface set has been agreed. This skill owns the artifact shape; the parent `model-surfaces` skill owns the conversation and the multi-surface proposal. A surface is a functional boundary — what it's responsible for and who it serves — never an implementation decision (where data is stored, what syncs, hosting, vendors, protocols), which belongs in the code, not the model.
---

# Create Surface

Writes one surface note to `<vault>/surfaces/<SurfaceName>.md` with the canonical shape used across this design system. Self-contained: can be invoked directly by a user (`/create-surface "<Name>"`) or delegated to by `model-surfaces` once a confirmed surface has been chosen.

## When to use

- The user names a single delivery surface to define: "add the mobile app as a surface", "define the CLI's boundary".
- A parent skill (`model-surfaces`) has confirmed a surface set and needs to write each file.
- The user is iterating in an existing vault and wants one more surface stood up quickly.

Do **not** trigger from cold context where the user hasn't yet identified a vault or agreed on the surface set — that's `model-surfaces`'s job. This skill assumes those decisions are made.

Do **not** use this for implementation decisions (deployment mode, protocol choice, auth mechanism, where data is stored, what syncs). Those belong in the code or the implementation issue, not in this note or in a constraint. A requirement the person can observe that also binds other notes ("capture works without a connection") is a [[create-constraint]] note bound to this surface via `applies_to`. Likewise, the evidence behind a surface boundary (why the API exists, what clients were found to need) goes in a [[create-research]] note that `informs` this surface, not into the boundary prose.

## Inputs

The caller (user or parent skill) provides:

1. **Vault path** — absolute path to the Obsidian vault root. If invoked directly without one, delegate to [[create-vault]] to resolve or create it.
2. **Surface name** — a short noun phrase naming the delivery surface: `Speck Web App`, `Public API`, `AI Assistant Integration`. Used as the filename. Name it for who or what comes through it, not the protocol it speaks.
3. **Kind** — `product` (serves the end user directly, human-facing) or `service` (serves other clients or surfaces — an API, an integration point).
4. **Boundary description** — 2–3 sentences: what this surface is responsible for, and — if it has consumers other than the end user — the job it does for them.
5. **Not responsible for** — 1 or more bullets naming adjacent concerns this surface explicitly does *not* own, each with a one-line pointer to whichever surface or note does own it. Every surface needs at least one of these once a second surface exists to be confused with — a lone surface in a vault may have nothing to exclude yet.
6. **Provides** — bullets, each `[[Job]] — for <performer>`, naming which jobs this surface delivers to which performer. The jobs and performers don't have to exist as notes yet — link them anyway, and a refinement pass (see `speck`) resolves them. If they haven't been named at all yet, Provides can be filled in later; a surface that still provides nothing by then is worth questioning.
7. *(Optional)* **Consumes** / **Consumed by** — `[[wiki links]]` to other surfaces this one calls, or is called by. Omit both if this surface only serves end users directly.
8. *(Optional)* **Open questions** — questions about this note's behaviour that nobody has answered yet, each with why it matters here and where it's tracked (an issue URL), if anywhere. Write the question only; never a guessed answer. [[model-research]] owns the rule for open questions.

If any required input is missing, ask the user before writing.

## Workflow

### 1. Ensure vault prerequisites

Delegate to [[create-vault]] with this vault path. It ensures `<vault>/surfaces/` exists, `<vault>/Templates/Surface.md` exists (writing it from its canonical template if missing, never overwriting an existing one), `<vault>/.obsidian/templates.json` points at `Templates/`, and `<vault>/.obsidian/graph.json` has a color group for the `surface` tag. It's idempotent — safe to call even if the vault is already fully set up. **Do not duplicate that setup logic here.**

### 2. Write the surface file

Write `<vault>/surfaces/<SurfaceName>.md` with this shape:

```markdown
---
tags:
  - surface
kind: product
consumes:
  - "[[ ]]"
consumed_by:
  - "[[ ]]"
---

<2–3 sentences: what this surface is responsible for — its boundary — and, if it has consumers other than the end user, the job it does for them.>

## Not responsible for

- **<Adjacent concern>** — owned by [[OtherSurface]] instead.

## Provides

- [[Job sentence]] — for <performer>

## Open questions

- **<Optional. A question about this note's behaviour nobody has answered yet?>** <Why it matters here.> Tracked in <issue URL>. Delete the section if there are none.
```

Rules for filling it in:

- **`tags`** is always `[surface]`. Never omit.
- **`kind`** — `product` or `service`. A surface with no other clients calling it is almost always `product`; a surface other surfaces or AI clients call into is `service`.
- **`consumes`** / **`consumed_by`** — omit either key entirely if empty, not `consumes: []`. Most surfaces in a small product have neither.
- **Filename** — the surface's own name, title-case noun phrase: `Speck Web App.md`, `AI Assistant Integration.md`. Not a generic label like `Web Surface.md`.
- **Boundary description** — a functional boundary, not an implementation decision, and not a record of the research behind it. "The AI-facing integration surface" is a boundary; "runs on Fastify over WebSockets" is an implementation detail that belongs in the code, not the model.
- **Behaviour, never implementation decisions** — in the boundary, Not responsible for, and Provides alike. "Case files stay on the device" and "chats aren't synced to the account" are storage and sync decisions even with no technical term in them; "where a paralegal adds and reads case files" is a boundary. Judge what a sentence decides, not which words it uses, and don't move it to a constraint instead; it belongs in the code or the implementation issue. [[model-constraints]] has the full rule.
- **Not responsible for** — only list concerns a reader might actually attribute to this surface by mistake. Point at the surface or note that actually owns each one.
- **Provides** — every entry names a job (`[[wiki link]]`) and the performer it's delivered to. Name jobs the product actually serves, not ones invented to fill the list. If the job's note isn't written yet, link it anyway, note it as unresolved, and optionally offer `model-jobs`.
- **`## Open questions`** — omit the section if there are none. Each bullet is the question in bold, why it matters for this note, and "Tracked in <issue URL>." if it's tracked anywhere. Record what's unknown, not a guess at the answer: don't fill in findings, and don't shape the rest of the note around a likely answer. A question about where data is stored, what syncs, hosting, a vendor, or a protocol doesn't go here; it belongs in the implementation issue.
- **Don't overwrite** — if the file already exists, stop and ask the user whether to replace, merge, or skip.

### 3. Report

Print the path written, the jobs it provides (and to which performers), what it's explicitly not responsible for, and any unresolved `[[wikilinks]]` (jobs or performers that don't yet exist — candidates for `model-jobs` or `model-performers`, or for a refinement pass to resolve).

The canonical `Templates/Surface.md` body lives in [[create-vault]]'s Reference section — it's the single source of truth, so it isn't duplicated here.
