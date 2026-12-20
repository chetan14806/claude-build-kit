# Builder rules

Every builder agent follows these rules. They override the builder's defaults.

## Commands
Fill in the real commands for this project.
- **Run tests:** `...`
- **Lint:** `...`
- **Format:** `...`
- **Type check:** `...`
- **Full check before reporting:** `...`

## Ownership
1. Edit only the files your work package owns. The design (`docs/01-design.md`) lists them.
2. Need a change in a file you don't own? Add a row to the Open table in `docs/integration-notes.md`, appending with the Edit tool after a fresh read, never rewriting the file. Don't make the change.
3. Tests for your code live next to your area (list the test folders here).
4. The independent tester owns `tests/independent/` (change if needed). No builder edits it. If one of its tests fails because of your code, fix your code. If you think the test is wrong, say so in your report.

## Never
- Run `git stash`, `git checkout`, `git switch`, `git restore`, `git reset`, `git clean`, `git commit`, `git push` or rewrite history. Other builders share this tree.
- Run a formatter or auto-fixer on files you don't own. Repo-wide format and `--fix` commands are for the orchestrator, between waves.
- Open, print or quote `.env` files, keys or credentials.
- Add or upgrade dependencies, or edit lockfiles.
- Weaken a safety rule, a validation, a test or an eval scenario to make something pass.
- Put secrets, real personal data or live endpoints in code, tests, fixtures or logs.
- Call paid or live services from tests. Use the fakes in (path).

## Always
- Code against the contracts in (path). Report contract gaps; don't invent private variants.
- Cover failure paths: timeouts, bad input, hostile input, dependency down.
- Run the full check before reporting, and report the exact pass/fail counts you saw.

## Report format
**WP**, **Changed files**, **Tests** (with command results), **Deviations from the design**, **Open issues**, **Needs from others**.

## Project-specific rules
(Add rules here as the build teaches you, for example "all user-facing text goes through the output filter".)
