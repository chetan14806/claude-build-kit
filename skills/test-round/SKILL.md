---
name: test-round
description: Run one independent test round on the current project. A tester agent writes black-box tests from the design, runs the app end to end with fakes, breaks key safety rules on purpose to check the tests catch it, and reports failing tests as bugs; the orchestrator confirms each defect and presents a fix plan for approval. Use after a build wave, before a judge round, or on a finished project.
argument-hint: "[optional scope, e.g. 'WP3 WP4' or 'call policy']"
disable-model-invocation: true
---

# Test round

Run one independent test round. The owner's optional scope: $ARGUMENTS (if empty, test the whole project).

1. **Pre-check.**
   - The tester tests against the design, so confirm that `docs/01-design.md` exists. If it's missing, look for the closest equivalent (a spec, the README's feature list) and tell the owner the tests will only be as good as that source.
   - Confirm the project's test command works and the suite runs. Note the counts before the round.
   - Confirm `docs/builder-rules.md` names the tester's folder. If it doesn't, use `tests/independent/` and tell the owner.
   - Make sure no builder is running, because the tester's mutation check may touch product files.
2. **Spawn the tester.** Use the kit's tester agent (`agent-build-kit:tester` as a plugin, or `tester` if copied by hand). If an earlier tester from this project is still available and has context left, resume it so its tests build up; otherwise start a fresh one.
   - Its prompt: "Test this project independently, following your instructions. Scope: <scope or 'whole project'>."
   - Do **not** pass builder reports, judge reviews, known issues or your opinion of what works.
3. **Confirm.** When it returns:
   - run the full test suite yourself and compare the counts with its report;
   - run the repro command for every BLOCKER and MAJOR defect, and mark each confirmed, test error or rejected, with one line of evidence;
   - check `git diff` shows changes only in the tester's folder and `docs/test/`. If product code changed, restore it and report that to the owner.
4. **Report to the owner:**
   - the full-suite counts before and after;
   - the confirmed defects, grouped by the files they touch, so builders can fix them in parallel without overlap;
   - the untested rules the mutation check found, and the tests added for them;
   - the design gaps that need a decision;
   - your recommendation: a fix round now, or go on to a judge round.
5. ⏸ Wait for the owner's approval before any fix round, commit or rerun.
