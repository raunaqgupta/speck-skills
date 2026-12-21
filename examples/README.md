# Examples

Each folder here is a complete Obsidian vault produced by following the Speck skills. Open a folder as a vault in Obsidian (**Open folder as vault**) to browse the notes and see the graph view color-coded by kind.

## `todo-app/`

A personal to-do app where tasks can be captured in the app or by forwarding an email, planned into a daily list, and given reminders.

| Kind | Notes |
| --- | --- |
| Entities | User, List, Task, Reminder |
| Jobs | Get a task out of my head; Decide what to do today; Make sure a deadline doesn't slip |
| Performers | The Capturer, The Planner |
| Surfaces | Todo App, Email Capture |
| Workflows | Sign up; Capture a task; Forward an email as a task; Plan today; Set a reminder |
| Constraints | Capture works without a connection |
| Research | When and where people capture tasks |

A few things it shows:

- **A job reached through two surfaces.** *Get a task out of my head* is delivered by both *Todo App* and *Email Capture*, with one workflow on each.
- **A workflow with no job.** *Sign up* has no `job` key, since signing up isn't something anyone hires the product to do.
- **A constraint the person can observe.** *Capture works without a connection* says what must hold for the person, and binds both *Todo App* and *Capture a task*. How the app manages it (where tasks are kept, how they sync) is an implementation decision, so it isn't in the vault.
- **Research behind a decision.** *When and where people capture tasks* holds the question, findings, and sources that led to offline capture. Its Decision points at the constraint, and the constraint's Rationale links back, so the evidence is one click from the requirement without being copied into it.
- **Open questions next to what they affect.** *Plan today* and *Decide what to do today* ask whether the today view should warn about overplanning, and the question about filing email into a List by its subject sits on both *Forward an email as a task* and *Email Capture*, since the answer changes both. Neither is answered: each says why it matters, with no guessed findings and no research note until someone investigates.
- **Transitions that match entity fields.** Every Transition in the workflow Steps tables names a field or state that exists on the entity's Fields table.
