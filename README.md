# Speck skills

A collection of skills to create, and refine interconnected building blocks to design products. It utilizes and combines ideas from the jobs-to-be-done framework, domain-driven design, and ontologies.

Speck skills can be installed with any AI provider, and are best consumed using Obsidian.

![The todo-app example vault open in Obsidian: notes grouped by kind in the file explorer, and the graph view showing how entities, jobs, performers, surfaces, workflows, constraints, and research link to each other](https://cdn.raunaqgupta.com/github/raunaqgupta/speck-skills/2026-11-17-7d630417-bd51-4add-a05b-c5afbbbd891e.webp)

*The [todo-app example](examples/todo-app/) open in Obsidian. Each kind of note gets its own folder and graph color, and the graph view shows how they link together.*

## Installation

This repo is packaged as a **Claude Code plugin** (`.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` at the root). That's the fully-supported install path. Claude Desktop can run it too, via the same plugin marketplace — see caveats below.

### Claude Code (CLI or IDE extension)

1. Add this repo as a plugin marketplace:
   ```
   /plugin marketplace add raunaqgupta/speck-skills
   ```
   This clones the repo and registers a marketplace named `speck` (the `name` field in `marketplace.json`, not the GitHub repo name — they differ).
2. Install the plugin from that marketplace:
   ```
   /plugin install speck@speck
   ```
   (`<plugin-name>@<marketplace-name>`, both `speck` for this repo's manifests.)
3. Verify it installed and see all 16 skills registered:
   ```
   /plugin list
   ```
4. Skills trigger automatically in conversation once installed — no further setup. Restart Claude Code if a skill doesn't seem to be picked up.

To update later: `/plugin marketplace update` pulls the latest commit, then reinstall if a new version is pinned.

### Claude Desktop

Claude Desktop supports plugins two ways, and this repo only cleanly supports one of them:

- **Plugin marketplace (works as-is).** Add this repo as a marketplace via **Plugins & skills → Add marketplace** (choose GitHub repo or Git URL, pointing at `raunaqgupta/speck-skills`), then install the plugin from it — any individual user can do this from the app, no admin required. An admin can additionally provision it org-wide via the `allowedPluginMarketplaces` managed-config key, which pins it centrally and auto-installs it for everyone; if both exist, the admin-configured entry takes precedence. Either way it uses the same `marketplace.json` as the Claude Code path above, so no repackaging needed.
- **Per-user skill upload (needs rework first — don't attempt as-is).** Claude.ai/Desktop's own **Settings → Capabilities → Skills** flow lets you zip an individual skill folder and upload it, but it caps the `description` frontmatter field at 200 characters. Every `SKILL.md` in this repo is written for Claude Code, which has no such cap — descriptions here run roughly 600–1,450 characters, tuned for precise auto-triggering. Uploading `skills/<name>/` as-is will fail Claude.ai's validation. Shortening every description to fit would lose most of the triggering nuance, so this isn't recommended over the marketplace path above.

## Usage

Once installed, use naturally in conversation:

- "I want to build a habit tracker — let's model the whole thing." (any research you bring first, then entities, jobs, performers, surfaces, workflows, and constraints, then refinement passes)
- "I want to build a habit tracker — let's model the entities." (just this one layer)
- "Start a model from this codebase." (reads the code, README, docs, and issues, then proposes the same layers)
- "Model just the booking part of this repo for now."
- "What job is this product doing for the user?"
- "Who actually performs this job?"
- "Walk through the steps of the login flow as a workflow."
- "Add a Notification entity to the vault at ~/projects/my-app."
- "Save the findings from issue #12 as research, and capture the requirement it led to as a constraint."
- "We don't know yet which case files can change which parts of a case. Record that as an open question."

Speck will propose a set, confirm with you, then write the notes.

### Starting from an existing codebase

A product that's already built can get its first model from its code. Speck reads the code and what documents it, and proposes notes one layer at a time, saying what each one came from. Code shows what a product does, not what it was meant to do or who it's for, so Speck asks you about anything that looks unclear or like a mistake, and about the jobs people hire the product for and who does them. Questions you can't answer yet are kept as open questions on the notes they affect. You can start with one part of the product and add the rest later.

## Examples

[`examples/todo-app/`](examples/todo-app/) is a complete vault for a to-do app, with notes for all seven layers. See [`examples/README.md`](examples/README.md) for what it covers.

## Skills

The model records behaviour: what people can do, see, and decide. Implementation decisions — where data is stored, what syncs, hosting, vendors, protocols — belong in your code and issues, so no skill writes them into any layer, constraints included. The one exception is a research note, which can record what an investigation picked.

A question nobody has answered yet isn't a layer of its own. It's recorded in an `## Open questions` section on the entity, job, performer, surface, workflow, or constraint notes it affects, so it sits next to the behaviour that depends on it.

**`speck`** — Models a whole product in one command, from an idea or from an existing codebase. A forward pass starts from any research you bring, then models entities, jobs, performers, surfaces, workflows, and constraints, each layer delegated to its own skill below with a propose-and-confirm round per layer, and the research's findings used as input throughout. That order is a sensible default, not a requirement: any note can link to notes that don't exist yet. Refinement passes then apply each skill's own cross-checks to the growing model, repeated until they come back clean or you're satisfied — resolving links to notes written since, and catching gaps like a missing entity field, a thin job sketch that only became visible once workflows made things concrete, a job reachable two ways with only one surface covering it, an implementation decision recorded anywhere in the model (where data is stored, what syncs, a vendor, a protocol), or a requirement from research that never became a constraint. Each pass also lists every open question with the notes it affects. Use for "model this whole product" requests; use a single `model-*` skill directly when you only want one layer.

**`model-entities`** — Model the core nouns of a product (User, Task, Project, etc.) as linked entity notes in an Obsidian vault. Each note describes fields, relations, and invariants. Relations use `[[wiki links]]` so the vault becomes a clickable, graph-viewable schema.

**`model-jobs`** — Model the jobs users hire the product to do, using the Christensen JTBD framework: situation, outcome, the four forces (push, pull, habit, anxiety), and the entities each job touches. Jobs link to entities so the same vault holds both _what_ the product is and _why_ anyone would use it.

**`model-performers`** — Model the functional roles who execute those jobs — the performer, defined by the act and explicitly separated from adjacent roles (buyer, approver, reviewer), not by demographics.

**`model-surfaces`** — Model the product's delivery surfaces (a web app, an API, an AI assistant integration) as boundary notes — what each is and isn't responsible for, and which jobs it delivers to which performers. Like entities/jobs/performers/workflows and unlike constraints, a product's surfaces are a small, fixed set proposed together, early — usually before workflows, since every workflow note cites the surface it happens on.

**`model-workflows`** — Model the concrete interaction sequences (steps, screens, entity-state transitions) that carry out a job — or that stand alone with no job behind them, like routine login. This is the *how*, kept separate from the job's *why*.

**`model-constraints`** — Model the requirements the product must always honor, as the person using it would observe them ("capture works without a connection"), as constraint notes, each a list of rules with what follows from each nested below it, linked via `applies_to` to the functional notes it binds. Like research and unlike the other five layers, constraints are captured reactively, one or a few at a time as real requirements get settled, not brainstormed in bulk.

**`model-research`** — Save the research behind the model — the question investigated, findings, sources, and the decision that came out of it — as research notes. Each note is a synthesis that answers one question; raw interview notes and transcripts are cited as sources, not saved as notes. A note can link via `informs` to the entity/job/performer/surface/workflow/constraint notes it bears on, including ones not written yet, or to nothing yet if it's kept for later, and has an optional `source` pointing back at where it started (e.g. a GitHub issue). Evidence lives here; a requirement it leads to is captured as a constraint (whose Rationale links back), and a functional change in the note it affects, while a choice of implementation stays in the research note. Captured reactively, when an investigation actually happens, and first in `speck` so its findings shape the rest of the model. Also owns open questions: something about the product's behaviour nobody has investigated yet is recorded, with no findings, in an `## Open questions` section on each note it affects (the question, why it matters, and the issue tracking it, if any). Once it's answered, it becomes a research note and leaves those notes.

**`create-entity`** / **`create-job`** / **`create-performer`** / **`create-surface`** / **`create-workflow`** / **`create-constraint`** / **`create-research`** — Primitives for writing a single note of each kind. Called by the modeling skills above, or directly when adding one artifact to an existing vault. A note's links can point at notes that haven't been written yet.

**`create-vault`** — Resolves or creates the vault every other skill depends on: finds an already-open, user-named, in-repo, or pre-existing standalone vault, or bootstraps a new one (the seven kind folders, all `Templates/*.md` files, `.obsidian/templates.json`, `.obsidian/graph.json` color groups). The single place this logic lives — every other skill delegates here rather than to each other, so none of them implicitly depends on another having run first. Idempotent, and called automatically before any skill's first write — you normally never invoke it directly.
