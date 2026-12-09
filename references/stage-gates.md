# Stage gates

What each stage asks, what must be true before the work moves on, and the record it leaves.
The gates are there because an Agent makes it easy to jump from a working build straight to
deploy, with no QA testing, no optimisation and no security sweep. No stage is skipped because
the Agent is confident.

## Contents
- How a gate works
- How much of this a job needs
- The gates
- Each change comes with its test
- Before deploy
- Where the records go
- What's standard practice and what's CadenceUX's own

## How a gate works

1. The stage does its work, asking its questions with the hats the Orchestrator called
   (`sprints-and-hats.md`).
2. Its hand-back says which gate items are met, with the evidence for each, and which aren't.
3. The Orchestrator (the Developer) confirms the gate and moves the work on, or sends it back.

**The Agent never marks its own gate as passed.** It claims the gate in its hand-back; the
Orchestrator confirms it. An Agent's "it works" is evidence for the gate, not the gate. When
an item can't be met (no second client to test on, no time for the sweep), say so plainly and
let the Orchestrator decide; never tick it.

## How much of this a job needs

Size the work before starting, and say which size it is:

| Size | What it is | What it gets |
|---|---|---|
| **One-off change** | One change with a known outcome, done in one go: rename a button, add a field to a layout, fix one script step | Name the stage and its gate inline, in a line ("Implementation: one button label. Gate: done on the copy, nothing else on the layout moved; hand-back below"). A short hand-back, with the change's test and its result. No sprint plan, brief or sprint log of its own; name the user story it serves, if the project has a brief |
| **Multi-step work** | Several changes towards one goal, over more than one session or hand-back: a feature, an integration | A user story in the project brief (added, and confirmed, if none covers it), a sprint plan and a sprint log, a user test for the stories it touches, and each stage's gate in its hand-back |
| **A project** | A new system, a rebuild, or anything with a client brief and several sprints | The full cycle: every stage, every gate, every record below |

Whatever the size, nothing reaches production without the before-deploy checks. For a
one-off change they can be one line each.

When unsure between two sizes, take the larger and say so: the Developer can wave it down in a
word, but a skipped plan can't be added back after the build.

## The gates

