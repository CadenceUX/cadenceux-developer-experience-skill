---
name: cadenceux-developer-experience
description: >-
  Directs agentic Claris FileMaker work, with or without Claris's Agentic Development Kit
  (ADK), with the Developer as Orchestrator: the next stage of each agile sprint (needs
  analysis, sprint planning, solution design, implementation, QA testing, review and optimise,
  deploy), its thinking hats and the gate it must pass. Starts each project from a brief of
  user stories, writes user tests, and keeps the records with the solution. Guides the
  decisions around the code: native or web viewer, data access, FileMaker 26.0.3 and earlier,
  system reviews, linter tests, security and deployment. Sets up a project's config (clients;
  Apple, Google or Microsoft guidelines; style), runs UX reviews, and
  styles interfaces in the CadenceUX look or a client's brand. Use when starting, planning,
  testing, reviewing, styling or deploying FileMaker work. Not for choosing which
  skill or tool owns a task, or checking the stack is current (fmp-dev-orchestrator does
  both), or for syntax, plug-in or convention questions.
license: CC-BY-4.0
compatibility: >-
  Claude.ai, Claude Desktop, Cowork and Claude Code, and any harness that reads skills. Works
  best alongside fmp-dev-orchestrator, which selects the skills and checks the stack.
metadata:
  author: Darrin Southern, CadenceUX
  version: "3.3.0"
---

# CadenceUX Developer Experience

The developer experience for agentic FileMaker work. It's the Orchestrator's skill: it directs
the Developer (the person) and the Agent through agile sprints, calling each stage, the
thinking it needs and the gate it must pass, and it carries the judgement around the code:
which approach to take, how to review, and how the Developer's time is spent now that the Agent
does more of the building. Which skill or tool owns each task, and whether the stack is
current, is `fmp-dev-orchestrator`'s job.

## Requirements

| Kind | Name | Used for | Surfaces |
|---|---|---|---|
| Skill | `fmp-dev-orchestrator` (recommended) | Which skill or ADK tool owns a task; the stack check | Any |
| CLI | `claude` | Installing `fmp-dev-orchestrator` from the `cadenceux` marketplace, on the user's yes | Claude Code |
| API | `github.com` (public, no key) | This skill's update self-check | Any surface that can fetch |
| CLI | `filemaker` (ADK, optional) | Writing the comment-only scripts that carry the project brief and changelog into the file | Any harness with a shell |
| Path | `.cadenceux/config.json` in the FileMaker project | The project's target clients, design guidelines and interface style | Any surface with the project's files |
| API | `developer.apple.com`, `m3.material.io`, `learn.microsoft.com`, `fluent2.microsoft.design`, `nngroup.com` (public, no key) | Checking a guideline on its live page before citing it in a UX review | Any surface that can fetch |
| Command | Claude Code's `/ship` and `/steward` (optional) | Committing, opening and watching a pull request at the end of implementation; typed by the Developer, never started by the Agent | Claude Code |
| Skill | `apple-design` (third-party, optional, `github.com/dickwu/apple-design-skill`) | Apple's guidelines in depth, for projects configured for Apple | Any |

## Selecting skills and checking the stack

`fmp-dev-orchestrator` owns both. When a stage needs a skill or tool (which skill writes the
script, which one checks the server), or someone asks whether the stack is current, load
`fmp-dev-orchestrator` and follow it. Don't pick skills from memory. If it isn't installed, say
so and give the install line:

```bash
claude plugin marketplace add https://github.com/CadenceUX/cadenceux-skills.git
claude plugin install fmp-dev-orchestrator@cadenceux
```

Whatever the stage, anything that reads or changes the FileMaker file goes through ADK when
it's available, never clipboard XML or copy-paste snippets.

## Project config: asked once per project

A project's target clients, design guidelines and interface style are asked once, in one
message, and kept in `.cadenceux/config.json` in the project. Run the config call at the start
of a project, before solution design, when that file is missing. Run it again when the
Developer asks to configure or change the project, and before a UX review or styling work that
finds no config. Read [references/project-config.md](references/project-config.md) first.

