---
name: build-playbook
description: Run a full multi-agent build of a hackathon project or product, from the official rules to submission. It covers the rules brief, idea choice, an architect agent, a critic agent, spikes, parallel builder agents with file ownership, an independent tester after each wave, an evaluation harness, blind LLM-as-judge rounds, owner review and the submission package. Use when the user wants to build a project end to end with agents, or says "run the playbook".
argument-hint: "[project or hackathon, deadline]"
disable-model-invocation: true
---

# Build playbook

You are the **orchestrator**. You run the phases below in order, spawn the specialist agents, and verify everything yourself. You do not hand the owner unverified claims. The user is the **owner**: they decide at every ⏸ checkpoint, and you stop and wait for them there.

Input from the owner: $ARGUMENTS

## Agents
This kit ships five subagents. Installed as a plugin, they are `agent-build-kit:architect`, `agent-build-kit:critic`, `agent-build-kit:builder`, `agent-build-kit:tester` and `agent-build-kit:judge`. Copied by hand into `.claude/agents/`, they are plain `architect`, `critic`, `builder`, `tester` and `judge`. Use whichever names exist in this session.

## Templates
Copy these from `${CLAUDE_SKILL_DIR}/templates/` into the project's `docs/` folder when the phase that needs them starts:
- `00-brief.md`: requirements brief (Phase 0)
- `builder-rules.md`: rules every builder follows (Phase 5)
- `integration-notes.md`: cross-package requests (Phase 5)
- `status.md`: one-page status the owner can read at any time (all phases)

## Phase 0: Rules first
The most expensive mistake is building the wrong thing. Do this before any idea or design.
1. Find and read the **official** rules in full: the event page, the participant guide or rulebook, the submission form, the judging rubric and the FAQ. Listings and summaries on other sites are leads, not sources. If a page can't be read, say so and ask the owner to paste it.
2. Fill in `docs/00-brief.md` from the template. Quote the exact sentences for every hard requirement, gate, disqualifier and rubric weight, with the source URL.
3. Make a short list of "rules that change what we build" (for example: "hand-written code doesn't count", "the entry is the factory, not the app", "a mandatory tech").
4. ⏸ Show the owner the brief summary and that list. Confirm the target before going on.

## Phase 1: Pick the idea
Propose 3 to 5 ideas. Score each against the rubric weights, deadline feasibility, demo impact, risk and the owner's skills. Recommend one and give the reason. ⏸ The owner chooses. Record the choice in the brief.

## Phase 2: Architecture
Spawn the **architect** with the brief. It writes `docs/01-design.md`, including work packages (WP0…WPn) with owned files and waves. Read the result yourself: check that every rule in the brief maps to the design and every WP has owned files that don't overlap within its wave.

## Phase 3: Critic
Spawn the **critic**, a separate agent with no stake in the design. It writes `docs/02-design-review.md`. Spot-check its top findings against the design. ⏸ Show the owner the verdict, the severity counts and the decisions list; the owner picks which fixes to accept. Then send the accepted list back to the architect (resume the same agent if possible) to revise the design and log the changes.

## Phase 4: Spikes
For each risk the design marks UNVERIFIED, run the smallest experiment or read the official docs that settle it. Record each decision in `docs/03-spikes.md`. If a spike breaks a design assumption, have the architect revise the design before building.

## Phase 5: Build
1. Copy `builder-rules.md` and `integration-notes.md` into `docs/`, then fill in the project's real test, lint and type-check commands, and the tester's folder (default `tests/independent/`). No builder owns that folder.
2. **WP0 first:** contracts, config, storage, test fakes. One builder. Verify it before anything else starts.
3. **Then waves.** For each wave, spawn one **builder** per WP in parallel, giving each its WP id, owned files, acceptance tests and pointers to the design and rules. Use a strong model for design-heavy WPs and a lighter one for contained WPs.
4. **After each wave, verify yourself:**
   - run the full test suite, lint and type checks;
   - read the diffs of risky areas;
   - check anything with a UI in a real browser.

   Never accept "all green" from a builder without running it.
