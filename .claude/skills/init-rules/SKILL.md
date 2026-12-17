---
name: init-rules
description: Write down the project's rules for agents and contributors. Reads the repository (layout, configs, tests, CI, git history) and the instructions it already has, asks only what the code cannot answer, and writes `.rules/README.md` — an index of which rule file applies when, plus the commands — and one file per topic. Every rule is concrete, marked MUST or PREFER, and traced to the code or the user's decision. On a project that has rules, audits them against the code. These are the rules spec-task, implement, and assess-refactor read. Use when the user says "set up project rules", "init rules", "write down our conventions", "audit the rules", or after implement reports no written rules. Writes docs, not code.
argument-hint: "[audit]"
---

# init-rules

Writes the project's rules down, so every agent and contributor works to the same ones: an index at `.rules/README.md` and one file per topic. `spec-task`, `implement`, and `assess-refactor` read them; other agents reach them through a pointer in `CLAUDE.md` / `AGENTS.md`.

The rules belong to the project, not to an agent: they are committed with the code and shared by the team. An agent reads a rule file as orders, so a vague, invented, or placeholder line does harm. Write only what the project actually does or the user actually decided.

Speak in the user's language. Write the rules in the project's documentation language — infer it from existing docs; if there are none, use the user's language and confirm once.

Two marks, used the same way in every file:

- **MUST** — mandatory. New and changed code always follows it; an existing violation is fixed when a change works on that code.
- **PREFER** — the default. A deviation needs a stated reason.

## Mode

- **Create** — the project has no `.rules/README.md` yet, and `CLAUDE.md` / `AGENTS.md` point to no other rule set. Follow steps 1–5. If the user asked for `audit` here, say there is nothing to audit and offer Create.
- **Audit** — `.rules/README.md` exists, `CLAUDE.md` / `AGENTS.md` point to a rule set kept elsewhere (`.agents/rules/`, a rules folder per package), or the user passed `audit`. Check the rules against the code where they are and propose changes (see the Audit section below). Never rewrite existing rules wholesale, and don't move them into `.rules/` unless the user asks.

## Step 1 — Read what the project already says

