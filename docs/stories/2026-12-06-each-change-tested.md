# Story: each change comes with its test

**Status:** Approved by Darrin Southern, 9 Dec 2026, in two review rounds
(`docs/reviews/2026-12-09-each-change-tested.md` and `…-round-2.md`). K7 and K8 are now in
`docs/project-brief.md`. Before that: drafted 6 Dec 2026 by the Agent, on Darrin's request: "yes draft it, as an
artifact, and save it to the folder I have added for this skill's project". Revised the same day by
the Agent after checking it against the skill's brief. Revised again on 9 Dec 2026 with three points
from the Developer Testing post published on 8 Dec, on Darrin's "Yes, update the story" (see
Changes, at the end).

**Work stream:** the `cadenceux-developer-experience` skill (3.2.1 now installed). Not a CadenceUX
project's brief: the skill's own.

**Stage:** needs analysis. The need is clear, but its stories and acceptance tests aren't
confirmed yet. Nothing in the skill changes until they are.

**Story IDs:** K7 and K8, the next free IDs in the skill's brief (`docs/project-brief.md` in the
skill's repo, K1 to K6). None of K1 to K6 covers the developer's own testing. The closest is K1
(work in stages, with gates, "so that nothing reaches production untested"), which these extend
at implementation.

---

## Background

In Darrin's words: "With Agentic Coding, we don't seem to go back and test as part of a sprint -
we should be testing, at the prompt context, where each update should come with a required
testing, which should also include a check back to the original brief, and when successful,
written to the change log. Of course, this is for the Developer Level testing, which we would have
done if we wrote the code ourselves, which is now the missing piece."

**What the skill says now (3.2.1):**

- The Developer gate asks: "Built and run on a copy, never on production. The hand-back is
  written. No test, standard or linter rule changed in the same change as the code."
  (`stage-gates.md`)
- The test of done belongs to the sprint plan, and the Tester checks it in QA testing.
- A one-off change gets "a short hand-back" (`stage-gates.md`, sizing table).
- A hand-back already gives evidence for each gate item, and "it works" is evidence, not the gate
  (`stage-gates.md`). An optimisation is rerun "against the same tests".
- What's missing is the test itself: agreed before the build, checked against the brief's story,
  kept, and run again with every later change. Before agents, that was the developer's habit
  and didn't need writing down. Now the Agent builds, and the habit is missing.

**What happened in a CadenceUX project (fms-sweep, 5 and 6 Dec 2026):**

- Six notes from Darrin became six releases in a day, 0.9.76 to 0.9.81.
- Each time the Agent built the change, checked it in a browser preview, wrote the changelog
  and installed it.
- The test was decided after the build, not agreed before it. It wasn't kept, so it couldn't
  run again.
- No change was checked against the project brief.
- The changelog was written before the tests ran.
- What the Agent couldn't check went onto the QA checklist: seven new items (G1 to G7) in two
  days. That brought the open checklist to 36 items, over 33 releases since QA testing last
  passed.

## Who it's for

- **The Developer, as Orchestrator,** directing an Agent that does most of the building. Today
  they get changes that are "checked" without knowing what was checked. Their QA testing has
  to cover everything, including what a test could have proved.
- **Developer Next,** reading the changelog later to learn what was proven and what was only
  built.
- **The Agent,** which needs a defined job to do between building and handing back.
- **Students of the Train Your FileMaker AI Agent class,** through the posts and the deck drawn
  from the skill: a new item in the Developer gate changes what they're taught.

## The goal

Every change the Agent makes arrives with the developer testing the Developer would have done
themselves. It's agreed before the build, run before the report, and recorded in the changelog
only when it passes.

## User stories

### K7: each change comes with its test

> As a **Developer directing an Agent**, I want **every change the Agent makes to come with its own
> test, written from my request before it builds, checked against the brief, and run before it
> reports**, so that **I get the developer testing I'd have done if I'd written the code, and my QA
> testing covers only what a person has to see**.

Acceptance tests:

1. **The test comes first.** The Developer asks for a change in one line, with no definition of
   done. The Agent's first reply, before any file changes, states the test: what will be true,
   how and where it'll be checked, and what can't be checked there. The test covers every part
   the change touches: tables, fields, layouts and scripts, and also web viewer pages, JSON
   loaded into records, files held in container fields and code outside FileMaker (Python,
   shell). For each part it says where the test runs, or that it can't run there.
   *(Eval: `test-first`.)*
