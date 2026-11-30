---
name: speck
description: Model an entire product end-to-end in one command — entities, jobs, performers, surfaces, workflows, research, and constraints — by sequencing the model-entities, model-jobs, model-performers, model-surfaces, model-workflows, model-research, and model-constraints skills in dependency order against a single vault, then running a second pass that applies each skill's own cross-checks against the now-complete model to catch gaps the forward-only first pass couldn't see (orphan entities no job touches, jobs no performer executes, a job reachable by two performer paths with only one surface, workflow transitions naming entity fields that don't exist, thin Tasks sketches a workflow has since elaborated, implementation vocabulary stranded in a functional note instead of pulled into a constraint, a research decision never captured as a constraint, a constraint citing research that has no note). Use when the user wants the full picture in one go rather than one layer at a time — "model this whole product", "let's fully map this app out", "set up the complete model for X: data, jobs, performers, surfaces, and workflows", "I want everything mapped, not just the entities". If the user only wants a single layer ("just the entities", "what jobs would this need?"), trigger that layer's own model-* skill directly instead — this skill is specifically for requests that span multiple or all layers at once.
---

# Speck

Runs the full modeling pipeline against one vault in two passes. The first pass writes entities, then jobs, then performers, then surfaces, then workflows, then checks for research, then for constraints — each layer delegated to its own skill, in the dependency order that lets later layers reference earlier ones (jobs touch entities, performers execute jobs, surfaces deliver jobs to performers, workflows carry out jobs via performers and cite the surface they happen on, research informs any of the above, constraints bind onto any of the above and cite the research behind them). The second pass goes back over all seven layers using the cross-checks each `model-*` skill already defines, now that the full model exists to check against — catching the gaps a strictly-forward pass structurally can't see, like a workflow needing an entity field nothing proposed yet, a job whose Tasks sketch stayed thin until a workflow made it concrete, implementation vocabulary sitting in a functional note that should have been pulled into a constraint, or a research decision that never made it into one. This skill sequences and reconciles; it doesn't own any layer's artifact shape or proposal logic itself.

## When to use

- The user describes a product and wants it modeled comprehensively, not one layer at a time: "model this whole product", "map out the full picture for a habit tracker", "I want the data model, jobs, performers, surfaces, and workflows all set up."
- The user has already modeled some layers and asks to fill in the rest: still trigger this skill, but see step 0 — it skips layers that are already substantially populated rather than re-proposing them.
- The user has already run `speck` (or modeled all layers manually) and wants it reconciled or double-checked: trigger this skill again — step 0 will find the model already populated and skip straight to step 8's second pass.

Do **not** trigger this for single-layer requests ("what entities would this need?", "let's define the performers") — those go to the specific `model-*` skill, which is more precisely scoped for that conversation.

## Workflow

### 0. Identify the vault once, and detect what's already there

Delegate to [[create-vault]] with no path (unless the user named one) to resolve a single vault path for this whole run. Every subsequent skill call below reuses that same path — none of them should re-run vault discovery.

If the resolved vault already has notes in one or more of `entities/`, `jobs/`, `performers/`, `surfaces/`, `workflows/`, tell the user which layers already have content and confirm whether to skip those and only run the empty ones, or re-propose additions on top of what's there. Don't silently skip or silently re-propose — ask.

Check `research/` and `constraints/` too, but treat them differently: report what's there if anything, but an empty `research/` or `constraints/` folder is not a gap the way an empty `entities/` folder would be — see steps 6 and 7.

If entities, jobs, performers, surfaces, and workflows all already have notes, there's nothing left to propose for those five — confirm with the user, then skip straight to step 6. This is how re-running `speck` on an already-modeled vault turns into a reconciliation pass instead of redoing work.

### 1. Model entities

Delegate to [[model-entities]], passing the resolved vault path (skip its own vault-discovery step 1 entirely). Propose the entity set, confirm with the user, write each one via `create-entity`.

Do not proceed to step 2 until this layer is confirmed and written — jobs reference these entities.

### 2. Model jobs

Delegate to [[model-jobs]], passing the resolved vault path. Propose the job set — referencing the entities just confirmed — confirm with the user, write each one via `create-job`.

### 3. Model performers

Delegate to [[model-performers]], passing the resolved vault path. Propose performers for the confirmed jobs, confirm, write each one via `create-performer`.

### 4. Model surfaces

Delegate to [[model-surfaces]], passing the resolved vault path. Propose surfaces for the confirmed jobs and performers — which delivery boundary (web app, API, MCP server, ...) reaches each job, and for jobs reachable more than one way, one surface per path. Confirm, write each one via `create-surface`.

This step behaves like 1–3, not like steps 6 and 7's research and constraints checks: a product's surfaces are a small, fixed set decided together, early, the same way its entities or jobs are — propose a real batch here, don't defer to a reactive check.

Do not proceed to step 5 until this layer is confirmed and written — every workflow cites the surface it happens on.

### 5. Model workflows

Delegate to [[model-workflows]], passing the resolved vault path. Propose workflows for the confirmed jobs, performers, entities, and surfaces, confirm, write each one via `create-workflow`.

### 6. Check for research

Delegate to [[model-research]], passing the resolved vault path. Like step 7, and unlike steps 1–5, don't propose a default research set — `model-research` exists to capture investigations that actually happened, not to brainstorm questions (see its own "Why this exists").

Instead: check whether describing this product surfaced any real research — the user pointed at a GitHub issue or doc where something was investigated, quoted interview or support findings, compared vendors or approaches, or explained *why* a part of the model is shaped the way it is by citing evidence. If it did, propose those research notes, linking each via `informs` to the notes from steps 1–5 it bears on, confirm, and write them via `create-research`. If nothing like that came up, say so plainly and move on — an empty `research/` folder is a healthy state, not something to fill preemptively.

Research comes before constraints on purpose: a research note's Decision is often an implementation commitment, and capturing the research first means step 7 can write that constraint with a Rationale that links back to it, rather than restating the evidence.

### 7. Check for constraints

Delegate to [[model-constraints]], passing the resolved vault path. This step is structurally different from steps 1–5 — don't propose a default constraint set the way entities or jobs get proposed. `model-constraints` exists specifically because constraints get captured reactively, one at a time, when a real implementation decision is made — not brainstormed in bulk (see its own "Why this exists").

Instead: check whether describing this product surfaced any real implementation commitment — a deployment mode ("this needs to run on-prem too"), an auth requirement ("has to delegate to the customer's own IDP"), a protocol choice ("AI clients only talk to this via MCP"), or similar — including the Decision of any research note from step 6 that commits to an implementation. If it did, propose those specific constraints — linking each Rationale to its research note where there is one — confirm, and write them via `create-constraint`. If nothing implementation-specific came up in the conversation, say so plainly and move on — an empty `constraints/` folder at this point is the expected, healthy state, not something to fill preemptively.

### 8. Second pass: refine using what the full model now reveals

Don't skip this step or treat it as optional busywork. Each `model-*` skill's own "Show the user what was created" step already defines a cross-check against its upstream layers, but on a single forward pass each check only ever runs once, immediately after its own layer, as a suggestion the user may never act on — it never gets revisited with what the *later* layers went on to reveal. This step is where that gets reconciled, using checks that already exist, not new logic invented here.

Now that the model exists, walk all seven layers again in the same order, but scoped only to what each check flags — this is a targeted patch pass, not a second full proposal round:

1. **Entities** — per [[model-jobs]]'s cross-check: any entity no job touches? Per [[model-workflows]]'s cross-check: any entity field a step's Transition needed that the Fields table doesn't have?
2. **Jobs** — per [[model-performers]]'s cross-check: any job with no performer executing it? Per [[model-workflows]]'s "Show what was created" step: any job whose `## Tasks` sketch stayed thin despite a workflow now elaborating it?
3. **Performers** — any performer whose `main_job` turned out to need splitting once a workflow made its steps concrete (two genuinely different executors hiding behind one job)?
4. **Surfaces** — per [[model-surfaces]]'s cross-check: any job reachable by more than one performer path with only one surface covering it? Any two surfaces' Not Responsible For sections leaving a gap neither claims?
5. **Workflows** — any job, performer, or surface that clearly needs a workflow and still has none?
6. **Research** — per [[model-research]]'s cross-check: does any research note's `informs` reference a note that doesn't exist, or a note that doesn't reflect the research's Decision? Any research note marked "No decision yet" worth listing as an open question?
7. **Constraints** — per [[model-constraints]]'s cross-check: does any entity, job, performer, surface, or workflow note's prose use implementation vocabulary (deployment, protocol, auth mechanism, database, hashing, transport) that should have been pulled out into a constraint instead? Does any existing constraint's `applies_to` reference a note that doesn't exist, or duplicate ground another constraint already covers? Per [[model-research]]'s cross-check: is there a research note whose Decision is an implementation commitment that was never captured as a constraint? Is there a constraint whose Rationale cites research ("customers told us", "the benchmark showed", a link to an issue thread) with no research note behind it, or a research note it doesn't link back to?

Present the findings as one consolidated list grouped by layer, and confirm with the user before applying any of it — a flagged gap isn't automatically a bug. A support job genuinely having no performer, plumbing genuinely having no job, a product genuinely having only one surface, a research note whose decision is still open, or a product genuinely having no implementation commitments worth constraining yet, are valid outcomes the checks will still flag; don't "fix" what the user confirms is intentional. If skip-confirmation mode is active (see Rules below), still present the full findings list first — that part never goes silent — then proceed straight to applying the fixes instead of waiting for a reply, the same show-then-act rule the forward pass uses in each layer's proposal step.

For each confirmed refinement, delegate back to the specific skill that owns that layer — add a field via [[create-entity]] (editing the existing note, not rewriting it), add a job via [[create-job]], add a surface via [[create-surface]], capture missing research via [[create-research]], pull implementation vocabulary or an uncaptured research decision out into a new note via [[create-constraint]], and so on. Run this pass once; if the user wants to iterate further after seeing the result, they can just run `speck` again rather than looping automatically here.

### 9. Report

Summarize what was created across all seven layers — counts per kind and the vault path — plus anything skipped in step 0 and anything refined in step 8. If step 6 found no research or step 7 found no constraints worth capturing, say that plainly rather than omitting the layer from the summary.

## Rules

- **Never collapse the confirmations by default.** Each layer, and the second pass, proposes before writing unless the user has explicitly opted into skip-confirmation mode — see the Skip-confirmation mode note in each `model-*` skill's proposal step. This skill doesn't define its own version of that opt-out; it passes the user's instruction through to whichever layer it delegates to next, and applies the same rule to its own step 8.
- **An unscoped opt-out is global; a scoped one isn't.** "Don't ask for confirmation" with no layer named applies to every remaining call in this run, through step 8. "Skip it for jobs" applies only to the jobs layer — every other layer still proposes and waits.
- **Skip-confirmation mode changes when writing happens, not what gets shown.** Steps 1–7's proposals (or, for steps 6 and 7, their finding of nothing to propose) and step 8's findings are always presented first; the mode only removes the blocking wait for a reply before acting on them. It never goes silent until the final report.
- **Respect a mid-pipeline stop, independent of skip-confirmation mode.** If the user says "just entities and jobs for now" — during step 0 or after any layer completes — stop there instead of forcing every layer and the second pass. Skipping the wait on each layer's proposal says nothing about how many layers to run; they're separate instructions and don't imply each other.
- **A flagged gap is a question, not an automatic edit — surfaced the same way under either mode.** The second pass always shows its findings before touching anything. Under the default it then waits for confirmation; under skip-confirmation mode it proceeds straight to applying them. Either way, don't silently delete orphan entities, silently invent a performer to fill a hole, or silently invent research nobody did or a constraint nothing actually constrains, without the finding having been visible first.
- **Don't rewrite any layer's artifact shape, proposal heuristics, or cross-check logic inline here.** Those belong to `model-entities` / `model-jobs` / `model-performers` / `model-surfaces` / `model-workflows` / `model-research` / `model-constraints` respectively — this skill only re-invokes them at a point in time (after the full model exists) when their checks have more to work with.
- **Research and constraints don't get a forward-pass default; surfaces do.** Steps 1–5 propose real content because a product almost always has entities, jobs, performers, surfaces, and workflows worth sketching immediately. Steps 6 and 7 are different by design — see their own text — and finding nothing to propose there is a normal outcome, not a skipped step.
