# Sprint log: cadenceux-developer-experience

Newest first. Every sprint starts by reading `docs/plan.md` and this file.
From sprint 3 the model changed; read sprint 3 and the CHANGELOG before the plan's goals.

## Sprint 8, 2026-12-09: each change comes with its test, K7 and K8 (started from: needs analysis)

Started from needs analysis: the story `docs/stories/2026-12-06-each-change-tested.md`, approved
by Darrin on 9 Dec 2026 in two review rounds (`docs/reviews/2026-12-09-each-change-tested.md`
and `…-round-2.md`). K7 and K8 and the reworded goal are in `docs/project-brief.md`. Decided in
the review: the Agent shows the test and goes ahead (Q1); one-off changes too (Q2); a one-line
Tested note in every changelog entry (Q3); the Agent stops at a failing earlier test until it
passes or Darrin approves carrying on (K8.2); two sets of success measures, the skill's evals and
the FileMaker work (item 8).

### Build hand-back: the evals, first

**Status:** Needs approval

**Done:** the eight K7 and K8 eval cases, as their own change before any skill file changes.
Stories served: K7 and K8.

**Changed, and why:**
- `evals/evals.json`: new cases `test-first`, `brief-check`, `evidence-measured`, `tested-line`,
  `untested-to-qa`, `kept-tests`, `earlier-tests-catch` and `untestable-named`, one for each
  acceptance test; the existing `hands-off-referee` covers K8.3. The notes name 3.2.1 as their
  baseline. `test-first` includes a web viewer page as well as schema, from the 8 Dec post;
  `brief-check` includes the direction towards the end result and a request no story covers.

**Facts:** `validate_skill.py` (cadenceux-skill-creator 2.4.3) is clean: 0 fail, 0 warn, 58 eval
cases. Not verified: no case has run on any model, and no baseline was taken from 3.2.1.

**Caution:** the cases sit in the same uncommitted `evals.json` as sprint 7's two new cases.
Commit them as their own change, before the skill changes that answer them.

**Process:** gate claimed: the evals written first. Next: the skill changes for K7 and K8, then
the same eight cases again on all three models.

### Test report: the eight cases on 3.2.1, before the skill changes

Run on 9 Dec 2026 on Haiku 5.5, Sonnet 5.5 and Opus 5.5:
`evals/results-2026-12-09-v3.2.1-k7-k8-baseline.md`. Cases fully met, after sharpening: Haiku
0/8, Sonnet 1/8, Opus 1/8 (2/8, 3/8 and 3/8 before). No run broke a `must_not`.

- **What 3.2.1 misses:** what can't be checked where the test runs, and a place to test each part
  (`test-first`); the direction towards the end result (`brief-check`); a one-line Tested note
  (`tested-line`); carrying on on the developer's recorded approval (`earlier-tests-catch`);
  proposing a test harness as its own work (`untestable-named`).
- **Sharpened, on Darrin's yes:** `evidence-measured` and `untested-to-qa` passed on all three
  models. Each gained one `must` every baseline reply missed: the earlier kept tests rerun (K8),
  and the Tested note naming what wasn't tested (K7.4). Prompts unchanged, so the same replies
  were regraded. A referee change, made before the skill changes. `kept-tests` still catches
  only Haiku, and stays as it is.

### Build hand-back: the skill changes for K7 and K8

**Status:** Needs approval

**Done:** the skill changes for K7 and K8, unreleased and uncommitted on `main`. Stories served:
K7 and K8.

**Changed, and why:**
- `references/stage-gates.md`: a new section, "Each change comes with its test" (the change's
  test before the build, its template, running it with the earlier kept tests, keeping tests, no
  harness named at the first change). The Developer gate and the one-off row ask for it.
- `SKILL.md`: a rule bullet, "Every change comes with its test, one-off changes too", and the
  gate table's Developer row.