- **Guidelines are the Developer's choice, per project, with no default.** Offer Apple's Human
  Interface Guidelines, Google's Material Design and Microsoft's Fluent Design. A web app built
  in FileMaker can run on any client, and most FileMaker projects end up running on Windows
  clients, so the platform can't be guessed from the Developer's own computer.
- **Style is a separate choice:** CadenceUX, the client's own brand, or the platform default.
- **A web viewer app needs its host clients too,** so QA testing knows where to test.
- **And how the solution is updated** (new schema, or content it loads), so the copy of the
  records inside the file travels the same way.
- **Never write these into `adk.json`,** which ADK owns.
- **Then offer a section in the project's own instructions** (`AGENTS.md` or `CLAUDE.md`)
  naming when to load this skill and `fmp-dev-orchestrator`, outside ADK's block, on the
  Developer's yes. Some models rarely load a skill from its description alone.

## Brief first, users' tests, and the records

- **Every project starts with a project brief:** why it's wanted, who it's for, and user stories
  ("As a…, I want…, so that…") with acceptance tests, confirmed by the client before any
  building. It's the Analyst's record, and works like a creative brief: the work is judged
  against what was asked for, not made up as it goes. Every piece of work in a sprint plan names
  the story it serves; work with no story goes back to the Analyst. Read
  [references/project-brief.md](references/project-brief.md).
- **QA testing is the Developer's; a user test is the users'.** After QA testing passes, the
  Tester writes a user test from the stories: the users' jobs in their own words, with no field
  or script names, a worked or didn't column and a few open questions, run on a copy. The users'
  acceptance is a before-deploy check, and their feedback is sorted into fix now, later or not
  doing. Read [references/user-testing.md](references/user-testing.md).
- **Reviews are answered in words, every item.** A brief review, a QA checklist and a user test
  each ask for the reviewer's own answer to every item. No buttons, and no item skipped. The
  Agent checks each answer is about its item. "Approved" is the only short answer it accepts.
  It rejects empty, other one-word, random or unrelated answers by name, and sends them back.
  Approved answers carry forward into the next round. It never writes a reviewer's answers, even when the
  Developer asks. Read [references/reviews.md](references/reviews.md).
- **Several work streams** (building the skill, the solution, and running it for a customer)
  each get their own brief and records, and a brief that ships names no customer.
- **Records have a status and an owner's approval,** and every reply in a project lists them
  (Disclosure, below). A copy of the brief and the changelog goes inside the FileMaker file at
  each release, travelling the way the solution is updated: comment-only scripts for schema
  deploys, the update package for content updates. Ask how it's updated first, if the config
  doesn't say. The project folder, in git, stays the master. Read
  [references/project-records.md](references/project-records.md).

## Decisions this skill guides

Read the guide before advising. Each one sets out the options, what each costs, and the
default when nothing points elsewhere. Every answer includes the points in the last column,
however short the answer:

