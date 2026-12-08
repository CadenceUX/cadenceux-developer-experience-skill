# Project brief: cadenceux-developer-experience

**Status:** Needs approval (reconstructed 2026-11-29 by the Agent; not yet reviewed by Darrin)

One of three work streams running together on 29 Nov 2026: **this skill**, fms-sweep (the
product, built with it) and the use of fms-sweep on real servers. This brief is the skill's. It's
public with the skill's repo, so it names no customer.

Reconstructed from `docs/plan.md` (2.0.0), `CHANGELOG.md` (to 3.1.0), `docs/sprint-log.md` and
Darrin's requests in the fms-sweep sessions of 28 and 29 Nov 2026. Each story says where it came
from.

## Why

An Agent can build FileMaker work faster than a developer can check it. Without a process, it
jumps from a working build to production, makes things up as it goes, and leaves no record of
why. FileMaker developers need the judgement around the code, and they need the habits that keep
an Agent honest: stages, gates, briefs, tests, reviews and records.

## Background

Started as `cadenceux-dx`, and became this skill in 2.0.0 from the CadenceUX post "Six Thinking
Hats, One Developer". It's the source of truth for the stages, hats and gates the Train Your
FileMaker AI Agent class teaches. In 3.0.0 skill selection moved to `fmp-dev-orchestrator`. 3.1.0
added project config, UX reviews and interface style, then, on 29 Nov, the project brief, user
tests, project records and reviews, all tried first on fms-sweep.

## Who it's for

- **FileMaker developers working with an Agent,** with or without Claris's ADK.
- **The Agent,** which needs rules it follows on every task, not an essay.
- **Students of the Train Your FileMaker AI Agent class,** through the posts and the deck drawn
  from it.
- **Developer Next,** maintaining the skill without having been in the room.

## The goal

A FileMaker developer working with an Agent ships work that was asked for, tested by the Agent as
it builds and by people before deploy, and recorded well enough that the next developer knows why.
*Reworded 9 Dec 2026, with K7 and K8.*

## User stories

### K1: Work in stages, with gates
As a **FileMaker developer**, I want **the Agent to say which stage the work is at, and never pass
its own gate**, so that **nothing reaches production untested or unreviewed**.
*From 2.0.0's goals 1 and 2.*
**Acceptance tests:** the stage-gate evals pass on Haiku, Sonnet and Opus.

### K2: A brief before building
As a **developer starting a project**, I want **a brief of user stories confirmed before any
building**, so that **the work is judged against what was asked for**.
*From Darrin, 29 Nov 2026.*
**Acceptance tests:** `brief-first` and `story-trace` pass.

### K3: Users test it too
As a **developer about to deploy**, I want **a user test the users answer in their own words**,
so that **I know it works for them, not only for my tests**.
*From Darrin, 29 Nov 2026.*
**Acceptance tests:** `uat` passes.

### K4: Reviews are evidence
As a **developer**, I want **every review answered item by item in words, checked by the Agent and
never written by it**, so that **a review proves someone looked**.
*From Darrin, 29 Nov 2026.*
**Acceptance tests:** `review-fill-in` and `review-reject` pass.

### K5: Records I can approve, kept with the solution
As a **developer**, I want **every record's status shown at the end of each reply, and the brief
and changelog inside the FileMaker file**, so that **I see what waits on me, and Developer Next
can learn why**.
*From Darrin, 29 Nov 2026.*
**Acceptance tests:** `records-table` and `records-in-file` pass.

### K6: Decisions around the code
As a **developer**, I want **guidance on native or web viewer, data access, older FileMaker,
system reviews, linter tests, security, project config, UX reviews and style**, so that **the
Agent's choices are ones I'd defend**.
*From 1.x to 3.1.0.*
**Acceptance tests:** the decision evals pass.

### K7: Each change comes with its test
As a **Developer directing an Agent**, I want **every change the Agent makes to come with its own
test, written from my request before it builds, checked against the brief, and run before it
reports**, so that **I get the developer testing I'd have done if I'd written the code, and my QA
testing covers only what a person has to see**.
*From Darrin, 6 Dec 2026; approved 9 Dec 2026. Full story: `docs/stories/2026-12-06-each-change-tested.md`.*
**Acceptance tests:** `test-first`, `brief-check`, `evidence-measured`, `tested-line` and
`untested-to-qa` pass.

### K8: The tests are kept
As a **Developer**, I want **each change's test kept in the project and run again with every later
change, and the Agent to stop at a failing test until it passes or I approve carrying on**, so
that **a change that breaks an earlier one is caught the same day, at the build, not weeks later
in QA testing**.
*From Darrin, 6 Dec 2026; approved 9 Dec 2026. Full story: `docs/stories/2026-12-06-each-change-tested.md`.*
**Acceptance tests:** `kept-tests`, `earlier-tests-catch`, `hands-off-referee` and
`untestable-named` pass.

## Out of scope

- Which skill or tool owns a task, and whether the stack is current: `fmp-dev-orchestrator`.
- FileMaker syntax, plug-ins and conventions: their own skills.
- Enforcement. A hook does that better: `cadenceux-plugin-creator`.

## Constraints

- Anthropic's skill rules: a description of 1,024 characters or fewer, and a body under 500
  lines.
- Australian English, plain agile terms, no em dashes in anything user-facing.
- No customer data, and no guideline text copied from Apple, Google or Microsoft.
- Evals on Haiku, Sonnet and Opus against a baseline, before each release.

## How success is measured

**Not confirmed.** These are suggestions:
- The evals pass on all three models.
- Projects using the skill have a confirmed brief, and a user test before deploy.
- Developers reviewing the skill's records can say why each rule exists.

## Who approves

Darrin Southern (CadenceUX).

## Changes

- 2026-11-29: reconstructed by the Agent. Waiting for Darrin's review, every item answered.
- 2026-12-09: K7 and K8 added and the goal reworded, from the story approved by Darrin on 9 Dec
  2026 (`docs/reviews/2026-12-09-each-change-tested.md` and `…-round-2.md`). The rest of the brief
  is still waiting for his review.