Read whichever exist: `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, `.cursor/rules/`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, the development sections of `README.md`, a `docs/` folder of guidelines, architecture decision records, PR and issue templates.

A rule stated there is already a rule: it is your first source. Check that what it names still exists; a stale reference is a question for Step 3. Never delete text from these files without the user's agreement (Step 4).

## Step 2 — Learn the rules the code already follows

Look facts up; never ask the user for anything the repository can answer. For each topic, gather the evidence:

| Topic | File | Where the evidence is |
| --- | --- | --- |
| Architecture | `architecture.md` | The top-level layout and the layers it implies; which modules import which (a direction that holds everywhere is a rule); where business logic, I/O, and UI live; module boundaries; generated code and the command that regenerates it |
| Coding style | `coding-style.md` | Linter, formatter, and compiler configs (`.editorconfig`, eslint, prettier, ruff, `tsconfig` strictness, …); naming; error handling and logging; the wrappers or libraries the code uses instead of raw alternatives |
| Testing | `testing.md` | The test framework, where tests live and how they are named, fixtures and mocks, what CI runs, coverage gates; which kinds of change ship with which tests |
| Refactoring | `refactoring.md` | Patterns being migrated away from (two ways of doing the same thing, `deprecated` markers, TODOs). Mostly policy: ask |
| Git workflow | `git-workflow.md` | `git log` (commit message style, ticket keys), branch names, PR templates, the CI checks that gate a merge, `CODEOWNERS` |
| Security | `security.md` | How secrets are loaded (`.env.example`, `.gitignore`), the auth layer, input validation, what must never be logged. Constraints such as personal data or compliance: ask |
| Content | `tone-of-voice.md`, `values-and-philosophy.md`, `marketing.md`, … | Only if the project has text a user reads: UI copy, i18n files, docs, a landing page. Voice and values are the user's decision: ask |
| Other | one file per topic | Whatever else the project has rules about: dependencies and tooling (package manager, lockfile), API design, i18n, data migrations, … |

Also collect the **commands** — install, lint, format, typecheck, build, test, run locally, and any the project adds (regenerate code, run migrations) — from the manifest scripts, `Makefile`, task runners, and CI workflows. They go into the index. A command that points at a missing file or tool is a question for Step 3, not a line in the index.

How to weigh the evidence:

- A convention counts when the code follows it consistently, in several places. Note an example `path:line` for each. A pattern seen once is not a rule yet: leave it out, or ask if it matters.
- When the code is inconsistent — some modules do it one way, some another — don't pick. Note both and ask which is the rule; the other way becomes known debt.
- A tool enforces a rule when CI or a hook runs it and the code passes. Then the rule gets one line ("enforced by eslint: run `npm run lint`"), not a restatement of the config. A config that nothing runs, or that the code already breaks, is a question for Step 3.
- A topic the project has nothing to say about gets no file. No file is better than an empty one.

## Step 3 — Ask what the code cannot answer

Policy and intent are the user's to decide: which of two inconsistent ways is the rule, what is forbidden that the code doesn't show yet, security and compliance constraints, how commits and branches should look when history is mixed, when a refactor is allowed, how user-facing text should sound. Ask too about facts the repository can't settle, such as a file the scripts reference that isn't there.

For each existing instruction file from Step 1, ask whether its rules move into `.rules/`. Recommend moving them, so every rule lives in one place and `CLAUDE.md` / `AGENTS.md` keep only the pointer to the index.

Ask in one or two rounds of numbered questions, at most ten, the ones that matter most first. Give each a recommended answer drawn from what you found, so the user can reply by number. Where nothing in the repository points either way, recommend leaving the rule unwritten. Ask only about the gaps; don't ask to confirm what the code already shows plainly.

## Step 4 — Propose the set

Before writing anything, show the user, in a few lines per file:

- which files you will write, and when each applies: **always**, when a change touches what it names (the schema, user-facing text, the public API, …), or when doing what it names (committing, opening a pull request);
- the main rules in each, with their source: a `path:line`, a config file, or "your answer to question N". Propose **MUST** where a violation breaks correctness, security, or the architecture, and **PREFER** for the rest;
- what happens to each existing instruction file;
- the commands.

Let the user correct it, including any MUST or PREFER. Write nothing until they agree.

## Step 5 — Write

1. **The index.** `.rules/README.md` from [templates/rules-index.md](templates/rules-index.md): one row per rule file with when it applies and what it covers, then the commands.
2. **The rule files.** One per agreed topic, from [templates/rule.md](templates/rule.md). Every rule:
   - is one concrete sentence a reviewer could check: "Handlers in `src/api/` call services, never repositories", not "keep the layers clean";
   - is marked **MUST** or **PREFER**;
   - gives its reason when it isn't obvious, and its source: an example `path:line` when the code has one, `Decided <date>` when it comes from the user's answer.

   Record known exceptions and accepted debt in the file's last section, so a review doesn't flag them as new.
3. **The pointer.** At the top of `CLAUDE.md` and `AGENTS.md`, whichever exist, one line, which also replaces any rules moved out of them: `Project rules: [.rules/README.md](.rules/README.md). Read it before changing code.` If only one of the two exists, ask whether the project needs the other too: Claude Code reads `CLAUDE.md`, most other agents read `AGENTS.md`. If neither exists, ask which to create, and create it with that line only.

Leave no `{{…}}` tokens, template comments, or empty sections. Don't commit.

Finish with a short report: the files written, the MUST rules in each, and the problems you found on the way that are not rules — a command that fails, a missing file, a security hole. Those go into the report, not into the rules. Recommend committing `.rules/`, so the whole team, and every agent, works to the same rules.

## Audit

When the project has rules, check them against the code instead of writing new ones:

- **Broken index** — files listed but missing, rule files not listed, commands that are no longer defined or point at something missing.
- **Rules the code breaks** — look for violations of each MUST rule outside the known debt. Many violations mean the rule is stale or the code carries debt: ask which.
- **Stale references** — example `path:line`s, modules, or libraries that are gone, and debt entries that have been fixed.
- **Uncovered conventions** — patterns the code now follows consistently that no rule names.
- **Contradictions** — two rule files, or a rule file and `CLAUDE.md` / `AGENTS.md`, that disagree.

Report the findings as a list of proposed changes, each with its evidence. Apply only the ones the user accepts.

## Done when

- `.rules/README.md` lists every rule file with when it applies, and every command it lists is defined in the project.
- Every rule file holds only concrete rules, each marked MUST or PREFER and traced to the code or to the user's decision.
- `CLAUDE.md` / `AGENTS.md` point to the index, and no rule is stated in two places.
- The user has reviewed what was written.

## What not to do

- Don't invent rules the project doesn't follow and the user didn't state — no generic best practices.
- Don't write placeholder or TODO rules, or a file for a topic with nothing in it: an agent obeys whatever it reads.
- Don't restate what a linter, formatter, or type checker already enforces.
- Don't pick a side when the code is inconsistent — ask.
- Don't delete or move existing instructions without the user's agreement.
- Don't change code, configs, or CI — this skill writes the rules, not the fixes.
