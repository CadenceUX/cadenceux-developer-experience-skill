# cadenceux-developer-experience

A [Claude skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
for the developer experience of agentic Claris FileMaker work, with or without Claris's
FileMaker Agentic Development Kit (ADK). It directs you and the agent through agile sprints,
calling each stage, the thinking it needs and the gate it must pass, and guides the decisions
around the code.

It works with [`fmp-dev-orchestrator`](https://github.com/CadenceUX/fmp-dev-orchestrator-skill),
which selects the skill or tool for each task and checks your stack is current. This skill
directs; that one selects. Install both.

It replaces `cadenceux-dx` (this repo's earlier name; its 1.0.x releases are below): if that's
still installed, uninstall it.

Built and maintained by [Darrin Southern](https://www.linkedin.com/in/darrin-southern/) from [CadenceUX](https://cadenceux.com.au).

## What it does

**Runs the work in agile sprints, with you as the Orchestrator.** Six stages, then deploy:

| Role | Stage | Thinking hats called |
|---|---|---|
| Analyst | Needs analysis | Facts, Feelings |
| Planner | Sprint planning | Facts, Value, Caution |
| Architect | Solution design | Ideas, Value, Feelings |
| Developer | Implementation (mostly the agent) | Caution, Feelings |
| Tester | QA testing | Feelings, Value, Caution |
| Reviewer | Review and optimise: the code, the tests, the UI and UX, against the need | Facts, Caution, Ideas, Value |

The Orchestrator isn't a stage: it's the Blue hat (Process) across the whole process, calling
each stage and choosing the skill and the thinking for it. That's you, and this skill is your
skill. After review you decide: another sprint, starting from the stage that owns the problem
(a bug, a design that won't work, a plan that missed something, a changed need), or deploy.
Six roles for the work, one per stage, and de Bono's six thinking hats for the thinking: a
role isn't a hat, and each stage calls the one to four hats it needs. Idea, deploy and Solution
sit either side of the stages, and none of them is a stage.

**Gates at every stage.** Each stage has questions to ask, things that must be true before the
work moves on, and a record it leaves (project brief, sprint plan, design decision record, build
hand-back, test report and user test, review notes). Before deploy: a security sweep, testing on
a copy on each client, the users' own test, a verified backup and rollback, release notes with
the why, and the client's yes.
The agent never marks its own gate as passed, so it can't jump from a working build straight
to production.

**Knows where Claude Code's `/ship` fits.** `/ship` and `/steward` commit, open and watch a
pull request: they end implementation, and a merged pull request isn't a deploy. Only you type
`/ship`. Its own review is evidence for the hand-back, not the review stage. Its fix loop
mustn't loosen a linter test to get CI green. Before its first push, scrub client material and
check the repo is private.

**Sized to the job.** A one-off change names its stage and gate in a line. Multi-step work gets
a sprint plan and a sprint log. A project gets the full cycle.

**A brief before building.** Every project starts with a project brief: why it's wanted, who
it's for, and user stories with acceptance tests, confirmed by the client, the way a creative
brief comes before design. Every piece of work names the story it serves.

**Tests for the users too.** After QA testing, the users get their own test, written from the
stories in their words, and their acceptance is checked before deploy.

**Records you can approve, kept with the solution.** Every record carries its status, and every
reply lists them all, so you can see what's waiting on you. A copy of the brief and the
changelog goes inside the FileMaker file at each release, so Developer Next can read why it
changed even with only the .fmp12.

**One person or a team.** On your own: change hats when you change stage, write the hand-back
even to yourself, and never review your own build. In a team: wear your stage's hats, borrow a
neighbour's, and at sprint planning and review everyone wears the same hat at once.

**Says what's standard and what isn't.** De Bono's hats, sprint planning and review, quality
gates, decision records and release checklists are standard practice. A sprint as one pass
round the stages (not a fixed time box), needs analysis in every sprint, the Planner role, the
Orchestrator and the hats called at each stage are CadenceUX's own.

**Selecting skills and checking the stack** are `fmp-dev-orchestrator`'s job. This skill hands
over to it whenever a stage needs a skill or tool, and gives its install line if it's missing.

**Configures a project once.** Its target clients, its design guidelines (Apple's Human
Interface Guidelines, Google's Material Design or Microsoft's Fluent Design, chosen per project
with no default) and its interface style (CadenceUX, the client's own brand, or the platform
default) are asked in one message and kept in `.cadenceux/config.json`. A FileMaker web app can
run on any client, and most FileMaker projects end up on Windows clients, so nothing is assumed
from the computer it's built on.

**Reviews the UX, not just the interface.** In this order:
1. where things live: each screen as status, setup or work
2. setup and onboarding: every feature has a setup path
3. the workflow
4. Nielsen's usability heuristics
5. the configured guidelines
6. FileMaker-specific checks
7. the look

Findings go to `docs/review-notes.md` as decisions for you.

**Styles the interface** in the CadenceUX look or a client's brand: colour tokens with their
contrast checked, CSS variables with a dark mode for web viewer apps, and a theme for native
layouts.

**Guides the decisions:**

- FileMaker 26.0.3 and earlier: what extra code a job needs, and when to upgrade
- Native layouts, a web viewer app, or hybrid
- Relationships, ExecuteSQL, the Data API or OData, or native scripts
- Reviewing an existing system: the questions to ask first
- Which linter tests to build
- Security and deployment review

**And the habits underneath:** knowledge delegation, agentic time, briefing helper agents,
and reviewing again when the harness changes.

## Install

**Claude Code** (from the `cadenceux` plugin marketplace):

```bash
claude plugin marketplace add https://github.com/CadenceUX/cadenceux-skills.git
claude plugin install cadenceux-developer-experience@cadenceux
```

Install `fmp-dev-orchestrator@cadenceux` alongside it. If `cadenceux-dx` is still installed, uninstall it: this skill replaces it.

**claude.ai and Cowork:** Customize → Plugins → Add marketplace from GitHub →
`CadenceUX/cadenceux-skills`, then install **cadenceux-developer-experience**.

**Claude desktop app (macOS):** download [`cadenceux-developer-experience.skill`](https://github.com/CadenceUX/cadenceux-developer-experience-skill/releases/latest/download/cadenceux-developer-experience.skill) and
double-click it.

**Claude.ai in a browser, as a single skill:** Customize → Skills → upload
[`cadenceux-developer-experience.zip`](https://github.com/CadenceUX/cadenceux-developer-experience-skill/releases/latest/download/cadenceux-developer-experience.zip).

> Both files are attached to the latest [release](https://github.com/CadenceUX/cadenceux-developer-experience-skill/releases).
> Don't use GitHub's green **Code → Download ZIP** button or a release's **Source code (zip)**:
> those are snapshots of the repository, not a packaged skill, and Claude won't install them
> as one.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, fork it, adapt it. Attribute it.

Built and maintained by [Darrin Southern](https://www.linkedin.com/in/darrin-southern/) from [CadenceUX](https://cadenceux.com.au).
