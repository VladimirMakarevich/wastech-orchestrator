---
name: assess-refactor
description: Before implementing a task, decide whether the code it touches needs a refactor first. Analysis only — writes no code.
---

# assess-refactor

Before implementing a feature or fix, decide whether the code it lands on should be refactored **first**. Analysis only — write no code.

Judge the code against the project rules. Every path below is from the repository root, not from this skill's folder. Read whichever of these exist:

1. `CLAUDE.md` / `AGENTS.md`, and the rule files they point to.
2. The rules index `.rules/README.md`, and each rule file it lists as applying to this code.
3. `CONTRIBUTING.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, a `docs/` folder of guidelines.

Whatever the files are called, the rules that matter here are those on refactoring, architecture, and testing. If none of these exist, judge against the conventions the surrounding code already follows, and say so in the verdict.

Stay inside the task's blast radius: the files the change edits plus the seams they call directly. Messy code outside it stays as it is. If `implement` started you in a sub-agent, its brief is all you know of the task: read the code it names and map the rest of the radius yourself.

Recommend a refactor first only when it is in the path of the change, makes the change smaller, safer or clearer, and costs less now — tests included — than building on bad ground. When in doubt, don't refactor, but name the debt you accept. A violation of a mandatory rule in the touched code is always fixed.

**Test gate:** no refactor starts until its whole scope is covered by unit tests (plus integration tests where the behavior lives between pieces) that pass on the current code. The tests stay unchanged through the refactor — if an assertion has to change, it's a behavior change, not a refactor.

Answer briefly, in the user's language:

- **Verdict** — refactor first / refactor after / no refactor, and why.
- **Scope** — what to refactor and which tests to add first, or the debt left as is.
- **Open questions** for the user.

Then stop. If `implement` ran this skill, hand the verdict back to it.