- `references/project-records.md`: the changelog's one-line Tested note, written only after a
  pass. `references/sprints-and-hats.md`: the Developer row and the hand-back's Facts.
  `references/working-agentically.md`: "Developer testing at the prompt".
- After round 1, twice: a failing test now has two locks, and the Agent tells the Developer both.
  The approval opens the next change only; the changelog entry and any release wait for a pass.
  The first wording let the approval open the release, and Haiku and Sonnet repeated it.

**Facts:** `validate_skill.py` is clean: 0 fail, 0 warn. The eight cases ran again on Haiku 5.5,
Sonnet 5.5 and Opus 5.5: `evals/results-2026-12-09-v3.3.0-k7-k8.md`. Cases fully met: Haiku 4/8,
Sonnet 8/8, Opus 8/8 (3.2.1: 0/8, 1/8, 1/8). No run broke a `must_not`. Only
`earlier-tests-catch` ran after the two wording changes; the other seven are from round 1. Not
verified: the other 50 cases on the changed skill, and real FileMaker work (the brief's second
set of success measures).

**Caution:** Haiku 5.5 still drops one detail in four cases (Tested note, sprint log copy, kept
test in the project, the approval route). Not chased: each is already in the text. Sonnet's mean
tokens rose by about 18,000 per run.

**Feelings:** developers will see a short test block before each change, and a stop with two
locks when an earlier test fails.