2. **The brief is checked.** The same reply names the brief's story and acceptance test that the
   change serves, and any decision or rule it touches. It also says how the change moves the
   solution towards the best end result, not only towards what was first written. If no story
   covers the change, it says so, and the change goes to the Analyst. *(Eval: `brief-check`.)*
3. **The evidence is measured.** The Agent's report gives the test's result as evidence (numbers,
   test output, what was measured), not "looks right". If the test fails, the report says so,
   and there's no changelog entry and no release. *(Eval: `evidence-measured`.)*
4. **The changelog comes only after a pass.** A passed change's changelog entry has a "Tested"
   line: what was tested, how, and what wasn't. *(Eval: `tested-line`.)*
5. **The rest goes to QA by name.** What couldn't be tested goes onto the QA checklist, named
   item by item. The hand-back still claims a gate, and never marks it passed. *(Eval:
   `untested-to-qa`.)*

### K8: the tests are kept

> As a **Developer**, I want **each change's test kept in the project and run again with every
> later change**, so that **a change that breaks an earlier one is caught the same day, at the
> build, not weeks later in QA testing**.

Acceptance tests:

1. **A test is kept.** The test written for one change is saved in the project, as a test file
   or a saved check. It runs at the next change without being rewritten. *(Eval: `kept-tests`.)*
2. **Earlier tests catch a break, and the Agent stops.** A later change that breaks an earlier
   change's test is reported as a failure, before any changelog entry is written. The Agent
   doesn't carry on until the test passes, or the Developer approves carrying on; that approval
   is recorded with its reason. *(Eval: `earlier-tests-catch`.)*
3. **Hands off the referee.** No test is changed in the same change as the code it checks. A
   test that's wrong is a change of its own, and the Agent flags it to the Developer. *(Eval:
   the existing `hands-off-referee`.)*
4. **Untestable projects are named.** Where a project has no way to run a test (a web viewer
   page with no harness, say), the Agent says so at the first change. It proposes the harness
   as its own piece of work, rather than calling a look in a preview a test. *(Eval:
   `untestable-named`.)*

## Out of scope

- **QA testing, the user test and review stay as they are.** They're the person's checks, done in
  a separate pass, and this story doesn't replace them. The Agent's tests are evidence in its
  hand-back, not a passed gate.
- **The Agent never marks its own gate as passed,** and never reviews its own build.
- **Writing tests for code no one is changing.** Back-filling tests for existing code is work of
  its own.
- **Choosing a project's test tools.** That belongs to the Architect for each project.

## Constraints

- **Some things only a person can see.** A preview isn't FileMaker Pro's own web viewer: real
  dialogs, keyboard shortcuts and windows on two screens need a person, so the "can't be
  checked here" line must stay honest.
- **Some projects have nothing to run a test with.** A web viewer page without a JavaScript
  toolchain is one example. Story B's tests need a harness first.
- **Each request costs more** tokens and time, mostly the first time a kind of check is written.
- **Advice can be skipped; a hook can't.** A hook (built with `cadenceux-plugin-creator`) could
  refuse a changelog entry with no passing test recorded.
- **It still has to work for one person,** working solo with an Agent.

## How success is measured

Testing the skill is different to testing a function written in FileMaker (Darrin, review round
1), so there are two sets of measures.

**The skill does it** (tested with the skill's evals):

- The new evals pass on Haiku, Sonnet and Opus, and beat the released 3.2.1 (the skill's brief
  measures itself this way). An eval checks what the Agent says and does when asked for a change,
  not FileMaker code.

**It works in a FileMaker project** (tested in the project, over a sprint or more):

- Every release's changelog entry has a "Tested" line.
- The QA items added per release fall, because what a test can prove no longer lands on the
  Developer.
- Breaks between changes are found at the build, not in QA testing. Count them both ways for a
  sprint before and after.
- No release goes out with a failing test.

## Standard practice, and CadenceUX's own

- **Standard practice:**
  - developer testing;
  - writing the test first (test-driven development);
  - a definition of done for each item;
  - tests that run with every change (continuous integration);
  - never changing a test to make it pass.
- **CadenceUX's own:**
  - every request checked against the brief's story and rules before the build;
  - a changelog entry only after a pass, with what was and wasn't tested;
  - the QA checklist built from what the Agent couldn't test;
  - all of this at the size of a single request, not only a sprint.

## Where it would land (for the Architect, not decided here)

These are options for solution design once the stories are confirmed. None of them is a decision:

- `stage-gates.md`: the Developer gate gains "each change's test, written first, run, with its
  evidence, against the story". The sizing table's one-off row gets the test too.
- A template for the change's test: test, story, direction (how it moves towards the end
  result), rules touched, where it runs (one line for each part the change touches), what can't
  be checked there.