| Stage | Ask | Confirm before moving on | Record |
|---|---|---|---|
| **Analyst** (needs analysis) | Who uses this, and what are they doing today? What problem are we solving, and how will we know it's solved? What's out of scope? In later sprints: does the need still hold? | The project brief is written: background, who it's for, the goal, user stories with acceptance tests, out of scope, constraints, how success is measured, who approves. The client has confirmed it. No design or build before then. | **Project brief** (`project-brief.md`) |
| **Planner** (sprint planning) | What is this sprint's one goal? Which work is in, and what's left out? What could stop it, and who has to say yes? How many sprints to done, from what we know now? | One sprint goal. Each piece of work names the user story it serves (work with no story goes back to the Analyst) and has a test of done, from the story's acceptance tests. Risks and decisions listed. The estimate is in sprints, against last sprint's actuals. | **Sprint plan:** goal, work in and out, risks, estimate |
| **Architect** (solution design) | What are the options, and what does each cost? Native, web viewer or both? Where does the logic live? What will people have to unlearn? Which privileges and data does it touch? | The choice is recorded, with the options and the reason. The impact on users is stated. Security and privileges are part of the design. | **Design decision record:** options, choice, why, what users lose |
| **Developer** (implementation) | What could break? Is everything still where people expect it? Did the build change a test, a standard or a linter rule? (It mustn't.) | Built and run on a copy, never on production. Each change's test was stated before the build and ran, with its evidence, and the earlier changes' kept tests ran too (below). What couldn't be tested is on the QA checklist by name. The hand-back is written. No test, standard or linter rule changed in the same change as the code. | **Build hand-back:** in the sprint log, with what changed and why, and the tests that ran |
| **Tester** (QA testing) | Does it work for the people using it, on each client? Does it beat what they expected? What happens at the edges, with real-looking data? | Every test of done has passed on each client. Failures have gone back for rework. Testing was a separate pass from the build. The user test is written, from the stories, for the users to run. | **Test report:** cases, clients, data, results. **User test** (`user-testing.md`) |
| **Reviewer** (review and optimise) | What was actually verified, and how? Did the tests test the right thing? Is there a simpler or faster way, in the code, the UI or the UX? Is anything exposed that shouldn't be: privileges, data, ports? Does it meet the need, or beat the brief? | No open issues, or each one sent back. Optimisation done, or deferred with a reason (an optimisation is its own change, rerun against the same tests). A code-level security check done. | **Review notes:** findings, optimisations, security, verdict |

A failed QA test goes straight back to the stage that owns it (usually implementation), and
the fix is tested again on every client before review. Review doesn't start with a test
failing.

## Each change comes with its test

The developer testing a developer did by habit when writing the code by hand. With an Agent
building, nobody does it unless the Agent does, so it comes with every change, one-off changes
included. It doesn't replace QA testing or review: the Agent's tests are evidence in its
hand-back, never a passed gate.

**Before building.** In the first reply, before any file changes, show the change's test, then
go ahead. Wait for the Developer's yes only when the request is unclear.

```markdown
**The change's test**
- **Test:** what will be true when it's done, as checks with expected results.
- **Story:** if the project has a brief, the story and acceptance test it serves. No story in
  the brief covers it: say so, and it goes to the Analyst instead of being built. No brief: say
  so, and name what the change is for.
- **Direction:** how it moves towards the story's "so that", not only what was asked.
- **Rules touched:** decisions, standards or linter rules it touches.
- **Where it runs:** one line for each part the change touches: tables and fields, scripts,
  layouts, web viewer pages, JSON loaded into records, files in container fields, code outside
  FileMaker (Python, shell).
- **Can't be checked here:** what only a person can see, such as FileMaker Pro's own dialogs,
  another client or a printed page. Each goes on the QA checklist by name.
```

A solution an Agent writes is more than tables, fields, layouts and scripts, so the test covers
every part the change touches, not only the schema.

**After building:**
- Run the change's test and every earlier change's kept test, on the copy. Report measured
  evidence (numbers, output, what was compared), not "looks right".
- **A failing test stops the work,** whether it's this change's or an earlier one's. Report it
  plainly, and tell the Developer both locks, even when they only asked to release:
  - **The next change** waits until the test passes, or until the Developer approves carrying
    on. Record that approval in the sprint log, with its reason.
  - **The changelog entry and any release** wait for a pass, approval or not. A deadline
    doesn't open this one: a release never goes out with a failing test.

  Fix the code, never the test (hands off the referee, `linter-tests.md`).
- **Only after a pass,** the changelog entry gets a one-line **Tested** note: what was tested,
  how, and what wasn't (`project-records.md`). It travels inside the file with the changelog,
  so Developer Next sees what was proven; the detail stays in the sprint log.
- **The hand-back's Facts list every test that ran,** this change's and the earlier ones, and
  claim the gate. What couldn't be checked is on the QA checklist by name.

**Keep the tests.** Save each change's test in the project, so it runs again at the next change
without being rewritten: a test script in the development copy, a test file in the repo, or a
saved check with its expected result. A test that's wrong is a change of its own.

**No way to run a test?** A web viewer page with no harness, say. Say so at the project's first
change, propose a harness as its own piece of work for the Developer to decide, state what can be
checked without one, and put the rest on the QA checklist by name. A look in a browser preview
isn't a test.

## Before deploy

The Orchestrator's gate. Deploy isn't a stage: it's the Orchestrator's call, made by the
Developer, never the Agent. It asks: has every gate above been confirmed, not assumed? Has the
security sweep been run on the solution and the server? Is there a verified backup, and a way
back? Do users know what's changing?

Confirm before deploying:

- **Every stage gate confirmed** for this sprint's work, including QA testing and review.
- **A security sweep, clean or with the findings accepted in writing.** The solution side
  (accounts, privileges, secrets, the Agent's access) is in `security-deployment.md`; the
  server side (exposure, CVEs, logs, backups) goes to `cadenceux-fms-security`.
- **Tested on a copy, on each client** the users have.
- **Every change's test and kept test passing.** An approval to carry on past a failing test
  opened the next change only; it never stands in for a pass here. Each changelog entry has its
  Tested note.
- **The users' test passed,** or the Developer has accepted what's left in writing, with each
  piece of feedback sorted: fix now, later (into the brief), or not doing (`user-testing.md`).
- **A verified backup and a rollback plan:** what to restore, and how long it takes.
- **Release notes and a changelog, with the why:** what's new, what moved, what's gone and why,
  and the user stories it serves.
- **The brief and the changelog copied into the file,** the way the solution is updated
  (`project-records.md`), unless the project's config says not to.
- **The client's yes.**

**Record: Release checklist,** with each item and its evidence. A keen client, a deadline or
the Agent's confidence changes how small the sprint should be, not which checks run. If an item
isn't done by the agreed time, say so and recommend moving the date.

After deploy, collect what users say and do: it feeds the next needs analysis.

## Where the records go

In the project, unless it already has a place for them, under `docs/`. The full list, each
record's status and approval, the records table every reply ends with, and the copy inside the
FileMaker file are in `project-records.md`.

The sprint log starts with one line that tells the next reader where to begin, then the
entries, newest first:

```markdown
# Sprint log: bookings

Newest first. Every sprint starts by reading the project brief, the sprint plan and this log.

## Sprint 3, 2026-11-26: bookings screen (started from: solution design)

### Build hand-back
**Status:** Needs approval
**Done:** what was built, and the user stories it serves (S1, S3).
**Changed, and why:** each change with its reason, and the options considered.
**Facts:** verified how, and on what; the tests that ran, the earlier ones included. Not
verified: what wasn't, plainly.
**Caution:** the riskiest part. **Feelings:** what users will notice and have to unlearn.
**Process:** gate claimed, and what needs a decision.

### Test report
Cases, clients, data, and what happened for each, in the tester's words (`reviews.md`: every
item answered, no pass or fail ticks). Failures and where they went back to. The users' test, and
each piece of their feedback with how it was sorted.

### Review notes
Findings, optimisations (done or deferred, and why), security check, verdict.

**Next:** another sprint from [stage], or deploy. **Waiting on:** decisions.
**Cost:** tokens and time where the harness reports them; estimate against actual.
```

**Every sprint starts by reading the project brief, the sprint plan and the sprint log,** before
any other file. That's how a fresh session, a helper agent or Developer Next picks up where
the last one stopped. Where a fact is missing (why a button was dropped, what the logs
covered), write what's known, mark the gap, and ask; never invent the reason.

## What's standard practice and what's CadenceUX's own

**Standard practice:** developer testing, with the test written first and run with every change;
user stories with acceptance tests, and a brief agreed before work
starts (as in design's creative brief); user acceptance testing before release; a definition
of ready and a definition of done; quality gates between
stages; architecture decision records; test reports; code review; a security review and a
release checklist before production, with a verified backup and a way back.

**CadenceUX's own:** a gate at every stage, confirmed in the hand-back before the Orchestrator
moves the work on; the questions and the record for each stage; each change's test stated before
the build, checked against its story and direction, kept and run again; a Tested note in the
changelog; the QA checklist built from what the Agent couldn't test; every piece of work naming its
story; a status and an approval on every record, listed at the end of every reply; a copy of the
brief and changelog inside the FileMaker file; the Agent never marking its
own gate as passed; the size threshold for how much of this a job needs.
