# User testing: a version of the tests for the people who'll use it

QA testing checks the work against its tests of done, and it's written for the Developer: field
names, scripts, edge cases, every client. The people who'll use the solution need a different
test: the jobs they do, in their own words, and a place to say what worked and what didn't. That's
user testing (user acceptance testing), and the users' acceptance is one of the checks before
deploy.

It catches what QA testing can't: a screen that passes every test but doesn't fit how the front
desk actually works, a word nobody uses, a step people expect and can't find.

## Contents
- When it runs
- Writing the user test
- Running it
- Feedback
- The template

## When it runs

After QA testing has passed, before deploy. It can run alongside review.

| Size (`stage-gates.md`) | User test |
|---|---|
| **One-off change** | One line in the release checklist: who tried it, and what they said. Or "no user-facing change" |
| **Multi-step work** | A user test for the stories the work touched |
| **A project** | A user test for every story, run by people from each group in the brief's "Who it's for" |

A failed QA test means the work isn't ready for users: don't hand them something the Developer's
own tests already know is broken.

## Writing the user test

The Tester writes it, from the project brief's user stories and their acceptance tests
(`project-brief.md`):

- **Tasks, not features.** One task per acceptance test, phrased as the job: "A caller wants Dr
  Lee this afternoon. Book them in." Not "Test the Book button on Appointments Detail".
- **The users' own words.** No field, layout, table or script names, no "record", "portal" or
  "found set" unless the users say them. If the brief's stories use a word, use it.
- **What to start from:** which screen, which sample person or booking, and anything to have
  ready. Never the steps to get the answer: the test is whether they can find them.
- **One column for the answer: "How did it go?",** in their own words, required on every task.
  No worked or didn't choice beside it: the words say what happened (`reviews.md`).
- **A few open questions at the end:** what was harder than now, what they looked for and couldn't
  find, what they'd change first.
- **How long it takes,** and who to ask for help.

## Running it

- **On a copy, with real-looking data,** never production and never real client records shared
  outside the team that may see them. Same rule as QA testing.
- **On the clients they'll use** (the project config's `clients`).
- **Watch one person do it if you can.** Where they hesitate says more than the form.
- **Getting it to them:**
  - the Markdown file printed or shared
  - a shareable page, where the harness can publish one (in Claude apps, an artifact)
  - or inside the solution, as a layout or web viewer page, when the project has one for feedback

## Feedback

First check every answer is about its task (`reviews.md`). An empty answer, an "ok" on its own,
random text or something unrelated goes back to the tester, named, and the users' acceptance
stays open. Never fill an answer in for them.

Every item of feedback goes in the test report (`docs/sprint-log.md`, under the sprint's test
report), with who said it, and is sorted with the Developer:

| Sort | What happens |
|---|---|
| **Fix before deploy** | Back to the stage that owns it (a bug to the Developer role, a wrong design to the Architect), then QA testing and the users' test again for that story |
| **Later** | A new or changed user story in the brief (the Analyst's), confirmed by the client |
| **Not doing** | Recorded, with the reason, so it isn't raised again unanswered |

**The users' acceptance is a before-deploy check:** the user test passed, or the Developer has
accepted what's left in writing. Never deploy and collect the feedback afterwards instead.

## The template

`docs/user-test-[version or sprint].md`.

```markdown
# Trying the new [area]: [date]

**For:** [who]. **Takes:** about [n] minutes. **Questions:** [who to ask].
You're trying a practice copy. Nothing you do here changes the real [solution].

## Before you start
[Which screen to open, which sample person or booking to use.]

## Tasks
Every task needs an answer, in your own words: what happened. If you couldn't do one, say why.

| # | Do this | How did it go? (required) |
|---|---|---|
| 1 | A caller wants Dr Lee this afternoon. Book them in. | |

## At the end
1. What was harder than the way you do it now? (required)
2. What did you look for and not find? (required)
3. What would you change first? (required)

**Your name:**            **Date:**
```
