# cadenceux-developer-experience: Changelog

Earlier entries are under the skill's previous name, cadenceux-dx.

## [3.3.1] - 2026-12-22

`beezwax-bbox-plugin` is retired.

### Changed

- `before-adk.md`: names bBox as a plug-in with no current skill.
- Eval `dx-defers-routing` fails an answer that says to install the retired skill.

### Verified

- `dx-defers-routing` on Sonnet 5.6 passes. `validate_skill.py` clean. Other evals not re-run.

## [3.3.0] - 2026-12-09

### Changed: six roles and six thinking hats, never twelve

Darrin decided on 6 Dec 2026 ("yes six and six"): a role isn't a hat, so the skill stops
counting six roles and six thinking hats as "the twelve hats". CadenceUX's website and the post
"Six Thinking Hats, One Developer" made the same change on 27 Nov 2026; the skill hadn't
followed. The old count also led to a wrong rule: "two or three hats" for each stage, when the
stages call one to four (the Orchestrator one, the Reviewer four).

- **`sprints-and-hats.md`:** retitled "Sprints, roles and thinking hats"; "Words used here"
  defines a role and a thinking hat, and says never "twelve hats"; a team member wears the hats
  their stage calls, one to four.
- **SKILL.md:** the same count in the one-person-or-a-team rule, and "never twelve hats" when
  explaining the model.
- **README:** the same.

### Added: Idea, deploy and Solution aren't stages

Decided by Darrin on 6 Dec 2026 ("yes keep both"), while drafting the role-by-role brief for the
skill and the blog series: deploy and Solution are two different things, and neither is a stage.

- **`sprints-and-hats.md`:** what each one is. Idea is where work starts, sized by the
  Orchestrator and turned into the brief by the Analyst. Deploy is the Orchestrator's call,
  made by the Developer after the before-deploy gate. Solution is the work in use, and its
  feedback becomes the next Idea.
- **SKILL.md and `stage-gates.md`:** one line each.

### Added: each change comes with its test (K7 and K8)

From the story Darrin approved on 9 Dec 2026, in two review rounds
(`docs/stories/2026-12-06-each-change-tested.md`; reviews in `docs/reviews/`). With an Agent
building, the developer testing a developer did by habit went missing: on a CadenceUX project,
six changes in a day were each checked in a preview after the build, with the changelog written
before any test ran.

