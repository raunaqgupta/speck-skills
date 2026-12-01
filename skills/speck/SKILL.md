---
name: speck
description: Model an entire product end-to-end in one command — research, entities, jobs, performers, surfaces, workflows, and constraints — by sequencing the model-research, model-entities, model-jobs, model-performers, model-surfaces, model-workflows, and model-constraints skills in a sensible default order against a single vault, starting from any research the user brings so its findings feed every later layer, then running repeatable refinement passes that apply each skill's own cross-checks to catch gaps a single forward pass can't see (unresolved links, orphan entities no job touches, jobs no performer executes, a job reachable by two performer paths with only one surface, workflow transitions naming entity fields that don't exist, implementation vocabulary stranded in a functional note instead of pulled into a constraint, a research decision never captured as a constraint, a constraint citing research that has no note). Use when the user wants the full picture in one go rather than one layer at a time — "model this whole product", "let's fully map this app out", "set up the complete model for X: data, jobs, performers, surfaces, and workflows", "I want everything mapped, not just the entities". If the user only wants a single layer ("just the entities", "what jobs would this need?"), trigger that layer's own model-* skill directly instead — this skill is specifically for requests that span multiple or all layers at once.
---

# Speck

Runs the full modeling pipeline against one vault: a forward pass, then one or more refinement passes. The forward pass captures any research the user brings, then writes entities, then jobs, then performers, then surfaces, then workflows, then checks for constraints — each layer delegated to its own skill. That order is a sensible default, not a dependency: it puts evidence first so its findings can shape everything after it, and lets most links point at notes that already exist (jobs touch entities, performers execute jobs, surfaces deliver jobs to performers, workflows carry out jobs via performers on a surface, constraints bind onto any of the above and cite the research behind them). But any note can be written before the notes it links to — a link to a note that doesn't exist yet is just an unresolved link in Obsidian, and a refinement pass resolves it. The refinement passes go back over all seven layers using the cross-checks each `model-*` skill already defines, now that more of the model exists to check against — catching the gaps a single forward pass structurally can't see, like a workflow needing an entity field nothing proposed yet, a job whose Tasks sketch stayed thin until a workflow made it concrete, a research note whose `informs` can now be linked, implementation vocabulary sitting in a functional note that should have been pulled into a constraint, or a research decision that never made it into one. This skill sequences and reconciles; it doesn't own any layer's artifact shape or proposal logic itself.

## When to use

- The user describes a product and wants it modeled comprehensively, not one layer at a time: "model this whole product", "map out the full picture for a habit tracker", "I want the data model, jobs, performers, surfaces, and workflows all set up."
- The user has already modeled some layers and asks to fill in the rest: still trigger this skill, but see step 0 — it skips layers that are already substantially populated rather than re-proposing them.
- The user has already run `speck` (or modeled all layers manually) and wants it reconciled or double-checked: trigger this skill again — step 0 will find the model already populated and skip straight to step 8's refinement passes.

Do **not** trigger this for single-layer requests ("what entities would this need?", "let's define the performers") — those go to the specific `model-*` skill, which is more precisely scoped for that conversation.

## Workflow

### 0. Identify the vault once, and detect what's already there

Delegate to [[create-vault]] with no path (unless the user named one) to resolve a single vault path for this whole run. Every subsequent skill call below reuses that same path — none of them should re-run vault discovery.

If the resolved vault already has notes in one or more of `entities/`, `jobs/`, `performers/`, `surfaces/`, `workflows/`, tell the user which layers already have content and confirm whether to skip those and only run the empty ones, or re-propose additions on top of what's there. Don't silently skip or silently re-propose — ask.

Check `research/` and `constraints/` too, but treat them differently: report what's there if anything, but an empty `research/` or `constraints/` folder is not a gap the way an empty `entities/` folder would be — see steps 1 and 7.

If entities, jobs, performers, surfaces, and workflows all already have notes, there's nothing left to propose for those five — confirm with the user, then run step 1 only if the user has new research to bring, and otherwise skip straight to step 7. This is how re-running `speck` on an already-modeled vault turns into a reconciliation pass instead of redoing work.

The steps below are a default order, not a fixed one. If the user wants to start from jobs, jump back to add an entity while workflows are being proposed, or bring research in halfway through, follow them — every `create-*` skill can write a note whose links point at notes that don't exist yet, and step 8 resolves them.

### 1. Capture research

Delegate to [[model-research]], passing the resolved vault path (skip its own vault-discovery step 1 entirely). Research goes first so its findings can shape every layer after it. Like step 7, and unlike steps 2–6, don't propose a default research set — `model-research` exists to capture investigations that actually happened, not to brainstorm questions (see its own "Why this exists").

Instead: check whether the user brought or pointed at any real research — a GitHub issue or doc where something was investigated, an interview or support-ticket synthesis, a vendor or approach comparison, or evidence for *why* part of the product should be shaped a certain way. If they did, propose those research notes, confirm, and write them via `create-research`. Their `informs` links can point at notes that don't exist yet, or stay empty for now; step 8 links them once the notes they bear on exist. If nothing like that came up, say so plainly and move on — an empty `research/` folder is a healthy state, not something to fill preemptively.

Then carry the findings forward. In steps 2–7, use the research as input to each proposal, not as background: the entities it shows people dealing with; job situations, outcomes, and the four forces grounded in what was observed rather than guessed; performers the research shows acting differently; surfaces for the ways it shows people reaching for the product; workflow steps shaped around observed behaviour; and constraints for any Decision that commits to an implementation. When a proposal leans on a finding, say which research note it came from.

Research isn't confined to this step. If an investigation surfaces later — the user quotes an interview while jobs are being proposed, say — capture it via `create-research` at that point and carry it forward from there.

### 2. Model entities

Delegate to [[model-entities]], passing the resolved vault path. Propose the entity set, drawing on any research from step 1, confirm with the user, write each one via `create-entity`.

### 3. Model jobs

Delegate to [[model-jobs]], passing the resolved vault path. Propose the job set — referencing the entities from step 2, and grounding situations, outcomes, and forces in step 1's research where there is any — confirm with the user, write each one via `create-job`.

### 4. Model performers

Delegate to [[model-performers]], passing the resolved vault path. Propose performers for the jobs so far, confirm, write each one via `create-performer`.

### 5. Model surfaces

Delegate to [[model-surfaces]], passing the resolved vault path. Propose surfaces for the jobs and performers so far — which delivery boundary (web app, API, MCP server, ...) reaches each job, and for jobs reachable more than one way, one surface per path. Confirm, write each one via `create-surface`.

This step behaves like 2–4, not like steps 1 and 7's research and constraints checks: a product's surfaces are a small, fixed set decided together, early, the same way its entities or jobs are — propose a real batch here, don't defer to a reactive check.

Surfaces come before workflows by default because every workflow cites the surface it happens on. A workflow written first can still cite a surface that doesn't exist yet; step 8 flags it until it does.

### 6. Model workflows

Delegate to [[model-workflows]], passing the resolved vault path. Propose workflows for the jobs, performers, entities, and surfaces so far, confirm, write each one via `create-workflow`.

### 7. Check for constraints

Delegate to [[model-constraints]], passing the resolved vault path. This step is structurally different from steps 2–6 — don't propose a default constraint set the way entities or jobs get proposed. `model-constraints` exists specifically because constraints get captured reactively, one at a time, when a real implementation decision is made — not brainstormed in bulk (see its own "Why this exists").

Instead: check whether describing this product surfaced any real implementation commitment — a deployment mode ("this needs to run on-prem too"), an auth requirement ("has to delegate to the customer's own IDP"), a protocol choice ("AI clients only talk to this via MCP"), or similar — including the Decision of any research note from step 1, or captured since, that commits to an implementation. If it did, propose those specific constraints — linking each Rationale to its research note where there is one — confirm, and write them via `create-constraint`. If nothing implementation-specific came up in the conversation, say so plainly and move on — an empty `constraints/` folder at this point is the expected, healthy state, not something to fill preemptively.

### 8. Refinement passes: refine using what the model now reveals

Don't skip this step or treat it as optional busywork. Each `model-*` skill's own "Show the user what was created" step already defines a cross-check against the other layers, but on a single forward pass each check only ever runs once, immediately after its own layer, as a suggestion the user may never act on — it never gets revisited with what the *later* layers went on to reveal. This step is where that gets reconciled, using checks that already exist, not new logic invented here.

It's also where unresolved links get resolved. The forward pass is allowed to link to notes that don't exist yet; by now most of them should. For any link still unresolved, the fix is to write the missing note via its `create-*` skill, retarget the link to the note that does exist, or drop it.

Walk all seven layers again in the default order, but scoped only to what each check flags — this is a targeted patch pass, not a second full proposal round:

1. **Research** — per [[model-research]]'s cross-check: does any research note's `informs` or Decision link point at a note that still doesn't exist? Can any research note now be linked via `informs` to notes written since, or have its Decision point at the constraint or note that now captures it? Does any note in `informs` not reflect the research's Decision? Does any Decision commit to an implementation with no constraint behind it? List research notes marked "No decision yet" as open questions, and research not yet linked to anything as "available, not yet applied" — a prompt to reconsider it as the model grows, not a gap to close.
2. **Entities** — per [[model-jobs]]'s cross-check: any entity no job touches? Per [[model-workflows]]'s cross-check: any entity field a step's Transition needed that the Fields table doesn't have?
3. **Jobs** — per [[model-performers]]'s cross-check: any job with no performer executing it? Per [[model-workflows]]'s "Show what was created" step: any job whose `## Tasks` sketch stayed thin despite a workflow now elaborating it? Any job whose workflow was written before it, so its Tasks section never got the `See [[Workflow]]` line [[create-workflow]] adds?
4. **Performers** — any performer whose `main_job` target or `also_performs` link still doesn't resolve? (`main_job` itself is always present — [[create-performer]] won't write a performer without one — so flag an unresolved target, not a missing field.) Any performer whose `main_job` turned out to need splitting once a workflow made its steps concrete (two genuinely different executors hiding behind one job)?
5. **Surfaces** — per [[model-surfaces]]'s cross-check: any Provides entry naming a job that still doesn't exist? Any job reachable by more than one performer path with only one surface covering it? Any two surfaces' Not Responsible For sections leaving a gap neither claims?
6. **Workflows** — any job, performer, or surface that clearly needs a workflow and still has none? Any workflow whose `surface`, `job`, or `performer` link still doesn't resolve?
7. **Constraints** — per [[model-constraints]]'s cross-check: does any entity, job, performer, surface, or workflow note's prose use implementation vocabulary (deployment, protocol, auth mechanism, database, hashing, transport) that should have been pulled out into a constraint instead? Does any existing constraint's `applies_to` reference a note that still doesn't exist, or duplicate ground another constraint already covers? Per [[model-research]]'s cross-check: is there a constraint whose Rationale cites research ("customers told us", "the benchmark showed", a link to an issue thread) with no research note behind it, or a research note it doesn't link back to?

