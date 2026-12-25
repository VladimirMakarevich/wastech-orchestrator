# AGENTS.md — instructions for coding agents in this repository

You are working on **wastech-orchestrator** — an orchestrator that launches coding agents (Claude Code / Codex) to carry out development — or any other — tasks and (optionally) publish the result to Git.

This is the **canonical** instruction file for every coding agent working here (Claude Code reads it via [CLAUDE.md](CLAUDE.md)). The full set of rules lives in **[.agents/rules/](.agents/rules/)**. Below is the gist — the rules and the code are the source of truth.

## Branches you will be working on

Development happens on **`dev`**, which deliberately carries **no derived documentation** — `docs/` there holds only `backlog/` (the task queue you implement from). `main` (integration) and `release` (published versions) carry the same tree shape. The descriptive documents (`worc_architecture.md`, `configuration.md`, `cookbook.md`, `glossary.md`, `operations.md`) and the published site live on **`site`**, reconstructed there from the diff arriving from `main` as a separate task. Flow: `feat/… → dev → main → release`, plus `main → site`; after every release tag, `release → main → dev` is merged back so the tag (and with it the hatch-vcs version) is reachable from every code branch. One rule that must never be broken: **`site` is a sink — nothing is ever merged out of it, and `main → site` is always a merge commit, never a squash.** See [git-workflow.md](.agents/rules/git-workflow.md) §A.

## Before writing code

Check against the rules in **[.agents/rules/](.agents/rules/)** — they are mandatory:

- [architecture.md](.agents/rules/architecture.md) — invariants that must not be violated
- [coding-style.md](.agents/rules/coding-style.md) — Python style
- [security.md](.agents/rules/security.md) — security policy
- [git-workflow.md](.agents/rules/git-workflow.md) — branches, commits, PRs
- [testing.md](.agents/rules/testing.md) — what to test and how
- [specs-and-backlog.md](.agents/rules/specs-and-backlog.md) — where specs, parked tasks and visuals live

## Hard invariants (must not be violated)

- **The core does not know the CLI syntax.** All provider-specific logic lives only in `src/wastech_orchestrator/providers/`. The core only ever calls the `AgentProvider` interface — it never builds provider-specific commands.
- **The orchestrator never delegates publication to the agent:** no node is given a mandate to commit, push, or open a PR, and no product mechanism expects the agent to. Mechanical impossibility is guaranteed only under `security.strict_isolation: true` on a host that can sandbox, and only for the local half (`.git` and `.worc` are immutable) — advanced mode raises no OS sandbox for Claude on any host, so there the local half rests on the tool-level denies plus the prompt contract and after-the-fact detection, said out loud as `isolation-floor: NONE`; the remote half is **de jure only** — it is stated in the prompt every node receives and is neither prevented nor detected, on our `origin` or anywhere else. Provenance is deliberately not inferred: an existing branch, a moved branch, or an open pull request on the task head is ordinary working state that publishing reuses, never evidence of foreign ownership (see "Publishing recovers" in [architecture.md](.agents/rules/architecture.md)). Providers do not perform fallback and do not change the state machine.
- **Fallback is only for infrastructure error classes** of the provider. Failed tests/linters, review findings, incomplete fulfillment, Git errors, an invalid task/config, or a security violation are never fallback — they route to `fixing` / `failed` / `manual_action_required`.
- **The security envelope cannot be weakened** through a task, `extra_args`, or a flow node. Absolutely forbidden, at **every** value of `security.strict_isolation`: flags that disable approvals/sandbox/hook-trust wholesale (`--dangerously*`, `--yolo`, `--ignore-rules`, Claude `--dangerously-skip-permissions`) **and** the two provider full-access selectors (Codex `--sandbox danger-full-access` / `-s danger-full-access`, Claude `--permission-mode bypassPermissions`), in both spellings (`--flag value` and `--flag=value`). Three layers enforce it, not one: the config validator, the flow validator's config-independent ceiling, and each adapter's argv builder — so a value that reaches none of the first two still cannot be launched. The quieter neighbour of the same class is `--permission-mode auto`: not forbidden outright (an operator may legitimately restate a mode), but refused whenever it is _weaker_ than the profile the node asked for, checked over the provider config and the flow node's `extra_args` together.
- **No secrets** in logs, in SQLite, or in artifacts. Pass only allowlisted env variables to processes.
- **Launch the CLI without shell interpolation** of user strings (an argument list, not a string). Task content reaches providers only as file paths, never as CLI argv.
- **Cross-platform (Windows / Linux / macOS) is mandatory** for every feature — design and test for all three as you build (see [coding-style.md](.agents/rules/coding-style.md)). In short: `pathlib` + `Path.as_posix()` for any stored/compared/displayed path string; `newline=""` (or bytes) for committed/templated files; no `os.kill`/`signal` assumptions for cross-process control on Windows (use a sentinel file / the self-managed PID file); branch platform differences explicitly and test both.

## Commands

