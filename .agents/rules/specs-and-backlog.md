# Specs and the backlog

Applies when writing a spec (`spec-task`, `interview-to-spec`), parking a task (`park`), or drawing a visual of a task (`visualize`, `mermaid-visualize`). On `dev` the only documentation tree is the task queue in `docs/backlog/` (see [git-workflow.md](git-workflow.md) §A), so all of it lands there.

## Where things live

- **MUST** — a spec is a folder `docs/backlog/<slug>/` whose index is `README.md`, like the specs already in the queue, and it gets a row in the queue index, `docs/backlog/README.md`. An item nothing links to is an item nobody picks up — and the Markdown gate fails on it.
- **MUST** — a parked task is a card `docs/backlog/<slug>.md` with its own row in the same index. When the task already has a spec folder, the index keeps one row: the folder's, with its status set to parked and a link to the card.
- **MUST** — a visual lives inside the spec folder it belongs to. `docs/visuals/` or any other new tree under `docs/` is rejected by `branch-guard` on this branch.
- A spec is a queue item, not an implementation contract: the code stays the source of truth, and the folder leaves the queue once the work lands (see the queue index).

## What a spec covers

- **PREFER** — name whose problem it is: the operator running `worc`, an agent executing a node, or a maintainer of this repository.
- **PREFER** — flag every versioned surface the task touches: the `config.yaml` schema, `state.db`, the flow schema, task-file fields, the `.worc/` layout, the packaged operator guide.
- **PREFER** — shape `design.md` around what changes here: the layers touched, control flow and state, data and stored shapes, the provider and prompt surface, failure classes and routing, security and isolation, cross-platform behaviour, observability, tests, and the impact on docs.
- **PREFER** — order the plan by dependency (schema and state before the code that reads them, a provider adapter before the flow that routes to it, the engine before the packaged flow that uses it); each phase leaves the suite green and the docs synced, and is one commit.