Present the findings as one consolidated list grouped by layer, and confirm with the user before applying any of it — a flagged gap isn't automatically a bug. A support job genuinely having no performer, plumbing genuinely having no job, a product genuinely having only one surface, a research note whose decision is still open, research kept for later that doesn't bear on the model yet, or a product genuinely having no implementation commitments worth constraining yet, are valid outcomes the checks will still flag; don't "fix" what the user confirms is intentional. If skip-confirmation mode is active (see Rules below), still present the full findings list first — that part never goes silent — then proceed straight to applying the fixes instead of waiting for a reply, the same show-then-act rule the forward pass uses in each layer's proposal step.

For each confirmed refinement, delegate back to the specific skill that owns that layer — add a field via [[create-entity]] (editing the existing note, not rewriting it), add a job via [[create-job]], add a surface via [[create-surface]], capture missing research or link existing research via [[create-research]], pull implementation vocabulary or an uncaptured research decision out into a new note via [[create-constraint]], and so on.

Then run the checks again. One fix often reveals another — a new job needs a performer, a newly linked research note shows a force that no longer holds — so refinement passes can be repeated across all seven layers until the checks come back clean or the user is satisfied. Every pass shows its findings before applying them, the same as the first. Don't loop without the user: under the default, ask before starting another pass; under skip-confirmation mode, only start another pass if the last one changed something, and stop once a pass turns up nothing new or only findings the user has already called intentional. The user can always stop early, and can run `speck` again later to pick up where this left off.

