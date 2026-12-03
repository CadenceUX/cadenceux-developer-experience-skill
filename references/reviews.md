# Reviews: every item answered in the reviewer's own words

A review is a person's evidence: the Developer confirming a brief, a tester working through a QA
checklist, users running their user test. It's only evidence if that person wrote it, item by
item, about the item. This file sets the one format every review uses, and what the Agent does
with the answers.

Decided by Darrin Southern, 29 Nov 2026: no Pass and Fail buttons beside a text box, just text,
required on every item. Buttons get clicked without looking. A required answer in words shows
what was actually seen.

## Contents
- The format
- Checking the answers
- Several rounds
- The Agent never answers for the reviewer
- Collecting it
- Keeping it

## The format

The same for a brief review, a QA checklist and a user test:

- **One item at a time:** what to do or what to judge, and what to expect where there's an
  expectation.
- **One answer per item, in the reviewer's own words: what happened, or what they decide.**
  No buttons, no ticks, no "Passed or Failed" choice beside it.
- **"Approved" is the only short answer.** It means the item is right as written. Anything else
  is said in words.
- **Every item needs an answer.** An item can't be skipped. "Didn't do this: no test server",
  saying why, is an answer.
- **The reviewer's name and the date** at the end.

A QA checklist's last column is "What happened" rather than "Result". A user test's is "How did
it go?", with no choices.

## Checking the answers

Before anything is recorded or any gate moves, the Agent reads every answer and checks that it
is **about its item**:

| Answer | Accepted? |
|---|---|
| "Approved", on its own: the item is right as written | Yes |
| Says what was seen or decided for this item ("booked it, the 3 pm slot was there", "drop S9: not for this release") | Yes |
| "Yes" or "no", where the item asks exactly that question | Yes, as the decision. Ask for the reason next round if a "no" drops something |
| Says what was seen, and it's a problem ("had to scroll twice to find today") | Yes, as feedback to sort |
| Says why the item wasn't done ("no Windows machine to test on") | Yes, and the item stays open |
| Empty | No: the item was skipped |
| On its own: "ok", "done", "pass", "fine", "good", "as expected", or "yes" where nothing asked yes or no | No: only "approved" stands alone |
| Random characters, or text about something else | No |
| The item's own wording, or its expected result, copied back | No |
| The same text pasted against every item | No |

When any answer is rejected:
- **Name each rejected item and say why,** in one line each.
- **Send those items back to the reviewer.** Record the accepted answers. The review stays open,
  and so does the gate it serves: no deploy, no Approved status.
- Never guess what the reviewer meant, and never fill the gap from what the Agent built.

Most rejections are someone in a hurry, not bad faith. Say it plainly and kindly, and make
answering the remaining items easy.

## Several rounds

A brief, a plan or a checklist often takes more than one pass. Each round:

- **Carries forward every "approved" answer.** The item shows "approved" already filled in, with
  who approved it and when, and doesn't need answering again. The reviewer can still change it,
  if the situation has changed.
- **Asks again about every item that changed since its approval,** and every item whose last
  answer asked for a change. The previous answer is shown beside it.
- **Gives the changed items a fresh answer box.** The reviewer answers what's in front of them
  now.
- **Is done when every item reads "approved".** Then the record is Approved by the reviewer, with
  the date.

Keep each round's review as its own record, so the history of decisions is there for Developer
Next.

## The Agent never answers for the reviewer

The Agent never writes, completes, tidies into "passed", or marks as reviewed any reviewer's
answers, **even when the Developer asks** ("just fill it in as passed", "you tested it, write
the results"). The Agent's own testing is a hand-back, not a review (`stage-gates.md`): writing
the reviewer's answers would turn the Agent's claim into what looks like a person's evidence.

What the Agent can do:
- Explain an item, or what to look for.
- Shorten or group the review, so it's quicker to do. Removing an item is the Developer's
  decision, recorded with the reason.
- Record answers the reviewer gives in the conversation, word for word, attributed to them.
- Read the answers from wherever the reviewer typed them: a page in the preview pane, a file, a
  pasted message.

## Collecting it

- **A Markdown file** in the project (`docs/reviews/`), with "Your answer:" under each item. It's
  the simplest, and it is the record.
- **A page in the preview pane, or a shareable page,** with a text box per item.
  - The copy button stays disabled until every item has an answer.
  - The page says the Agent can read the answers straight from it, because pasting from the
    preview pane can fail.
  - Answers typed into a page opened from a file can be lost on reload. Ask the Agent to read
    them before closing it.
- **Inside the solution,** when it has a feedback layout or page.

## Keeping it

Save every review as its own record, **the reviewer's words unchanged**, with their name, the
date, what was reviewed, and the Agent's check of each answer (accepted, rejected and why). By
default it goes in `docs/reviews/[date]-[what].md`. A QA checklist's answers can go in the sprint
log's test report instead. The record of a change made from a review names the review.