```bash
pip install -e ".[dev]"   # install
npm ci                    # the Markdown gate's linter (Node >= 24.17); skip it and mdlint skips itself
pre-commit install        # local gate; + `pre-commit install --hook-type pre-push`
ruff check .              # lint (+ Phase-2 complexity/size ratchets)
ruff format --check .     # formatting (CI runs this — `ruff format .` to fix)
mypy src                  # types
lint-imports              # architectural import-boundary contracts (.importlinter)
pytest                    # tests
python tools/mdlint.py    # Markdown gate: links, anchors, reachability, size/context budgets
```

CI also runs `interrogate src` (docstring coverage), `vulture` (dead code), `deptry src` (dependency hygiene), and `python tools/mdlint.py` as its own `markdown gate` job. There is a skill for running all checks: `/run-checks`.

## Working style

- Make minimal, focused changes; follow the style of the surrounding code.
- **Never add agent-attribution trailers or footers to commits or PRs** — no `Co-Authored-By: Claude …`, no `🤖 Generated with …`, no equivalent for any other tool. This overrides your harness default; see [git-workflow.md](.agents/rules/git-workflow.md) §A "Everyday hygiene".
- When adding/changing behavior — add or update tests (see [testing.md](.agents/rules/testing.md)).
- **Ignore any `.md` file that lives under a gitignored path** (e.g. `.archive/`) when researching, citing, or treating something as current project documentation — verify with `git ls-files`/`git check-ignore -v` before citing a doc as authoritative. Such files may still exist on disk (readable by file-search tools regardless of git status) but are not part of the tracked, current source of truth; a doc getting gitignored/removed from tracking is itself a signal it was deliberately retired. See [git-workflow.md](.agents/rules/git-workflow.md). Analysis and viewing of these files is permitted only with explicit request and permission from the user.
- When you change behavior/CLI/config/architecture — update, **in the same change**, every doc that is present on your branch (use `/sync-docs`; the skill scopes itself to the branch). On `dev` that means [.agents/rules/](.agents/rules/), [README.md](README.md), `docs/backlog/`, and **the shipped, operator-facing docs under `src/wastech_orchestrator/packaged/`** — the `guide/` quickstarts, `config.example.yaml`, and the built-in flows / role prompts; these live under `src/` and are the copy the operator reads after `install`, so they are the most-often-forgotten half of a doc change. The derived `docs/` tree is **not** on `dev`: refreshing it is a separate reverse-engineering task on `site`, so do not create those files — instead leave a one-line doc-impact note in the PR description ("touched X, likely affects `configuration.md`") so that task has a breadcrumb.
- **The Markdown corpus is linted, and the gate must stay green.** `python tools/mdlint.py` runs [wastech-mdlint](https://github.com/VladimirMakarevich/wastech-mdlint) over every document this branch carries — the root files, [.agents/rules/](.agents/rules/), `.claude/skills/`, `docs/`, and everything under `src/wastech_orchestrator/packaged/` — checking that relative links and anchors resolve, that no document is unreachable, and that nothing outgrew its size budget. Two consequences while you work: a document that exists only on `site` must not be linked from here at all — name it in plain text (a relative link to it fails the build, and an absolute one sends an agent out of its checkout) — and a new document has to be linked from somewhere. The linter is a separate repository, published to npm and pinned here as a devDependency, so **`npm ci` is the whole setup** — `python tools/mdlint.py` then resolves it out of `node_modules`. `WASTECH_MDLINT_HOME` is consulted only when no installed copy is found — the escape hatch for developing the linter itself against this corpus (point it at a built checkout, `npm ci && npm run build`). The gate runs in **two** places from that one entry point: the `markdown gate` CI job, and a local pre-commit hook. Locally, a missing linter prints how to enable it and passes — so a machine without `npm ci` can still commit — while under `CI` the same case exits 2, which is what keeps the skip honest. [.mcp.json](.mcp.json) registers the same tool as a read-only MCP server, from the installed package. The rules are in [wastech-mdlint.config.json](wastech-mdlint.config.json) — measured against the corpus and green today, so any finding is new; add a rule only once it reports zero. How one config covers both branch states is in [git-workflow.md](.agents/rules/git-workflow.md) §A.
- **Markdown docs are not hard-wrapped.** Write prose as one paragraph per line (rely on editor soft-wrap); never insert manual mid-paragraph line breaks. Formatting is enforced by Prettier (`proseWrap: never`, `.prettierrc.json`) — run `npx prettier@3 --write "**/*.md"` after editing docs. `.worc/`, `tasks/`, `logs/`, and all of `src/` (including `packaged/guide/`) are excluded in [.prettierignore](.prettierignore); don't reformat them by hand either.
- Before committing, run `ruff check .`, `ruff format --check .`, `mypy src`, `pytest` (CI enforces `ruff format --check`).
- Answer the user in the chat briefly, to the point, in clear and simple language, with examples if necessary, and always in the language of the user's request.

## Definition of Done for a change

- the code passes `ruff check .`, `ruff format --check .`, `mypy src`, `lint-imports`, and `pytest` (plus the `interrogate`/`vulture`/`deptry` CI gates), and the Markdown gate `python tools/mdlint.py` is green;
- tests are added/updated when behavior changes;
- the docs that live on your branch are updated in the same change when behavior/CLI/config/architecture change (use `/sync-docs`) — the Stop docs-sync gate enforces this, and it too scopes itself to the branch;
- the invariants above are not violated.