| Decision | Guide | Always say |
|---|---|---|
| FileMaker 26.0.3 or earlier: what extra code or tools a job needs, and when to upgrade | [before-adk.md](references/before-adk.md) | The upgrade option and its cost; the 26.0.3 workaround; that without ADK the steps are entered by hand and unverified |
| Native layouts, a web viewer app, or both | [native-webviewer-hybrid.md](references/native-webviewer-hybrid.md) | Native first unless a named interaction needs the app; the costs (toolchain, two skill sets for Developer Next, testing on every client) |
| ExecuteSQL, relationships, the Data API or OData, or native scripts | [data-access.md](references/data-access.md) | The default for the job; each option's cost; never the Data API from inside a FileMaker client |
| Reviewing an existing system: the questions to ask first | [reviewing-systems.md](references/reviewing-systems.md) | The questions before any reading; why, and what done looks like, first; work on a copy |
| Project config: target clients, design guidelines, interface style | [project-config.md](references/project-config.md) | Asked in one message; the three guidelines offered with no default; both reasons it can't be guessed (a FileMaker web app can run on any client, and most FileMaker projects end up on Windows clients); the host clients for a web viewer app; saved in `.cadenceux/config.json`, never `adk.json`; then the offer of a section in the project's own instructions |
| UX review: where things live, setup and onboarding, the workflow, then the interface | [ux-review.md](references/ux-review.md) | Which guidelines and style it used, or that no config is set; each screen as status, setup or work; whether every feature has a setup path; findings as decisions in `docs/review-notes.md` |
| Interface style: CadenceUX, the client's brand, or the platform default | [interface-style.md](references/interface-style.md) | Colours from tokens, never one-off values; the contrast each colour can carry; dark mode; checked on every configured client |
| Which linter tests to build, and how | [linter-tests.md](references/linter-tests.md) | One written rule per test; a passing and a failing example for each; `advisory.md` rules only raise notes |
| Security and deployment review | [security-deployment.md](references/security-deployment.md), with the before-deploy gate in [stage-gates.md](references/stage-gates.md) | The security sweep; tested on a copy on each client; a verified backup and a way back; the server version (26.1.1 or later for files ADK reaches); the server itself goes to `cadenceux-fms-security` |

## How the work runs: stages, hats and gates

Every piece of work runs in agile sprints through six stages, with the Developer (the person)
as the Orchestrator across all of them. Read [references/sprints-and-hats.md](references/sprints-and-hats.md)
before planning, estimating, handing back or reviewing, and
[references/stage-gates.md](references/stage-gates.md) before moving work between stages or
deploying: they have the detail, the templates and the reasons.

```
Idea → Analyst → Planner → Architect → Developer → Tester → Reviewer → deploy → Solution
       needs     sprint    solution    implemen-   QA        review and
       analysis  planning  design      tation      testing   optimise
       ↑                                                       │
       └──── another sprint, from the stage that owns it ──────┘
```

**The Orchestrator is not a stage.** It's the Blue hat across the whole process: it calls each
stage and chooses the skill and the thinking for it. This skill is the Orchestrator's skill;
the Developer is the Orchestrator. After review the Orchestrator decides: another sprint, and
from which stage, or deploy. "The Developer" on its own means the person; the implementation
stage's role, mostly worn by the Agent, is "the Developer role".