### 9. Report

Summarize what was created across all seven layers — counts per kind and the vault path — plus anything skipped in step 0, anything refined in step 8 and how many passes it took, and any links still unresolved. If step 1 found no research or step 7 found no constraints worth capturing, say that plainly rather than omitting the layer from the summary. List any research still marked "available, not yet applied", so it's there to reconsider next time.

## Rules

- **Never collapse the confirmations by default.** Each layer, and each refinement pass, proposes before writing unless the user has explicitly opted into skip-confirmation mode — see the Skip-confirmation mode note in each `model-*` skill's proposal step. This skill doesn't define its own version of that opt-out; it passes the user's instruction through to whichever layer it delegates to next, and applies the same rule to its own step 8.
- **Order is a default, not a dependency.** No layer has to exist before another can be written. Follow the user if they want a different order or want to revisit an earlier layer mid-run, and let step 8 resolve whatever links were left pointing at notes that didn't exist yet.
- **An unscoped opt-out is global; a scoped one isn't.** "Don't ask for confirmation" with no layer named applies to every remaining call in this run, through every pass of step 8. "Skip it for jobs" applies only to the jobs layer — every other layer still proposes and waits.
- **Skip-confirmation mode changes when writing happens, not what gets shown.** Steps 1–7's proposals (or, for steps 1 and 7, their finding of nothing to propose) and each step 8 pass's findings are always presented first; the mode only removes the blocking wait for a reply before acting on them. It never goes silent until the final report.
- **Respect a mid-pipeline stop, independent of skip-confirmation mode.** If the user says "just entities and jobs for now" — during step 0 or after any layer completes — stop there instead of forcing every layer and the refinement passes. Skipping the wait on each layer's proposal says nothing about how many layers to run; they're separate instructions and don't imply each other.
- **A flagged gap is a question, not an automatic edit — surfaced the same way under either mode.** Every refinement pass shows its findings before touching anything. Under the default it then waits for confirmation; under skip-confirmation mode it proceeds straight to applying them. Either way, don't silently delete orphan entities, silently invent a performer to fill a hole, or silently invent research nobody did or a constraint nothing actually constrains, without the finding having been visible first.
- **Don't rewrite any layer's artifact shape, proposal heuristics, or cross-check logic inline here.** Those belong to `model-entities` / `model-jobs` / `model-performers` / `model-surfaces` / `model-workflows` / `model-research` / `model-constraints` respectively — this skill only re-invokes them at a point in time (after more of the model exists) when their checks have more to work with.
- **Research and constraints don't get a forward-pass default; surfaces do.** Steps 2–6 propose real content because a product almost always has entities, jobs, performers, surfaces, and workflows worth sketching immediately. Steps 1 and 7 are different by design — see their own text — and finding nothing to propose there is a normal outcome, not a skipped step.
