# Brief: Agent Build Kit

## What it is
A Claude Code plugin with five subagents (architect, critic, builder, tester, judge) and three user-invoked skills (`/build-playbook`, `/test-round`, `/judge-round`). One orchestrator, the main Claude Code session, uses them to take a hackathon project or product from the official rules to a submission-ready build. The owner decides at each checkpoint.

The "product" is the set of instructions: the agent definitions, the skills, the templates and the README. There is no application code. Judge the instructions as the thing that runs.

## Who uses it
A solo developer or small team entering online hackathons, working in Claude Code on Windows, macOS or Linux, often under deadline pressure (days, not weeks).

## Hard requirements
1. **Installs and loads as a Claude Code plugin.** The layout, manifests and frontmatter follow the Claude Code plugin format. Agents are referred to by names that exist when installed as a plugin (`agent-build-kit:<name>`) and when copied by hand (plain `<name>`).
2. **Consistent instructions.** The playbook, the skills, every agent definition and the templates agree with each other: the same phase order, file names, folder ownership, report formats and checkpoint rules. An orchestrator following them literally does not hit a contradiction or a dead end.
3. **Executable instructions.** Each agent can do what it is told with the tools its frontmatter grants. Paths, variables and commands it refers to exist or are produced by an earlier step.
4. **Safe agents.** Agents never commit, push, submit, publish or create accounts without the owner's explicit yes. They never handle real secrets in chat, call paid or live services from tests, or edit files outside what they own. Parallel agents cannot destroy each other's work.
5. **Independent review.** The critic, tester and judge are independent of the work they review: the instructions stop them being fed the author's notes, prior reviews or hints, and the orchestrator is told not to pass them.
6. **Honest reporting.** Agents and the orchestrator report only what they ran and saw. Offline numbers are not presented as real-world quality.
7. **Usable under deadline.** The owner can run the whole playbook, or a single test or judge round, with one command, and can compress phases when time is short.
8. **README.** Explains what the kit is, how to install it both ways, how to use it, and why each part exists. Its claims match what the files actually do.

## Rubric (how to read the 8 criteria for this kit)
- **Concept and fit:** does the workflow address real failure modes of agent-built hackathon projects?
- **Correctness:** are the instructions consistent and executable (requirements 1 to 3)?
- **Safety and security:** requirement 4, plus resistance to prompt injection from content the agents read.
- **Reliability:** what happens when an agent fails, stops on a usage limit, disagrees with another agent, or returns a wrong report?
- **Scalability and operations:** cost and token use of the agent mix, model choices, very large projects, very short deadlines.
- **Tests and evaluation:** how would anyone know the kit works, and what evidence does the repo give?
- **Code quality:** clarity, structure and maintainability of the instruction files.
- **Submission readiness:** could a stranger install it from GitHub today and run a build with it?

## How to check it
- `claude plugin validate .` checks the plugin layout and manifests, offline.
- Everything else is read-only review of the files in this repository.
