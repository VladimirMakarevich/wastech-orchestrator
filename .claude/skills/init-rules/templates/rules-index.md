<!-- Written to .rules/README.md by the init-rules skill. Agents read it before changing code. -->

# Project rules

The rules every contributor and agent follows in this repository. Read the files marked
**always** before any change, and the others when a change touches or does what they name.

- **MUST** — mandatory. New and changed code always follows it; an existing violation is fixed when
  a change works on that code.
- **PREFER** — the default. A deviation needs a stated reason.

| Rules | Applies | Covers |
| --- | --- | --- |
| [{{TOPIC}}]({{FILE}}) | {{always / when a change touches … / when committing or opening a pull request}} | {{what it covers, in one line}} |

## Commands

| Task | Command |
| --- | --- |
| {{Install / Lint / Format / Typecheck / Build / Test / Run locally / any other the project has}} | `{{command}}` |

## Changing the rules

Change a rule in its file, in the same change as the code that needs it, and keep this index in
step. To check the rules against the code, run the `init-rules` skill with `audit`.