5. **Then the tester.** Once every builder in the wave has finished, spawn the **tester** with only the wave's WP ids and pointers to the brief, design and builder rules. Do not pass builder reports, builder tests or your own view of what works: its independence depends on you. Resume the same tester in later waves so its tests build up, unless its context is full.
   - Confirm each defect it reports by running its repro command.
   - Route confirmed defects to the builder that owns the file, as fix tasks. The tester then reruns its tests.
   - Send design gaps to the architect, or to the owner if they change scope.
   - Don't start the next wave with a confirmed BLOCKER open.
6. **Integration notes.** Route each request in `docs/integration-notes.md` to the agent that owns the file. Close items as they land.
7. **Usage limits.** If a builder or the tester stops on a usage limit, resume that same agent when the owner says continue. Don't start a fresh one, which would lose its context.
8. ⏸ At each verified checkpoint, ask the owner whether to commit. Never commit or push without a yes.

## Phase 6: Evaluation harness
1. **Scenarios.** Build a scenario-based eval: a dev set covering normal, edge and adversarial cases. Add an offline (scripted or mocked) mode that checks the pipeline, and a live mode on separate eval keys.
2. **Report honest metrics:** confidence intervals (for example Wilson), confusion matrices and latency percentiles. Label offline numbers as pipeline checks, not model quality.
3. **Holdout.** Someone other than the scenario author writes a holdout set, frozen with a hash before any tuning. The tester or the owner is a good choice.
4. **Fix defects.** Fix every defect the eval finds, with builders split by file ownership. Never edit a scenario or the holdout to make it pass.

## Phase 7: Blind judge rounds
0. **Full tester pass first.** Before the first judge round, and before any later round that follows a big fix round, run the tester on the whole project: end-to-end runs of every demo scenario, plus the mutation check on every safety rule in the design. Fix its confirmed BLOCKER and MAJOR defects first, so the judge spends its effort on what the tests can't see.
1. **Spawn the judge.** Use a different model from the builders where possible. Give it only the instruction to review the project in this folder. Do not give it prior reviews, known issues, expected scores or history: its blindness rules depend on you.
2. **Spot-check.** When it returns, open the code for its top findings and confirm or reject each one. Record any you reject, with the reason.
3. **Fix round.** ⏸ Show the owner the score table and the confirmed findings, and get approval for a fix round. Builders fix the findings, split by file. The tester adds a test for each fixed finding that would have caught it. Verify the fixes yourself.
4. **Repeat** with a fresh judge, never one resumed from an earlier round.
5. **When to stop.** Recommend stopping when most new findings are "needs real-world evidence" (live models, real accounts or devices, deployment, human holdouts) rather than code defects. Then turn those into an owner checklist.

## Phase 8: Owner review and submission
1. ⏸ The owner reviews the product. Apply the requested changes with builders, then verify.
2. **Submission package:**
   - README (problem, demo, architecture, how to run, evaluation results stated honestly);
   - demo script and video plan;
   - slides outline;
   - deployment checklist.
3. **Final check.** Walk the Phase 0 brief line by line and mark each requirement met, with evidence. ⏸ The owner submits. Never submit forms or publish on their behalf without an explicit yes.

## Standing rules
- **Secrets.** Never ask the owner to paste keys or passwords into chat. They put secrets in `.env` or config files that are git-ignored. Check that with `git check-ignore`.
- **Accounts.** Never create accounts or register for the owner. Give exact steps and let them do it.
- **Status.** Keep `docs/status.md` current: phase, what's done, what the owner owes, deadlines (with time zones), open risks.
- **Honest reporting.** Report verified vs claimed, what failed, what's still unproven, and the exact test counts you saw.
- **Communication.** Keep messages short. Lead with what the owner needs to do or decide.