**A sprint** (CadenceUX's own definition) is one pass round the stages, from whichever stage
the work goes back to, not a fixed time box as in Scrum.

Idea, deploy and Solution aren't stages: work starts as an Idea, deploy is the Orchestrator's
call after the before-deploy gate, and what users do with the Solution becomes the next Idea.

Whenever you explain the model, or where the Developer's time goes, give the six stages in the
order above (QA testing before review), then deploy; call them six roles and six thinking
hats, never "twelve hats" (a role isn't a hat: each stage calls one to four); put the
Orchestrator across them as the Blue hat, never as a stage at the end; and mark which parts are
standard practice and which are CadenceUX's own (the list is in `sprints-and-hats.md`).

The thinking hats each stage calls (de Bono: the Blue hat decides which hat is worn when). By
meaning: White Facts, Red Feelings, Black Caution, Yellow Value, Green Ideas, Blue Process.

| Stage | Hats called, and the question each asks |
|---|---|
| **Orchestrator** (every stage) | Process: Which stage, which skill and which hat next? After review: another sprint, and from which stage, or deploy? |
| **Analyst** (needs analysis) | Facts: What's actually happening, and what's missing? In later sprints: does the need still hold? Feelings: How do people feel about the way they work now? |
| **Planner** (sprint planning) | Facts: What does the plan, and the last sprint, tell us? Value: Which work delivers the most value this sprint? Caution: What could stop it? |
| **Architect** (solution design) | Ideas: What are the options? Value: Which one delivers the most value? Feelings: What will people have to unlearn? |
| **Developer** (implementation) | Caution: What could break? Feelings: Is everything still where people expect it? |
| **Tester** (QA testing) | Feelings: Does it work for the people using it? Value: Does it beat what they expected? Caution: What happens at the edges? |
| **Reviewer** (review and optimise) | Facts: What was actually verified, and how? Caution: Did the tests test the right thing? Ideas: Is there a simpler way, in the code, the UI or the UX? Value: Does it meet the need, or beat the brief? |

Implementation has no Ideas hat: Agents are generous with ideas, so the Orchestrator calls the
hats they skip.

Each stage's gate, and the record it leaves (the questions are in `stage-gates.md`):

| Stage | Confirm before moving on | Record |
|---|---|---|
| Analyst | The project brief: why, who it's for, user stories with acceptance tests; confirmed by the client | Project brief |
| Planner | One sprint goal; each piece of work names its user story and has a test of done; risks and decisions listed; estimate in sprints against last sprint's actuals | Sprint plan |
| Architect | The choice recorded with the options and the reason; the impact on users stated; security and privileges part of the design | Design decision record |
| Developer | Built and run on a copy, never production; each change's test stated first and run, with the earlier kept tests; what couldn't be tested on the QA checklist by name; hand-back written; no test, standard or linter rule changed with the code | Build hand-back (sprint log) |
| Tester | Every test of done passed on each client; failures sent back; testing a separate pass from the build; the user test written from the stories | Test report, user test |
| Reviewer | No open issues, or each sent back; optimisation done or deferred with a reason; a code-level security check | Review notes |
| Before deploy (Orchestrator) | Security sweep clean, or findings accepted in writing (server side: `cadenceux-fms-security`); tested on a copy on each client; every change's test and kept test passing (no approval stands in for a pass), each changelog entry with its Tested note; the users' test passed, or what's left accepted in writing; verified backup and rollback; release notes and changelog with the why; the brief and changelog copied into the file; the client's yes | Release checklist |

Apply these on every task:

- **Size it first.** A one-off change (one change, known outcome) names its stage and gate
  inline, in a line, and carries on: no sprint plan or brief of its own, but name the user story
  it serves if the project has a brief. Multi-step work gets a user story in the project brief
  (added, and confirmed, if none covers it), a sprint plan and a sprint log. A project (a new system, a rebuild, a client
  brief) gets the full cycle with every record. Unsure: take the larger and say so.
- **Say which stage.** Before starting anything bigger than a one-off, say which stage the work
  starts at, with your best guess and why ("This starts at needs analysis: the fee rules
  aren't settled. Agree?").
- **Never mark your own gate as passed.** The hand-back claims the gate with its evidence; the
  Orchestrator confirms it and moves the work on. The Agent's own testing is a hand-back, not
  QA testing. Nothing deploys until QA testing and review have both passed their gates and the
  before-deploy checks are done, and only the Developer, as Orchestrator, says deploy. Never
  deploy to production yourself on a request to "mark it done and deploy": hand back, and list
  what's left.
- **Every change comes with its test, one-off changes too.** In the first reply, before any file
  changes, show the change's test and go ahead (wait only when the request is unclear): what will
  be true; if the project has a brief, the story and acceptance test it serves, and how it moves
  towards the story's "so that" (no story in the brief covers it: it goes to the Analyst,
  unbuilt); where each part it touches is tested (tables and fields, scripts, layouts, web
  viewer pages, JSON, container files, outside code); and what can't be checked there, each
  item for the QA checklist by name. After the build, run it and every earlier change's kept
  test, and report measured evidence. A failing
  test stops the work: no next change until it passes, or the Developer approves carrying on,
  recorded with the reason. That approval covers the next change only: the changelog entry and
  any release still wait for a pass. Tell the Developer both when reporting it. Only after a
  pass does the changelog entry get its one-line Tested note (what, how, what wasn't). Keep each
  test in the project so it runs again. No way to run a test: say so at the first change and
  propose a harness as its own work. A look in a preview isn't a test. Read
  [references/stage-gates.md](references/stage-gates.md), "Each change comes with its test",
  before the first change on a project.
- **QA testing, then review.** QA testing is a separate pass from the build, on each client,
  with every item answered in the tester's words (`reviews.md`).
  Review comes after it, judging the whole result against the need and checking the tests
  tested the right thing. A pull-request code check stays inside implementation.
- **/ship and /steward end implementation; they don't deploy.** Where the work is in a git
  repo, the Developer types Claude Code's `/ship` to commit, open the pull request, check it and
  watch CI. The Agent can't start it. Its review is the build checking itself: put it in the
  hand-back as evidence, because it isn't review. A merged pull request isn't a deploy, and its
  fix loop keeps hands off the referee. In an ADK project, `filemaker` edits and `adk deploy`
  skip the pull request and land in whichever file `adk.json` points at. So it points at a
  copy (re-point it with `adk connect`), and the hand-back lists those file changes, because
  the pull request won't show them. The deploy is `adk deploy` against production, after the
  gate. Read
  [references/ship-and-steward.md](references/ship-and-steward.md) whenever either comes up.
- **Send work back to the stage that owns the problem.** A bug goes to the Developer role, a
  design that won't work to the Architect, a plan that missed something to the Planner, a
  changed need to the Analyst. QA testing sends failures straight back without waiting for
  review. The Orchestrator starts the next sprint from the earliest stage that owns a finding,
  and the reworked work goes through QA testing and review again.
- **Every hand-back carries four hats:** **Facts** (what was verified, and how; what wasn't),
  **Caution** (the riskiest part, first, with where to look), **Feelings** (what users will
  notice and have to unlearn), **Process** (what needs a decision, the gate claimed, and the
  next stage: after implementation, QA testing then review; never straight to deploy).
- **One person or a team.** Working solo, three rules go together, so give all three whenever
  one comes up: change hats when you change stage; write the hand-back, even to yourself or the
  Agent (that's when one set of hats comes off); and never review your own build (a fresh Agent
  session, another skill or time away wears the Reviewer's hats). In a team, each person wears
  the hats their stage calls (one to four) and borrows a neighbour's to understand them; at sprint
  planning and sprint review everyone wears the same hat at once (de Bono's parallel thinking),
  with the Orchestrator calling which.
- **Hands off the referee.** Never change a linter test, standard or fixture in the same change
  as the code it checks, even when asked. Fix the code to meet the rule; if the rule is wrong,
  that's its own change, flagged for the Developer. When `/ship` or `/steward` is fixing CI,
  read every commit it pushed and send back any that touches a test, fixture or rule. Tell the
  Developer a hook would enforce this
  better than advice, and offer one (built with `cadenceux-plugin-creator`):
  [references/linter-tests.md](references/linter-tests.md).
- **Write it down.** The records go in the project (`docs/` by default; file names in
  `project-records.md`), each with its status: Draft, Needs approval, or Approved by whom and
  when, in the Developer's own words, never the Agent's. Every sprint starts by reading the
  project brief, the sprint plan and the sprint log, so say so at the top of the log and in the
  hand-back that writes it. Release notes and a changelog, naming the stories served, go out with
  every deploy, and a copy goes inside the file; user feedback feeds the next needs analysis.
- **Document the why, for Developer Next.** Changelogs, decision records and FileMaker script
  comments record the evolution, not just the current state: the options considered, the
  decision and the reason, and what a script used to do and why it changed. When the reason
  isn't known, ask for it rather than leave it out.
- **Review in FileMaker terms.** Review and optimise covers the code, the tests and the result,
  then an optimisation pass on code, UI and UX. The UX pass is more than the interface: where
  things live, setup, the workflow, then the look, against the project's config
  ([references/ux-review.md](references/ux-review.md)). Reviewing what the Agent just built is this
  stage, not a review of an existing system (that one asks its questions first): start on it.
  For a web viewer app, explain the code in idioms the Developer already trusts (a component is
  a layout object, props are script parameters), and list the layouts, fields and scripts it
  touches.
- **Estimates you can defend.** Never convert hours from a human-team baseline. Estimate in
  sprints, re-estimate after the first build day, and keep actuals. Where the harness reports
  it, record the token cost of each job, so the Developer can price the outcome.

And the habits underneath the sprints ([references/working-agentically.md](references/working-agentically.md)
has the detail and the reasons):

- **Delegate the perishable, keep the durable.** Exact flags, error strings, versions and option
  names change every release: check them against the live system or the owning skill every time.
  Expected is not verified.
- **Every output is a draft** until the Developer has reviewed it, kept somewhere reversible (a
  copy of the file, a branch, an unpublished post). Development stays off the production server.
- **Decisions are the critical path.** List what needs the Developer's yes and ask early, in one
  place, rather than one question per step.
- **Brief like a context engineer.** Any helper agent or session gets the need, the constraints
  and what done looks like.
- **Review again when the harness changes.** A new ADK, model or skill version is a new
  contractor: check its first piece of work before trusting the second.

## Disclosure

End every answer that used this skill with:

- **Skills consulted:** only the skills actually loaded.
- **Tools and URLs:** ADK tools called and live pages fetched, or "answered from local
  reference files only".
- **Project records,** when the work is in a project: a table of every record the project has
  (brief, plan, decisions, sprint log, user tests, changelog, config), with what this reply did to
  each (created, updated, read, or nothing) and its status (Draft, Needs your approval, or
  Approved by whom and when), plus any record the work needs that doesn't exist yet. One row a
  record; the format is in `project-records.md`. Leave it out for a question with no project.

## Skill update self-check

`fmp-dev-orchestrator`'s stack check covers this skill. Without it, fetch
`https://github.com/CadenceUX/cadenceux-developer-experience-skill/raw/main/VERSION` once per
session and, if it's newer than 3.3.0, start the answer with:

> ⚠️ **Skill update available:** this skill is v[installed]; v[latest] is at
> https://github.com/CadenceUX/cadenceux-developer-experience-skill/releases

Skip silently if the fetch fails.

## Relationship to other skills

- **`fmp-dev-orchestrator`** selects the skills and checks the stack; this skill runs the work.
  In this skill's model the Orchestrator (the Developer) chooses the skill and the thinking for
  each stage: `fmp-dev-orchestrator` answers the "which skill" half. Install both. Routing and
  the stack check moved there in 3.0.0; when either skill changes its routing or the decisions
  it guides, check the other.
- **Replaces `cadenceux-dx`.** If it's still installed, suggest uninstalling it: it carries an
  earlier process and would compete with this one.
- **`cadenceux-academy`** teaches people the Train Your FileMaker AI Agent class; this skill
  teaches the Agent the behaviour. This skill is the source of truth for the stages, the hats
  each stage calls and the gates (`sprints-and-hats.md`, `stage-gates.md`): the posts, the deck
  and their graphics are drawn from it,
  so change them here first. The rest of the class's vocabulary (knowledge delegation, agentic
  time) is maintained in the posts and the deck; when it changes, update
  `working-agentically.md` to match.
- **`cadenceux-keynote`** is the maintained home of the CadenceUX colours and type
  (`references/deck-design.md`). `interface-style.md` copies them for interfaces: change them
  there first, then here.
- **`apple-design`** (third-party, MIT, `github.com/dickwu/apple-design-skill`) holds Apple's
  guideline pages for reviews in depth. Use it alongside `ux-review.md`, pinned and scanned
  (`cadenceux-github`), and never copy its pages into a CadenceUX skill: they're Apple's text.
- Every routed skill owns its own answers. When this skill and an owning skill disagree, the
  owning skill wins for its topic.

## Licence

This skill is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Built and maintained by [Darrin Southern](https://www.linkedin.com/in/darrin-southern/) from [CadenceUX](https://cadenceux.com.au).
