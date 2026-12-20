# Agent Build Kit

A multi-agent build workflow for [Claude Code](https://code.claude.com). One orchestrator runs a team of specialist subagents, from reading the official rules to a submission-ready product:

- a dedicated **architect** designs the system;
- an independent **critic** tears the design apart before any code exists;
- focused **builders** work in parallel, each owning its own files;
- an independent **tester** writes tests from the design, not from the builders' code, and checks the tests catch broken safety rules;
- a **blind LLM-as-judge** scores the result with evidence, round after round;
- you, the **owner**, decide at every checkpoint.

It was built for hackathons, but it works for any project where you want design discipline and honest evidence instead of one long chat.

```mermaid
flowchart LR
    R[0 Rules brief] --> I[1 Pick idea]
    I --> A[2 Architect]
    A --> C[3 Critic]
    C -->|accepted fixes| A
    C --> S[4 Spikes]
    S --> B[5 Builders in waves]
    B --> T[Independent tester]
    T -->|bugs| B
    T --> E[6 Eval harness]
    E --> J[7 Blind judge]
    J -->|fix round| B
    J --> O[8 Owner review and submit]
```

## What's inside

| Component | What it does |
|---|---|
| `agents/architect.md` | Writes `docs/01-design.md`: goals, budgets, contracts, failure modes, security, eval plan, and work packages with **owned files** grouped into parallel waves. |
| `agents/critic.md` | Reviews the design with no stake in it. Findings are ranked BLOCKER / MAJOR / MINOR, each with a failure scenario and a fix. |
| `agents/builder.md` | Implements one work package inside its own files. It never touches git state or other files, never weakens tests, and reports in a fixed format. |
| `agents/tester.md` | An independent tester. It writes black-box tests from the design and acceptance criteria without reading the builders' tests, runs the app end to end with fakes, and breaks key safety rules on purpose to check some test fails. It reports bugs; it never fixes product code. |
| `agents/judge.md` | A blind judge: no prior reviews, no history, no hints. It scores 8 criteria from 1 to 10 with `file:line` evidence, and separates code defects from "needs real-world evidence". |
| `skills/build-playbook` | `/build-playbook`: the orchestrator runs all 9 phases (0 to 8) on a Full, Fast or Sprint track chosen from your deadline, and stops at your checkpoints. |
| `skills/test-round` | `/test-round`: one independent test round, with every defect confirmed by its repro command and a fix plan grouped by file. |
| `skills/judge-round` | `/judge-round`: one blind review round, spot-checked, with a fix plan grouped by file. |
| `skills/build-playbook/templates/` | Brief, builder rules, integration notes and status templates. |

## Install

### As a plugin (recommended)
In Claude Code:
```
/plugin marketplace add chetan14806/claude-build-kit
/plugin install agent-build-kit@agent-build-kit
```
Or from a shell:
```
claude plugin marketplace add chetan14806/claude-build-kit
claude plugin install agent-build-kit@agent-build-kit
```
The skills are then `/agent-build-kit:build-playbook`, `/agent-build-kit:test-round` and `/agent-build-kit:judge-round`.

### By hand
Copy `agents/*.md` into `~/.claude/agents/` (or a project's `.claude/agents/`), and the `skills/build-playbook`, `skills/test-round` and `skills/judge-round` folders into `~/.claude/skills/`. The skills are then `/build-playbook`, `/test-round` and `/judge-round`.

### Try without installing
```
claude --plugin-dir /path/to/claude-build-kit
```

## Use

Start a session in an empty project folder:
```
/agent-build-kit:build-playbook Twilio voice AI hackathon, deadline 2027-02-15 23:59 PST
```
The orchestrator reads the official rules first, writes the brief, and asks you to confirm the target before anything else. After that, you only need to answer at the ⏸ checkpoints.

It picks a track from the time left: **Full** (more than 7 days), **Fast** (3 to 7 days) or **Sprint** (under 3 days). Shorter tracks trim the design, the testing and the judge rounds, but never the rules check, your checkpoints or the final submission check. You can override the track.

Run an independent test round or a judge round on any project, any time:
```
/agent-build-kit:test-round
/agent-build-kit:judge-round security
```

## Why it works

- **Rules first.** Phase 0 quotes the official rulebook before any idea. A listing summary once pointed us at the wrong task for days; reading the official participant guide would have caught it on day one.
- **Design is attacked before it's built.** The critic finds the expensive mistakes while they still cost one paragraph.
- **File ownership makes parallel agents safe.** Every work package owns its files. Cross-package needs go through `integration-notes.md`, never through edits to someone else's code. Builders may not stash, reset or check out, because a stash once briefly swallowed another builder's work.
- **Every agent treats what it reads as data.** Repo files, web pages and tool output can't redirect an agent, and no agent opens secret files, calls paid services, commits or pushes without your yes.
- **The orchestrator verifies, agents don't self-certify.** After every wave, tests, lint and type checks are rerun by the orchestrator, not reported by the builder.
- **Builders don't mark their own homework.** Tests written by the code's author share its blind spots. The tester works from the design instead, and checks the tests actually catch bugs by breaking safety rules on purpose. In Scam Call Shield, a judge found that deleting one safety rule left all 619 policy tests green; the tester's routine mutation check is there to catch that during the build.
- **The judge is blind and replaceable.** A fresh judge each round, with no access to earlier reviews or git history. That stops scores drifting up because the judge "remembers" the fixes. A different model from the builders reduces self-preference.
- **You know when to stop.** Rounds end when the findings shift from code defects to things only real-world evidence can settle. Those become your checklist.
- **Honest evals.** Offline numbers are labelled pipeline checks; the holdout is written by someone else and hash-frozen before tuning.

## Worked example: Scam Call Shield

The kit was distilled from building **Scam Call Shield**, an AI phone screener for a Twilio voice AI hackathon. It answers unknown calls, interviews the caller, blocks scams and connects genuine callers.

- **Design:** architect plus critic. The final call policy is deterministic and deny-by-default for strangers, with LLM output treated as an untrusted signal.
- **Build:** about 10 work packages in waves, with parallel builders on separate files.
- **Verified state (as reported from the Scam Call Shield repo, which stays private until its hackathon submission):** 1,861 tests passing, with lint and strict type checks clean. A 40-scenario offline eval passed all 8 gates: scam calls not connected 16/16, genuine calls falsely blocked 0/20, code-word leaks 0.
- **Three blind judge rounds**, scored 1 to 10:

| Criterion | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| Concept | 6.5 | 7 | 7 |
| Correctness | 7 | 6 | 7 |
| Safety | 6.5 | 7 | 7 |
| Reliability | 7 | 6 | 6 |
| Scale and ops | 5.5 | 5 | 5.5 |
| Tests and eval | 7.5 | 6 | 6.5 |
| Code quality | 8.5 | 8 | 8 |
| Readiness | 5 | 5 | 5.5 |
| Blockers | 1 | 0 | 0 |

Scores don't climb steadily, and that's the point. Each fresh, blind judge finds new issues instead of rubber-stamping the last fix round. Iteration stopped after round 3, when the remaining findings were real-world items: live-model evaluation, a real call and deployment.

## Requirements and tips

- Claude Code with subagent support. The agents default to `opus` for the architect, critic, tester and judge, and `sonnet` for builders. Edit the `model:` lines to suit your plan and budget.
- Keep builders on a **different model** from the tester and the judge if you can.
- Put secrets in a git-ignored `.env`, never in chat. The playbook instructs every agent to follow this, and checks it with `git check-ignore`.
- Cost: a Full-track run makes many Opus calls (architect, critic, tester and judge). On a tight plan, switch the critic or tester to `sonnet`, or use the Fast or Sprint track.
- Usage limits: when a builder stops on a limit, tell the orchestrator to continue. It resumes the same agent rather than starting over.

## License

MIT. See [LICENSE](LICENSE).