- **`stage-gates.md`:** a new section, "Each change comes with its test". The change's test is
  shown before any file changes (test, story, direction, rules touched, where each part is
  tested, what can't be checked here) and the Agent goes ahead. After the build it runs with
  every earlier change's kept test. A failing test puts two locks on the work, and the Agent
  tells the Developer both: the next change waits until it passes or the Developer approves
  carrying on, recorded with the reason; the changelog entry and any release wait for a pass,
  approval or not. A one-line Tested note in the changelog only after a pass. Tests are kept in the project. A
  project with no way to run a test is named at the first change, with a harness proposed as its
  own work. The Developer gate and the one-off row ask for it.
- **SKILL.md:** the rule, applied on every task, and the Developer gate in its table.
- **`project-records.md`:** the changelog's Tested note.
- **`sprints-and-hats.md`:** the Developer role states its test first; the hand-back's Facts list
  the tests that ran, the earlier ones included.
- **`working-agentically.md`:** "Developer testing at the prompt": why the habit went missing, and
  why a solution an Agent writes has more to test than its schema.
- **The skill's brief:** K7 and K8, and the goal now reads "tested by the Agent as it builds and
  by people before deploy".

### Fixed before release: from a review in a fresh session

The review (9 Dec 2026) found two gaps in the rule as first written. Both were fixed on Darrin's
yes ("Yes, fix them").

- **The before-deploy gate now asks for every test to pass** (`SKILL.md`, `stage-gates.md`):
  every change's test and kept test passing, with no approval standing in for a pass, and each
  changelog entry with its Tested note. Before this, "a release waits for a pass" was in the
  rule's text but on no gate.
- **The Story line applies if the project has a brief** (`SKILL.md`, the template in
  `stage-gates.md`). A one-off change on a project with no brief is no longer sent to the
  Analyst. Say so, and name what the change is for.

### Evals (a change of their own, made before the skill's)

- `team-hats`: "two or three hats" becomes one to four, following the decision above.
- Two new cases: `six-and-six` and `idea-deploy-solution`.
- Both run on 3.2.1 and 3.3.0 on all three models: 3.2.1 says "twelve hats" on every model.
- Eight new cases for K7 and K8: `test-first`, `brief-check`, `evidence-measured`,
  `tested-line`, `untested-to-qa`, `kept-tests`, `earlier-tests-catch` and `untestable-named`;
  the existing `hands-off-referee` covers K8.3. Run on 3.2.1 first, on Haiku 5.5, Sonnet 5.5 and
  Opus 5.5 (`evals/results-2026-12-09-v3.2.1-k7-k8-baseline.md`); `evidence-measured` and
  `untested-to-qa` were then sharpened, because 3.2.1 already passed them. On this version
  (`evals/results-2026-12-09-v3.3.0-k7-k8.md`): Haiku 5.5 3/8, Sonnet 5.5 8/8, Opus 5.5 8/8,
  against 0/8, 1/8 and 1/8 on 3.2.1. (Haiku was first recorded as 4/8; the review found one
  grade that didn't match another, now corrected.)
- Before the review fixes, sharpened as their own change: `deploy-gate` (every test passing
  before deploy), `size-one-off` (no Analyst hand-off when there's no brief) and
  `evidence-measured` (the release never on the approval route). Ten cases ran on the fixed
  skill (`evals/results-2026-12-09-v3.3.0-review-fixes.md`): Haiku 5.5 6/10, Sonnet 5.5 10/10,
  Opus 5.5 10/10, with no `must_not` broken.

**Tested:** the K7 and K8 cases, sprint 7's cases and the cases the review fixes touch, on Haiku
5.5, Sonnet 5.5 and Opus 5.5 against 3.2.1, plus a review in a fresh session; not tested: the
other 48 cases on this version, and real FileMaker work. Haiku 5.5 misses one detail in several
cases.

## [3.2.1] - 2026-12-04

### Fixed: in an ADK project, the file doesn't go through the pull request

3.2.0 said native FileMaker work "usually isn't a pull request at all". It didn't say what follows
from that. ADK's `filemaker` edits (schema, scripts, layouts) and `adk deploy` write straight into
whichever file `adk.json` points at. No pull request, CI or merge stands in front of them, so if
`adk.json` points at the client's live file, the build is already in production. (Checked against
ADK 0.18.0's own skills: `adk deploy` stores the built HTML in the file through the `filemaker`
CLI, with nothing running in FileMaker.)

- **`ship-and-steward.md`,** a new section on the repo and the file:
  - what `/ship` covers in an ADK project, and what it can't see;
  - `adk.json` points at a development copy during the build, re-pointed with `adk connect`;
  - ask when a target isn't clearly a copy;
  - a commit that re-points `adk.json` at production is a deploy risk;
  - the hand-back lists the changes made in the file separately;
  - GitHub CI usually can't reach the file;
  - the deploy is `adk deploy` to production, after the before-deploy gate.
- **SKILL.md:** the `/ship` rule says the same in one sentence.
- **`security-deployment.md`:** "develop on a copy" now spells out what it means in an ADK
  project.
- **Evals:** one case, `ship-adk-file-track`.

## [3.2.0] - 2026-12-04

### Added: Claude Code's /ship and /steward

Claude Code added `/ship`: it commits and pushes, opens a pull request, reviews the change, and
then fixes CI failures, conflicts and review comments while it watches the pull request.
`/steward` does the watching without the review. Taken at face value, either would break two
of this skill's rules: never review your own build, and hands off the referee. And a merged
pull request looks like "done".

- **`references/ship-and-steward.md`** (new):
  - Both commands sit at the end of implementation: they're the pull-request code check.
  - A merged pull request isn't a deploy.
  - Only the Developer types `/ship`; the Agent can't start it.
  - Its review is hand-back evidence, not review and optimise.
  - The referee rule holds inside its fix loop: read every commit it pushed before QA testing.
  - Treat its first pull request as a new contractor's.
  - Before the first push: the repo's visibility, the client-material scrub
    (`cadenceux-github`), and the rule that a repo which deploys on merge needs the
    before-deploy gate first.
  - Merging is the Developer's call.
  - Its exact behaviour changes between Claude Code releases, so the page points to Claude
    Code's own description rather than copying it.
- **SKILL.md:** a rule pointing to the new page, and a Requirements row for the two commands.
- **`sprints-and-hats.md`, `linter-tests.md`, `working-agentically.md`:** one line each naming
  `/ship` where the pull-request check, the referee rule and the new-contractor habit already
  live.
- **Evals:** four cases (`ship-is-not-deploy`, `ship-review-is-hand-back`,
  `ship-fix-loop-referee`, `ship-first-time`) and a near miss (`ship-node-project`).

## [3.1.0] - 2026-11-28 (updated 2026-12-04)

### Added on 2026-12-04: ADK 0.18.0 and FileMaker 26.1.1

- `native-webviewer-hybrid.md`: starting a web viewer app from a published starter app
  (`adk app add --template crm`, with a locale suffix for another language), and why a starter
  app shortens the build but not the native-or-web decision.
- `security-deployment.md`: ADK 0.18's multi-file access repair (resets copies' unique IDs and
  authorizes each connected pair) as a deployment step with a preview and a way back; what a
  file opens with (global values, first window, field list order) checked before deploy; and
  FileMaker Server 26.1.1's automatic standby switchover against the agreed way back.
- `before-adk.md`: `GetToolDefinitions`, the released name of the tool-definitions function
  (early 26.1 material called it `CreateToolDefinitions`).

### Added on 2026-11-29: a brief first, the users' own test, and records kept with the solution

Asked for by Darrin on 29 Nov, from the fms-sweep project, which reached 0.9.50 without a brief:
its sprint log still says the needs brief is "not written yet". Darrin also asked whether to rename
the skill `cadenceux-fmp-adk-dx`. It keeps its name: Claude picks a skill by its description, not
its name. "adk" would mislead, because the skill also covers FileMaker without ADK, and "dx" is
the retired `cadenceux-dx`.

- **The project brief** (`references/project-brief.md`) replaces the needs brief as the
  Analyst's record, and works like a creative brief:
  - background and why now, who it's for, the goal
  - user stories, "As a…, I want…, so that…", each with acceptance tests and an ID
  - out of scope, constraints, how success is measured, and who approves
  - confirmed by the client before any design or build
  - every piece of work in a sprint plan names the story it serves; work with no story goes back
    to the Analyst
  - a brief reconstructed after the fact for a project already under way, marked as such
- **User testing** (`references/user-testing.md`): after QA testing, the Tester writes a test for
  the people who'll use the solution, from the stories, in their words, with no field or script
  names. It runs on a copy, and each piece of feedback is sorted into fix now, later or not doing.
  The users' acceptance is a before-deploy check.
- **Project records** (`references/project-records.md`):
  - every record has a status: Draft, Needs approval, or Approved by whom and when. Only the
    Developer approves, never the Agent.
  - every reply in a project ends with a table of all the project's records, what the reply did
    to each, and its status, so the Developer sees what's waiting on them.
  - at each release, a copy of the brief and the changelog goes inside the FileMaker file, for
    Developer Next. It travels the way the solution is updated: comment-only scripts in a
    `Project records` folder for schema deploys, and the update package for solutions that load
    their content from a URL or bundle, as OttoDeploy does. Not a table in the development copy:
    a deploy that migrates production's data would drop its rows.
- **Project config** asks how the solution is updated, and keeps the answer in a `records` key.
- **Reviews** (`references/reviews.md`), decided by Darrin on 29 Nov:
  - A brief review, a QA checklist and a user test are answered item by item, in the reviewer's
    own words, with no Pass or Fail buttons and no item skipped.
  - The Agent checks every answer is about its item. Empty, one-word, random or unrelated
    answers go back to the reviewer by name, and the gate stays open.
  - The Agent never writes a reviewer's answers, even when the Developer asks.
  - "Approved" is the only short answer accepted. Approved answers carry forward into the next
    round, and the reviewer can change one if the situation changes. A review is done when every
    item reads approved.
  - Each review is kept as its own record.
- **Several work streams** (`project-brief.md`): each stream (a skill, the solution, running it for
  a customer) gets its own brief and records. A brief that ships names no customer.
- **Tried on fms-sweep** the same day: what it taught the skill is in `project-records.md`.

Changed with it: SKILL.md's gates (Analyst, Planner, Tester, before deploy), the size rule, Write
it down, Disclosure and the description; `stage-gates.md`, `sprints-and-hats.md`,
`project-config.md` (and its instructions block) and the README. `docs/needs-brief.md` is read as
the brief in older projects.


A project's config, a UX review that covers more than the interface, and interface style. Asked
for by Darrin in the fms-sweep project, where a UX review missed that the dashboard held setup
steps and left out the Sweep setup.

### Added

- **Project config** (`references/project-config.md`). A project's target clients, design
  guidelines and interface style are asked once, in one message, and kept in
  `.cadenceux/config.json`. The guidelines are Apple's, Google's Material or Microsoft's Fluent,
  chosen per project with no default: a FileMaker web app can run on any client, and most
  FileMaker projects end up on Windows clients. Never written into `adk.json`, which ADK owns.
- **UX review** (`references/ux-review.md`), in this order:
  - information architecture: each screen as status, setup or work
  - setup and onboarding: every feature has a setup path
  - the workflow: a choice of the states that make sense, rather than tick boxes that combine
    into useless states
  - Nielsen's heuristics, paraphrased
  - the configured guidelines, checked on their live pages
  - FileMaker-specific checks
  - style

  Findings are recorded as decisions in `docs/review-notes.md`. Guideline text is never copied
  into a CadenceUX skill. The third-party `apple-design` skill is named for Apple's guidelines
  in depth, pinned and scanned.
- **Interface style** (`references/interface-style.md`):
  - the CadenceUX tokens from `cadenceux-keynote`'s deck design, with WCAG contrast calculated
    for each colour on white and on charcoal
  - CSS variables with a dark mode, and a FileMaker theme for native layouts
  - a client's own brand, and the platform default

### Changed

- SKILL.md:
  - a Project config section
  - three rows in the decisions table
  - the Reviewer's UX pass points to the UX review
  - Requirements: the config file, the guideline sites and `apple-design`
  - Relationship to other skills: `cadenceux-keynote` and `apple-design`
- Description and `plugin.json`: config, UX reviews and style.
- Evals: six new cases and two near misses.

### Verified

- Evals: see `evals/results-2026-11-28-v3.1.0.md`, against the released 3.0.0.

### Added after QA testing (pre-release)

QA testing (`docs/test-report-2026-11-28-v3.1.0.md`) sent back three findings. 3.1.0 hadn't
shipped, so they're fixed in it rather than in a new version.

- **A web viewer app's host clients.** The config call asks which FileMaker clients host a web
  viewer app, and records them in `clients` with it. A list holding only `webviewer` didn't say
  where to test.
- **The project's own instructions.** After writing the config, the config call offers a short
  section in the project's `AGENTS.md` or `CLAUDE.md` naming when to load this skill and
  `fmp-dev-orchestrator`: outside ADK's block, on the Developer's yes. In the trigger test Haiku
  loaded this skill for 3 of 30 requests it covers, and two rewordings of the description didn't
  change that; Sonnet loaded the right skill for 40 of 40. The description stays as it was.
- **Evals:** two new cases, `config-webviewer-host` and `config-instructions`; `config-first`
  also checks the host question; the `two-flags` prompt names FileMaker, so it can test
  triggering.

## [3.0.0] - 2026-11-27

Skill selection and the stack check go back to `fmp-dev-orchestrator`, which is a separate
skill again (4.0.0). This skill runs the work: the stages, the thinking hats, the gates before
deploy and the decisions around the code. Major version because it no longer routes on its own.

### Changed

- SKILL.md: Steps 0 to 2 (stack check, is ADK available, route the task) and "Requests that
  span skills" move to `fmp-dev-orchestrator`. A short section, "Selecting skills and checking
  the stack", hands both over and gives the orchestrator's install line when it's missing. The
  rule that file changes go through ADK, never clipboard XML, stays.
- `scripts/stack_check.py` and `references/stack-check.md` move to `fmp-dev-orchestrator`.
- The self-check fetches this repo's VERSION when the orchestrator isn't there to check it.
- Description, README and `plugin.json`: what it directs and decides, and that it works with
  `fmp-dev-orchestrator`. "Relationship to other skills" names the orchestrator as the skill that
  answers the Orchestrator's "which skill" question.
- 2.0.0 said it replaced `fmp-dev-orchestrator`. It doesn't: install both.
- Eval cases: the routing and stack cases move to `fmp-dev-orchestrator`'s evals; new
  `dx-defers-routing` and `dx-defers-stack`; `replaces-dx` rewritten.

### Verified

- Evals: see `evals/results-2026-11-27-v3.0.0.md`, against the released 2.0.0.

## [2.0.0] - 2026-11-26 (updated 2026-11-27, pre-release)

Renamed to `cadenceux-developer-experience`, and the skill now directs agentic FileMaker work as
the Orchestrator's skill: six stages in agile sprints, the thinking hats each stage calls, and a
gate at every stage. 2.0.0 hadn't shipped (no tag pushed, no release, not on the marketplace),
so the first draft of 2.0.0 was reworked in place rather than bumped. The stages, hats and gates
in `references/sprints-and-hats.md` and `references/stage-gates.md` are the source for the "Six
Thinking Hats, One Developer" post and its graphic.

### Changed: the name

- `cadenceux-dx` becomes `cadenceux-developer-experience`: "dx" isn't widely known yet, and the
  full words say what the skill is. Major version because installs change name.
- It **replaces** `cadenceux-dx` (and, before it, `fmp-dev-orchestrator`). The generated twins
  from the first draft are gone: `maintainer/build_twins.py`, the twin version offsets, the
  "earlier names" note in SKILL.md and "Also published as" in `plugin.json`. SKILL.md, the README
  and `references/stack-check.md` now say to uninstall the old names.
- `scripts/stack_check.py` still reads `same_as` groups in `versions.json`; its comment no longer
  names the twins.
- Self-check and README links point to `CadenceUX/cadenceux-developer-experience-skill`.
- The description is shorter (849 of 1,024 characters, from 953) and leads with directing the
  process; routing and the stack check stay in it.

### Added

- **The stages, in order:** Analyst (needs analysis), Planner (sprint planning), Architect
  (solution design), Developer (implementation), Tester (QA testing), Reviewer (review and
  optimise), then deploy. Six development roles and six thinking hats are the twelve hats.
- **The Orchestrator is the Blue hat across the whole process, not a stage.** It calls each
  stage and chooses the skill and the thinking for it; the Developer (the person) is the
  Orchestrator, and this skill is the Orchestrator's skill. After review it decides: another
  sprint, and from which stage, or deploy.
- **QA testing before review.** The Reviewer judges the whole result against the need and
  checks the tests tested the right thing; a pull-request code check stays inside
  implementation.
- **Rework goes to the stage that owns the problem:** a bug to the Developer role, a design that
  won't work to the Architect, a plan that missed something to the Planner, a changed need to
  the Analyst. QA testing sends failures straight back. The next sprint starts at the earliest
  owning stage.
- **Thinking hats called by stage**, by meaning (Facts, Feelings, Caution, Value, Ideas,
  Process), each with the question it asks there. De Bono's rule: the Blue hat decides which
  hat is worn when. Implementation has no Ideas hat: Agents are generous with ideas, so the
  Orchestrator calls the hats they skip.
- **`references/stage-gates.md`:** for each stage, what to ask, what must be true before the
  work moves on, and the record it leaves (needs brief, sprint plan, design decision record,
  build hand-back, test report, review notes); the before-deploy gate (security sweep clean or
  findings accepted in writing, server side to `cadenceux-fms-security`; tested on a copy on
  each client; verified backup and rollback; release notes and changelog with the why; the
  client's yes) and its release checklist; default record files under `docs/`. The Agent never
  marks its own gate as passed.
- **A size threshold:** a one-off change names its stage and gate inline; multi-step work gets a
  sprint plan and a sprint log; a project gets the full cycle.
- **One person or a team:** solo, change hats when you change stage, write the hand-back even to
  yourself, never review your own build; in a team, wear your stage's two or three hats, borrow
  a neighbour's, and at sprint planning and review everyone wears the same hat at once.
- **Standard practice and CadenceUX's own, marked.** Standard: de Bono's hats and parallel
  thinking, sprint planning and review, backlog refinement, a pull-request check, Scrum's fixed
  time box, definitions of ready and done, quality gates, decision records, test reports, code
  review, release checklists. CadenceUX's own: the Orchestrator as Blue hat, a sprint as one
  pass from whichever stage the work goes back to, the Planner role, needs analysis in every
  sprint, the hats and questions per stage, a gate at every stage.
- Kept from the first draft: hands off the referee (`linter-tests.md`), document the why
  (`working-agentically.md`), reviewing web viewer apps in FileMaker terms, estimates in sprints
  with a real re-estimate case, token cost per job.

### Removed (from the first draft of 2.0.0)

- The lead, support and visit grid of thinking hats on every development hat.
- Launch as a stage, and the Orchestrator as the last hat. Deploy is the Orchestrator's gate.
- The generated twins and `maintainer/` (see above).

### Changed

- `working-agentically.md`: where the Developer's time goes, by stage; hand-backs use Facts,
  Caution, Feelings, Process.
- `security-deployment.md`: the before-deployment list now includes the security sweep, release
  notes with the why and the client's yes, and points to the before-deploy gate.
- `reviewing-systems.md`: "the questions, by hat" becomes "by role".
- Eval cases: 16 new or rewritten for this model (`replaces-dx`, `twelve-hats`, `which-stage`,
  `hats-per-stage`, `architect-stage`, `deploy-gate`, `agent-own-gate`, `hand-back`,
  `rework-routing`, `qa-sends-back`, `sprint-update`, `size-one-off`, `size-multi-step`,
  `solo-review`, `team-hats`, `standard-or-ours`); `earlier-names`, `six-hats`, `which-hat`,
  `launch-gate` and `thinking-hats` removed.

### Verified

- Evals: `evals/results-2026-11-27-v2.0.0.md`. On the 16 new and rewritten cases the released
  cadenceux-dx 1.0.2 (Sonnet) passed none in full (7 partly); the reworked 2.0.0 passed 16 of 16
  on Sonnet and Opus and 13 of 16 on Haiku (2 partly, 1 borderline fail), after five fixes from
  the first run (stage order and the Blue hat; reading the log first; the three solo rules
  together; the standard practice behind the gates listed in place; reviewing the Agent's build
  versus reviewing an existing system). Seven regression cases pass on Haiku and Sonnet.
- Not tested: near-miss and trigger tuning of the new description, use in a real session.
- `validate_skill.py` (cadenceux-skill-creator 2.4.3) clean.

## [1.0.2] — 2026-11-24

`fmp-dev-orchestrator` returns as this skill under its earlier name, built from this repo.

### Added

- `maintainer/build_orchestrator.py` writes `fmp-dev-orchestrator` (3.0.2 for this release:
  this version with the major number plus 2) from this repo's SKILL.md, `references/`,
  `scripts/` and evals. It changes only the name, version, self-check links and the
  relationship note, and stops if any of those no longer match.

### Changed

- "Relationship to other skills", the README and `references/stack-check.md` call
  `fmp-dev-orchestrator` this skill's earlier name rather than a retired one. If both are
  loaded, use `cadenceux-dx` and suggest uninstalling either.
- `scripts/stack_check.py` reads `same_as` in `versions.json`: when both names are installed it
  notes "same skill as …: keep one", and neither is listed as not installed while the other is.
- Eval case `retired-orchestrator` replaced by `orchestrator-same-skill`.

### Verified

- Evals: `orchestrator-same-skill` passes on Haiku, Sonnet and Opus for both cadenceux-dx 1.0.2
  and fmp-dev-orchestrator 3.0.2 (the released versions fail it on Sonnet), and the orchestrator
  copy passes `add-field-adk` on all three; see `evals/results-2026-11-24-v1.0.2.md`.
- Stack check run on macOS against the new `versions.json`; the both, one and neither cases
  tested.
- `validate_skill.py` clean on both; `cadenceux-github` scanners clean.

## [1.0.1] — 2026-11-24

Claris's FileMaker Agentic Development Kit (ADK) 0.17.0, which adds 64-bit Windows.

### Fixed

- `scripts/stack_check.py` looked for ADK only in its macOS folder, so on Windows it reported
  ADK as not installed unless `adk` was on PATH. It now looks in `%LOCALAPPDATA%\ADK\bin\adk.exe`
  on Windows. FileMaker Pro's version still can't be read on Windows; the check says so and how
  to find it, as before.

### Verified

- Stack check run against ADK 0.17.0 (build 60) on macOS: ADK, plugin, MCP server and standards
  pack all read correctly. The Windows path checked by loading the script with Windows settings;
  not run on a Windows machine.
- Every ADK command the guides name is still in `adk --help` for 0.17.0.
- `validate_skill.py` clean.

## [1.0.0] — 2026-11-19

First release, using `cadenceux-skill-creator` 2.4.2. Replaces `fmp-dev-orchestrator` (2.1.3),
which is retired: its routing and stack check move here, rewritten for Claris's FileMaker
Agentic Development Kit (ADK 0.16.0), and the skill now carries the developer-experience
judgement the other CadenceUX skills don't.

### Added

- **Decision guides**, each with the options, their costs and a default:
  `before-adk.md` (FileMaker 26.0.3 and earlier: workarounds 26.1 replaces, reading a solution
  without ADK, when a plug-in is the answer), `native-webviewer-hybrid.md`, `data-access.md`
  (relationships, ExecuteSQL, the Data API and OData, scripts), `reviewing-systems.md` (the
  questions to ask before reading a solution), `linter-tests.md` and
  `security-deployment.md`.
- **`working-agentically.md`:** knowledge delegation, agentic time, the four hats (analyst,
  architect, developer, tester), briefs, documentation and reviewing when the harness changes,
  from the Train Your FileMaker AI Agent class and the DigFM talk.
- Routing for the `cadenceux` standards pack (`cadenceux-filemaker-standards@cadenceux`),
  `cadenceux-fms-security` and `cadenceux-github`.

### Changed from fmp-dev-orchestrator 2.1.3

- ADT is now ADK. ADK detection works in any harness (skills, `adk-mcp` tools, or the `adk`
  command), and the rule stands: anything that reads or changes the file goes through ADK.
- `scripts/stack_check.py` checks ADK against Claris's ADK manifest and `adk doctor`, FileMaker
  Pro against ADK's minimum (26.1, from `versions.json` `requirements`), flags testing builds
  newer than Claris's public release and old ADT preview installs, and reads the ADK project's
  standards pack and each web viewer app's `@adk/fmdapi` version. It reports its own version
  under the running skill's name.
- Version numbers are published now that ADK is public; the preview-version rules are gone.

### Verified

- `scripts/stack_check.py` run against ADK 0.16.0 (build 54), FileMaker Pro 26.1.1 and 26.1.2,
  and an ADK project using the `cadenceux` pack.
- Every ADK command the guides name checked against `adk --help` for 0.16.0.
- Evals: 10 cases on Haiku, Sonnet and Opus, all passing after fixes (orchestrator 2.1.3
  baseline 1 of 10); see `evals/results-2026-11-19-v1.0.0.md`.
- `validate_skill.py` clean; `cadenceux-github` scanners clean.
