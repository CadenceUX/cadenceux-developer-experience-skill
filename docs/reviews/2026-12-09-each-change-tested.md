# Review: each change comes with its test (K7 and K8)

**Status:** round 1, answered by Darrin on 9 Dec 2026. Ten items approved; three go to round 2
(`docs/reviews/2026-12-09-each-change-tested-round-2.md`). Written by the Agent on 9 Dec 2026 for
the story in `docs/stories/2026-12-06-each-change-tested.md`.

## What to do

1. Read each question. Each one is a yes or no question, and the Agent's recommendation is
   underneath.
2. Type your answer after **Your answer:**. "Yes" is enough. If it's a no, or you want something
   changed, say what in a few words.
3. Save the file and tell the Agent you're done.

That's all. If every answer is yes, the story is approved: K7 and K8 go into the skill's brief,
and the Agent starts on the evals. Nothing in the skill changes before then. An empty answer, or
"ok" or "fine" on its own, comes back to you.

---

## The problem and who it's for

**1. Is this the problem?** When the Agent makes a change, it checks its own work in a preview
and writes the changelog. Nobody agrees a test before it builds, checks the change against the
brief, or keeps the test to run again next time. On fms-sweep (5 and 6 Dec), six changes went out
in a day like this, and the QA checklist grew to 36 open items.

Your answer: yes

**2. Is this who it's for?** You as the Developer directing the Agent; Developer Next, reading the
changelog later; the Agent itself; and students of the Train Your FileMaker AI Agent class.

Your answer: yes

**3. Is this the goal?** Every change the Agent makes comes with the testing you'd have done if
you'd written it yourself: agreed before it builds, run before it reports, and in the changelog
only when it passes.

Your answer: yes

## The two stories

**4. Should every change come with its own test (K7)?** That means five things:

- Before it changes any file, the Agent tells you the test: what will be true and how it'll be
  checked. It covers every part the change touches, including web viewer pages, JSON, container
  files and code outside FileMaker, and says which parts it can't check.
- It names the story in the brief that the change serves, and how the change moves towards the
  best end result, not just what was first asked. If no story covers it, it says so.
- Its report gives measured results, not "looks right". If the test fails, nothing is released.
- The changelog entry is written only after the test passes, with a one-line **Tested** note.
- Anything it couldn't test goes on the QA checklist by name.

Your answer: yes

**5. Should the tests be kept and run again (K8)?** That means four things:

- Each test is saved in the project and runs again at the next change.
- If a later change breaks an earlier test, the Agent reports it before any changelog entry.
- A test is never changed in the same change as the code it checks.
- If a project has no way to run a test, the Agent says so at the first change and proposes a
  way to run one as its own piece of work.

Your answer: the test must pass or be approved before continuing

## What's left out, and the limits

**6. Is it right to leave these out?** Your own QA testing, user tests and reviews stay as they
are. The Agent never marks its own work as passed. No writing tests for code nobody's changing.
Each project's test tools are chosen in solution design.

Your answer: yes, the agent is not in charge of user qa testing

**7. Are these the right limits?** A preview isn't FileMaker Pro, so some things still need you to
look. Some projects can't run a test until they have a way to. Each request takes a little longer.
It's advice the Agent can skip; a hook that forces it is a separate plugin, later. It has to work
for one person on their own.

Your answer: yes, a hook later

**8. Is this how to tell it worked?** The new evals pass on Haiku, Sonnet and Opus and beat the
current 3.2.1; every changelog entry has a Tested note; fewer QA items per release; breaks found
when building, not in QA; no release with a failing test.

Your answer: testing of a skill is different to testing a function written in filemaker

## Four decisions

**9. Should the Agent tell you the test and go ahead, without waiting for your yes?**
Recommended: yes, and wait only when the request is unclear.

Your answer: yes

**10. Should one-off changes get a test too, not just sprint work?**
Recommended: yes, because that's where testing is missing now.

Your answer: yes

**11. Should the one-line Tested note go in every changelog entry, inside the FileMaker file?**
Recommended: yes, so Developer Next can see it; the detail stays in the sprint log. On 8 Dec you
said "each solution requires a changelog table that stays with the file, for Developer Next". How
the changelog is kept inside the file doesn't change.

Your answer: yes

**12. Are you the one who approves this story and the change to the skill?**
Recommended: yes, as the skill's owner.

Your answer: yrs

**13. Should the skill's brief change to match?** K7 and K8 are added to its user stories, and its
goal becomes: "ships work that was asked for, tested by the Agent as it builds and by people
before deploy, and recorded well enough that the next developer knows why".

Your answer: yes

---

Reviewed by: Darrin

Date: 09.12.2026

---

## The Agent's check of each answer

Checked by the Agent on 9 Dec 2026 against `references/reviews.md`. Darrin's answers above are
unchanged.

| Item | Answer | Accepted? |
|---|---|---|
| 1. The problem | "yes" | Yes: approved |
| 2. Who it's for | "yes" | Yes: approved |
| 3. The goal | "yes" | Yes: approved |
| 4. K7 | "yes" | Yes: approved |
| 5. K8 | "the test must pass or be approved before continuing" | Yes, as a change to make: K8's second point now says the Agent stops at a failing test until it passes or you approve carrying on. Back in round 2 |
| 6. Left out | "yes, the agent is not in charge of user qa testing" | Yes: approved, and the note matches the story |
| 7. The limits | "yes, a hook later" | Yes: approved |
| 8. How to tell it worked | "testing of a skill is different to testing a function written in filemaker" | Yes, as a change to make: the measures are now split into testing the skill and testing the FileMaker work. Back in round 2 |
| 9. Go ahead without waiting | "yes" | Yes: approved |
| 10. One-off changes | "yes" | Yes: approved |
| 11. Tested note in every entry | "yes" | Yes: approved |
| 12. Who approves | "yrs" | Not yet: probably "yes", but the Agent doesn't guess. Back in round 2 to confirm |
| 13. The brief changes | "yes" | Yes: approved |