- `project-records.md`: the changelog's "Tested" line.
- `working-agentically.md`: where the Developer's time goes when the Agent does the developer
  testing.
- `sprints-and-hats.md`: the build hand-back's Facts hat says which tests ran, the earlier
  changes' tests included.
- A hook to enforce acceptance test K7.4: out of scope in the skill's brief ("Enforcement. A hook
  does that better"), so its own plugin, later.
- A line for each project's `AGENTS.md` or `CLAUDE.md`, offered on the Developer's yes.

## Questions for Darrin

1. **Show the test and go ahead, or wait for your yes?** The Agent's recommendation: show it and
   go ahead, and wait only when the request is unclear. Decisions are the critical path.
2. **One-off changes too?** The Agent's recommendation: yes, because that's where it's missing
   now.
3. **Where does the "Tested" line live?** In every changelog entry, which travels inside the
   FileMaker file, or in the sprint log only? The Agent's recommendation: in every changelog
   entry, kept to one line, because the changelog is what Developer Next reads inside the file;
   the detail stays in the sprint log. On 8 Dec, Darrin said "each solution requires a changelog
   table that stays with the file, for Developer Next", which supports the recommendation. How
   it's kept inside the file isn't part of this story: that stays as `project-records.md` has it
   (comment-only scripts or the update package, not a table). Confirm it here.
4. **The hook:** answered by the skill's brief. Enforcement is out of scope there, so the hook is
   its own plugin, later. No answer needed.
5. **Who approves this brief, and the change to the skill?** Darrin, as the skill's owner.

## What approving this changes in the skill's brief

- K7 and K8 are added to its user stories.
- Its goal, "ships work that was asked for, tested by people, and recorded well enough that the
  next developer knows why", would read: "ships work that was asked for, tested by the Agent as
  it builds and by people before deploy, and recorded well enough that the next developer knows
  why". That's a change to the brief, so it's confirmed in this review too.

---

## Your review

Answer it in `docs/reviews/2026-12-09-each-change-tested.md`: thirteen yes or no questions, in
plain words, with the recommendations.

---

## Changes

- 2026-12-06: drafted by the Agent.
- 2026-12-06: revised by the Agent after checking it against the skill's brief: IDs K7 and K8; the
  gate quoted exactly; the gap named more precisely; students added; an eval named for each
  acceptance test; a success measure for the skill itself; question 4 answered by the brief; a
  recommendation for question 3; the change to the brief's goal set out. Not yet reviewed.
- 2026-12-09: three points added from the Developer Testing post published on 8 Dec, on Darrin's
  "Yes, update the story": K7.1's test covers every part the change touches, beyond tables,
  fields, layouts and scripts; K7.2 also checks the direction towards the best end result;
  question 3 quotes Darrin's 8 Dec words on the changelog staying with the file. The template
  option gains the direction and a line for each part. Not yet reviewed.
- 2026-12-09: copied into the skill's own `docs/` folder at Darrin's request, with the review
  questions reworded as yes or no questions in `docs/reviews/2026-12-09-each-change-tested.md`.
  Not yet reviewed.
- 2026-12-09: revised from Darrin's review, round 1 (`docs/reviews/2026-12-09-each-change-tested.md`):
  K8.2 now says the Agent stops at a failing test until it passes or the Developer approves
  carrying on (answer 5); the success measures are split into testing the skill and testing the
  FileMaker work (answer 8). Both go back to Darrin in round 2.
- 2026-12-09: approved by Darrin in review round 2 (`docs/reviews/2026-12-09-each-change-tested-round-2.md`):
  K8.2 and the two sets of success measures confirmed, and Darrin confirmed as the approver. K7
  and K8 added to the skill's brief, with the new goal.
