---
name: implement
description: Implement a task in the project end to end — a spec's plan phase or a plain request — under the project's own rules, then run its lint / build / tests and a code review. Checks the code for a refactor first only when asked with --refactor. Use when the user says "implement X", "build phase 2 of the spec", "do this task", "реализуй", "сделай задачу".
argument-hint: "[--refactor[=<what to check>]] <task or spec phase>"
---

# implement

## Project rules

Strictly follow the project's rules. Find them before writing code. Every path below is from the repository root, not from this skill's folder. Read whichever of these exist:

1. `CLAUDE.md` / `AGENTS.md`, and the rule files they point to.
2. The rules index `.rules/README.md`, and each rule file it lists as applying to this task: always, or when the task touches what the index names.
3. `CONTRIBUTING.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, a `docs/` folder of guidelines.

Whatever the files are called, look for rules on architecture, coding style, refactoring, git workflow, security, and testing. When the task writes or changes text a user reads, the content rules apply as well: values and philosophy, tone of voice, marketing.

If none of these exist, follow the conventions the code around the change already follows, and say in your report that the project has no written rules. If the `init-rules` skill is installed, offer it once, at the end, to write down the conventions you followed.

## Before writing code

1. **Find what you are building.** If the task is a phase of a spec folder (`docs/tasks/<slug>/plan/NN-*.md`, or wherever the project keeps specs), that phase is the contract: read it with the folder's `design.md` and `acceptance-criteria.md`. If the scope is still unclear, ask before writing code.
2. **Check for a refactor — only when asked.** The operator asks for it explicitly: `--refactor` in the arguments, optionally with what to check (`--refactor=src/billing`), or the same request in plain words. Without it, skip this step and go straight to the implementation; don't assess on your own initiative.

   When asked, run the [assess-refactor](../assess-refactor/SKILL.md) skill — in a read-only sub-agent if you can start one, so its reading stays out of this context. Its brief is all it knows: the task in a few lines, what the operator asked to check (or, with a bare `--refactor`, where the task lands), and the spec if there is one. Without `assess-refactor`, answer the same question briefly yourself: is that code fit to build on?

   Act on the verdict. If it calls for a refactor first, do that bounded, behavior-preserving refactor, then build the task on top of it — both land together as one finished task.

## Implement the task

Build it under the rules above, with the tests and docs the change needs.

## Finish

1. **Run the project's gates** — the lint, build, and test commands its rules name, or that its manifest and CI define — and meet its definition of done. Never call the task done on a red gate.
2. **Invoke the `/code-review` skill using subagents**, and act on what it finds.
3. If the task was a spec phase, mark the phase done in the plan.
4. **Report honestly:** what ran and passed, what failed or did not run and why, and the refactor verdict if a check was asked for.