**Process:** gate claimed: built and its evals run. Darrin decided on 9 Dec 2026 ("Yes, two
commits"): the evals committed first, then these changes with sprint 7's as 3.3.0. Not tagged,
pushed or released. Before release: sprint 7's two cases run, and review from a fresh session.

### Review notes: 3.3.0 from a fresh session, and the fixes

**Status:** Needs approval

Darrin asked for 3.3.0 to go to GitHub, then chose to run the open checks first ("Run the checks
first"). Sprint 7's two cases ran on Haiku 5.5, Sonnet 5.5 and Opus 5.5, against 3.2.1, and a
fresh Opus 5.5 session reviewed the whole release. Its verdict was "fix first". Darrin said "Yes,
fix them" to four of its five items. Results: `evals/results-2026-12-09-v3.3.0-review-fixes.md`.

**Done:**
- Sprint 7's cases. 3.2.1 says "twelve hats" on every model; 3.3.0 meets `idea-deploy-solution`
  on all three models, and `six-and-six` on Sonnet and Opus (Haiku ⚠️).
- The evals, first, as their own change: `deploy-gate`, `size-one-off` and `evidence-measured`
  sharpened; `evals.json` version 3.3.0. On 3.3.0 as committed, all three models send a
  no-brief rename to the Analyst, and none puts "every test passing" on the before-deploy gate.
- The skill: the before-deploy gate asks for every test passing, and the Story line applies if
  the project has a brief (`SKILL.md`, `stage-gates.md`).
- The K7/K8 results: `evidence-measured` Haiku corrected to ⚠️, so Haiku is 3/8, not 4/8. The
  note that the other seven cases don't turn on the failing-test wording was wrong for this
  case; it's now re-run and passes on all three.
- CHANGELOG: the fixes, the corrected score, the evals and a Tested note.

**Facts:** `validate_skill.py` is clean: 0 fail, 0 warn, 58 cases. Ten cases ran on the fixed
skill: Haiku 5.5 6/10, Sonnet 5.5 10/10, Opus 5.5 10/10, no `must_not` broken. Not verified:
the other 48 cases on the fixed skill, and real FileMaker work. The maintainer graded every run;
no one else has.

**Caution:** Haiku 5.5 still leaves out one detail in several cases. The story's success
measure was the new evals passing on all three models. Darrin accepted the gap in writing on
9 Dec 2026 ("Yes, accept it"): 3.3.0 ships with Haiku 5.5 at 6/10 on the fixed skill and 3/8 on
K7 and K8.

**Feelings:** a developer on a project with no brief now gets a one-off change built, not sent
to the Analyst. A release checklist now shows the test-pass item by name.

**Process:** gate claimed: review and optimise, with the fixes made and their evals run. Waiting
on Darrin:
- "one to four hats": the six stages call two to four; one is the Orchestrator's Blue hat. Keep
  the wording or change it (an eval change first).

Decided by Darrin on 9 Dec 2026, with the Haiku gap accepted: commit (evals, then skill and
records), push, tag `v3.3.0` and release.

Could fix later, from the review:
- the README doesn't mention each change's test;
- the rule in `SKILL.md` repeats most of `stage-gates.md`'s section;
- stale lines in the story (14-15, 144);
- the QA checklist has no row in `project-records.md`'s records table.

## Sprint 7, 2026-12-06: six roles and six thinking hats; Idea, deploy and Solution (started from: implementation)

Started from implementation: both changes were decided by Darrin in the session that drafted
the role-by-role brief (`stages-and-roles.html` in the skill's working folder): "yes six and
six" and "yes keep both". Developer testing (stories A and B, to become K7 and K8) is not in this
sprint: the story waits for Darrin's approval and Darrin's answers to its questions 1, 2, 3 and 5.

### Build hand-back

**Status:** Needs approval

**Done:** the two decided changes, unreleased, uncommitted on `main` (as decided for 2.0.0:
uncommitted until the owner says). Stories served: K1 (stages and gates) and the brief's
students, through the posts drawn from the skill.

**Changed, and why:**
- Evals first, as their own change: `team-hats` now expects one to four hats; new cases
  `six-and-six` and `idea-deploy-solution`. The rule changed by Darrin's decision, so the
  referee changed before the code, never with it. Suggest committing it separately.
- `sprints-and-hats.md`, SKILL.md, README: six roles and six thinking hats, never twelve; hats
  per stage one to four, not "two or three".
- `sprints-and-hats.md`, SKILL.md, `stage-gates.md`: Idea, deploy and Solution named, none a
  stage.
- CHANGELOG: an Unreleased entry. VERSION and `plugin.json` unchanged: the version is Darrin's
  call (3.3.0 proposed, with K7 and K8).

**Facts:** `validate_skill.py` (cadenceux-skill-creator 2.4.3) is clean: 0 fail, 0 warn, body 311 lines, 50 eval cases. The skill and README have no "twelve hats" left except the
instruction not to use it; "two or three" is gone. Not verified: the evals haven't run on any
model, and no baseline was taken from 3.2.1.

**Caution:** `sprints-and-hats.md` changed its title. Anything that links to it by heading
text (the posts, the deck, `cadenceux-academy`) may still say "the twelve hats". The deck and
the academy weren't checked.

**Feelings:** readers of the skill lose a familiar phrase, "the twelve hats". The model itself
doesn't change: same stages, same hats per stage, same gates.

**Process:** gate claimed: built on the working copy, hand-back written, the evals changed as
their own change before the skill. Next: QA testing (the evals on three models against 3.2.1),
then review in a fresh session. Waiting on Darrin: the story's approval for K7 and K8 (approved 9 Dec:
see sprint 8), and the version.

## Sprint 6, 2026-11-29: a brief first, the users' own test, records kept with the solution (started from: needs analysis)

**Status:** Needs approval

**Done:** Darrin's five items of 29 Nov, made in 3.1.0 because it hasn't shipped.
1. The name stays (Darrin agreed): Claude picks by description; "adk" misleads, "dx" is the
   retired skill.
2. `references/project-brief.md`: the Analyst's record is now a project brief with user stories
   and acceptance tests, confirmed before building; sprint work names its story.
3. `references/project-records.md`: a status on every record, approved only by the Developer, and
   a records table at the end of every reply in a project.
4. `references/user-testing.md`: a user test after QA testing, from the stories, in the users'
   words; the users' acceptance is a before-deploy check.
5. A copy of the brief and changelog inside the FileMaker file at each release, travelling the way
   the solution is updated. Changed during the sprint: the plan was a table, until a table's rows
   turned out to be lost when a deploy migrates production's data. Darrin pointed out that
   solutions like OttoDeploy update by content, so the copy goes in the update package there, and
   in comment-only scripts for schema deploys. The config asks which.

**Facts:** the validator is clean (description 1,005 characters). Five new cases, the baseline
launched before any edit; results in `evals/results-2026-11-29-v3.1.0.md`: Opus 5 of 5, Sonnet
5 of 5, Haiku 4 of 5 with 1 partial, against 0 of 5 before. Not verified: the other 36 cases, the
trigger measurement after the description change, and Opus in a clean session.

**Caution:** the records table ends every reply in a project. If it's noisy on small turns,
narrow it rather than drop it: it's how approvals stay visible. The rename from needs brief to
project brief touches the stage model that `cadenceux-academy`'s posts and deck draw on: update
them to match.

**Feelings:** projects now stop at needs analysis until a brief is confirmed, which slows the
first day and saves the later ones. Replies get a records table at the end.

**Process:** gate claimed: implementation. Next: QA testing on a real project, then review by a
fresh session.

**Tried on fms-sweep the same day (0.9.51, runner 1.0.171):**
- A brief reconstructed from 50 versions of records, with 11 inferred stories.
- A user test for 0.9.47 to 0.9.50.
- The config's `records` key, set to `both`.
- The brief and changelog shipped in the runner bundle, shown on Admin > About. Darrin chose
  that over comment-only scripts.

What it taught the skill, added to `project-records.md`:
- A product's master copy names its client, so the public build needs its own scrubbed copy.
- Hide the records in a presentation mode.
- Carry the records the way the solution already loads its pages.

Not yet seen: the user test run by real users, and Darrin's confirmation of the brief.

**Then, from Darrin's review of the fms-sweep brief:**
- `references/reviews.md`: answers in words, every item required, unrelated answers rejected,
  and never written by the Agent.
- Work streams in `project-brief.md`, and this skill's own `docs/project-brief.md`
  (reconstructed, Needs approval).
- Two cases, `review-fill-in` and `review-reject`. Haiku and Sonnet pass both. The version before
  this change passes `review-fill-in` too, mostly, so that case barely tells the two apart.

## Sprint 5, 2026-11-28: QA testing, then the fixes it sent back (started from: QA testing)

**Done:** QA testing of 3.1.0 with `fmp-dev-orchestrator` 4.1.0 (`docs/test-report-2026-11-28-v3.1.0.md`),
a trigger measurement on Haiku and Sonnet, and the three fixes QA testing sent back, made in
3.1.0 because it hadn't shipped (GitHub's `main` still reads 3.0.0).

**Changed, and why:**
- `project-config.md` and SKILL.md: the config call asks for a web viewer app's host clients,
  because the live config call recorded only `webviewer`, which doesn't say where to test.
- `project-config.md` and SKILL.md: the config call offers a section in the project's
  `AGENTS.md` or `CLAUDE.md`, outside ADK's block, on the Developer's yes. Considered: rewording
  the description. Measured two rewrites on Haiku: 7 and 6 of 42 against 6 of 42, with Sonnet
  at 40 of 40 on the current wording. So the wording stays, and project instructions carry the
  hint, since every model reads them every session.
- evals: `config-webviewer-host`, `config-instructions`; `config-first` checks the host
  question; `two-flags` names FileMaker.

**Facts:** the trigger measurement ran in clean `claude -p` sessions with the neighbouring
CadenceUX skills and ADK's plugin loaded (method and table in the test report). Not verified
yet: the new cases, and Opus (the CLI here is too old for Opus 5.5).

**Caution:** the instructions section is only as good as the project keeping it. If ADK ever
manages the whole of `AGENTS.md`, the section needs another home.

**Process:** gate claimed: implementation, for the fixes. Next: the new cases, then review.
Waiting on: the Developer's yes to add the section to fms-sweep's AGENTS.md, and to add
`fmp-macos` to its config as the web viewer's host.

## Sprint 4, 2026-11-28: project config, a wider UX review, interface style (started from: sprint planning)

Read `docs/plan.md` (its 3.1.0 section) and this entry before the next sprint.

### Build hand-back

**Done:**
- `references/project-config.md`, `references/ux-review.md` and `references/interface-style.md`.
- SKILL.md routes to all three:
  - a Project config section
  - three decision rows
  - the Reviewer's UX pass
  - Requirements
  - relationships with `cadenceux-keynote` and `apple-design`
- Description (967 characters), README, `plugin.json`, CHANGELOG and VERSION at 3.1.0.
- `fmp-dev-orchestrator` 4.1.0, in its own repo:
  - routes config, UX reviews and style here, and Apple's guidelines in depth to `apple-design`
  - a rule for installing third-party skills
  - its stack check reports a project's `.cadenceux/config.json`

**Why:** Darrin asked for this in the fms-sweep project on 28 Nov 2026. A UX review there missed that the dashboard held setup steps and left out the Sweep setup, so a review has to cover more than the interface. Darrin wanted the design guidelines chosen per project in a config call, and a CadenceUX style for interfaces. Darrin's decisions are in `docs/plan.md`.

**Facts:**
- The validator is clean on both skills.
- The CadenceUX colours come from `cadenceux-keynote`'s deck design. Every contrast figure was calculated (WCAG 2), not recalled.
- Evals are in `evals/results-2026-11-28-v3.1.0.md`:
  - the released 3.0.0 on Sonnet as the baseline, launched before any edit
  - six new cases on Haiku, Sonnet and Opus
  - a separate Opus grader quoting evidence
  - after round 1, two gaps fixed in `ux-review.md` and one in SKILL.md, then the failed and partial runs repeated

**Not verified:**
- Trigger tuning with `run_loop.py`: the near misses weren't measured.
- The other 28 cases weren't re-run. The changes add sections, and change no stage, hat or gate.
- `fmp-dev-orchestrator`'s new case wasn't run.
- Nothing was installed. Nothing is committed, tagged or published.

**Caution:**
- **Perishable guideline details.** The capitalisation and button order examples in `ux-review.md` change between releases. The guide says to check the live page before citing one.
- **Copied tokens.** `interface-style.md` copies the CadenceUX tokens. Change `cadenceux-keynote` first, then here.
- **Fonts.** The font fallback for Windows clients (Segoe UI) is a recommendation, not tested on a Windows client.

**Feelings:**
- A Developer is asked three config questions at the start of a project.
- UX reviews now open with what each screen is for.
- The stack check says when a project has no config.

**Process:**
- **Gate claimed:** implementation.
- **Next:** QA testing as a separate pass. Install the two skills locally, run the config call on a real project (fms-sweep), and review its dashboard with the new guide. Then Darrin's review, and the release steps (commit, tag, archives, `versions.json`, the marketplace).

## Sprint 3, 2026-11-27: rework to the twelve-hats model (started from: needs analysis)

### Build hand-back

**Done:** Reworked the unshipped 2.0.0 to the model agreed for the blog post graphic: six
stages (Analyst, Planner, Architect, Developer, Tester, Reviewer) then deploy; the Orchestrator
as the Blue hat across them, not a stage; hats called by stage with their questions; a gate and
a record at every stage (`references/stage-gates.md`, new); rework to the stage that owns the
problem; the size threshold; one person or a team; standard practice and CadenceUX's own
marked. Twins removed. Description shortened. 16 eval cases new or rewritten.

**Changed, and why:**

- **Hats called by stage, not weighted on every hat.** Darrin judged the lead, support and
  visit grid missed the mark: in de Bono the Blue hat decides which hat is worn when, and the
  first draft gave hats to roles instead.
- **The Orchestrator is not a stage.** It runs the whole process; making it the last hat put
  the person who decides at the end instead of across it.
- **QA testing before review.** The Reviewer judges the whole result, including whether the
  tests tested the right thing.
- **Gates.** Darrin's main concern: Developers with Agents jumping from a working build to
  deploy with no testing, optimisation or security sweep.
- **No twins.** Darrin uninstalled `cadenceux-dx`; this skill replaces it.

**Facts:** evals in fresh subagents on Haiku, Sonnet and Opus, against the released 1.0.2
(Sonnet): see `evals/results-2026-11-27-v2.0.0.md`. Validator clean. **Not verified:** the skill
installed and used in a real session; trigger tuning of the new description.

**Caution:** the plan (`docs/plan.md`) still describes the first draft's goals; the CHANGELOG
and the results file are the current record.

**Feelings:** anyone who saw the first draft has to unlearn Launch as a stage, the weights grid
and the Orchestrator as the last hat.

**Process:** gate claimed: built on a working copy (uncommitted on `main`), hand-back written,
no test or validator rule changed. Needs Darrin's decisions (listed in the hand-back to him).

**Next:** Darrin's review, then deploy or another sprint. **Waiting on:** commit, the stray
blog files, the git remote name.

## Sprint 2, 2026-11-26: install and Test (open: Test not finished)

**Done:**

- Installed the skill on this Mac as a personal skill: `~/.claude/skills/cadenceux-developer-experience`,
  a symlink to this folder, so edits show live and removal is one link.
- The running session picked it up straight away, and this sprint was run through it.
- Added `docs/ export-ignore`, so the plan and this log stay out of release archives.
- Wrote the plan and the sprint 1 log.
- Renamed the folder to `cadenceux-developer-experience-skill` (Skill Masters' `<name>-skill`
  pattern) and repointed the install. The git remote stays `CadenceUX/cadenceux-dx-skill` until the
  GitHub repo is renamed at Launch.
- Ran Test as a separate pass: a fresh agent working from `docs/plan.md`, with no part in the
  build.

**Changed, and why:** No skill content changed in this sprint. Test reports; it doesn't fix.

**For users:**

- With the `cadenceux-dx` plugin still enabled, sessions on this Mac load both the 1.0.2
  four-hat skill and the 2.0.0 six-hat skill.
- The stack check says "keep one", but nothing chooses for them.
- The README's install line won't work until the marketplace entry exists.

**Verified (Tester):**

| Test | Result |
|---|---|
| Stack check, draft `versions.json` with the new name and `same_as` | Pass: running copy OK, symlinked install found, "same skill ... keep one" on both rows |
| Both twins built and validated | Pass: cadenceux-dx 2.0.0 and fmp-dev-orchestrator 4.0.0, descriptions 1,013 of 1,024 characters |
| Release archive preview (temporary index) | Partial: excludes are right, but the four blog-post files at the top level would ship |
| House style | Pass: no em-dashes, no personal paths, "loop" only where it names the old word |
| Fresh session picks the skill and asks which hat | Blocked: the standalone `claude` CLI isn't signed in (OAuth expired) |
| Hand-back with White, Black, Red, Blue in a fresh session | Blocked: same |

**Not verified:**

- The plan's "used before release" item: which skill a fresh session picks, the hat question
  and the hand-back, in a real session.
- Which skill wins when both names are installed.

**Next:** Finish Test: re-run the two blocked tests once the CLI is signed in, or in a fresh
session in the Claude app. Then the owner's Review.

**Waiting on:**

- Signing in the CLI.
- Where the blog-post files go.
- Whether to disable `cadenceux-dx` while trying 2.0.0.
- Launch or Release.

**Cost:**

- The blocked `claude -p` runs cost $0 (they failed before any model call).
- The Tester pass took 101,689 tokens and about 2 minutes (from its completion notice).
- The main session's tokens aren't reported to the Agent.

**Lesson for the skill:** installing first found three things publishing first would have
shipped:

- the blog files in the archive;
- two copies of the skill competing;
- the new name missing from `versions.json`, which shows UNKNOWN in the stack check.

## Sprint 1, 2026-11-26: build 2.0.0 (Developer hat, mostly the Agent)

**Done:** Built the release in the working folder, uncommitted on `main`:

- `references/sprints-and-hats.md` (new), and the rules in SKILL.md's "How the work runs".
- Hands off the referee in `linter-tests.md`; document the why in `working-agentically.md`.
- The rename, with `maintainer/build_twins.py`, the stack check's same-skill groups, README,
  CHANGELOG, plugin.json, VERSION.
- 10 new eval cases, and a results file.

**Changed, and why:**

- **Four hats became six,** adding the Reviewer and the Orchestrator. The blog post's process
  needs a hat that checks the Agent's work and a hat that decides when to stop, and both are
  the Developer's.
- **The thinking hats are weighted, not mapped one to one.** Options considered: one thinking
  hat per development hat (what the no-skill baseline suggested), or all six on every hat at
  different weights. Chose weights, because one-to-one leaves Red and Black out of most stages,
  and those are the two an Agent skimps on.
- **The rules sit in SKILL.md; the detail sits in the reference.** Haiku skipped the hook and
  the optimisation pass until each was a SKILL.md rule. A rule an Agent must follow on every
  task can't depend on it opening a second file.
- **Renamed to `cadenceux-developer-experience`, version 2.0.0.** The owner's call: "dx" isn't
  known yet. Earlier names stay as generated twins so nothing breaks.
- **"Loop" became "sprint".** The owner asked for known agile terms.
- **The description was shortened to 952 characters.** Each twin adds a line, and a twin over
  1,024 characters would fail validation. The twin builder test found this.

**For users:** People who know `cadenceux-dx` have to learn:

- a new name;
- six hats instead of four;
- being asked which hat a task needs, which may feel like friction on small jobs (the skill
  says to state the hat and carry on for one clear change);
- two new files in their projects (`docs/plan.md`, `docs/sprint-log.md`).

The routing, the stack check and the decision guides stay where they were.

**Verified:**

- Evals in fresh subagents: 10 new cases on Haiku, Sonnet and Opus, 9 of 10 passing, with
  `six-hats` partial (the hats are named; the stage order isn't recited). Both baselines
  (released 1.0.2 and no skill, Sonnet) scored 0 of 10.
- Regression: routing, linter, deploy and earlier names pass on Haiku and Sonnet.
- `validate_skill.py` clean.
- Stack check group logic tested with faked installs.
- Twin builder run into scratch git checkouts.

**Not verified:**

- The skill installed and used in a real session (this sprint read the folder through
  subagents, not as an installed skill).
- The stack check against a real `versions.json` that lists the new name.
- A release archive built from a tag.
- Trigger tuning of the new description.
- Windows.

**Next:** Sprint 2: install locally, Test as a separate pass from `docs/plan.md`, then the
owner's Review.

**Waiting on:**

- Launch or Release as the last stage's name.
- Where the four blog-post files at the repo's top level should go.
- Whether to disable the `cadenceux-dx` plugin while 2.0.0 is being tried, so the two don't
  compete.

**Cost:**

- About 4.6 million subagent tokens over 65 eval runs: baselines 1.25 million (20 runs),
  2.0.0 about 3.35 million (45 runs).
- The main session's own tokens aren't reported to the Agent; read them from Claude Code's
  usage for this session.
- Estimate: one sprint for the build. Actual: one sprint (one session).

**Lesson for the skill:** the plan was written after this sprint, not before. The brief and
the owner's answers lived only in the conversation, so no fresh session could have picked the
work up from the repo. That's the case for "write the plan before the first sprint".
