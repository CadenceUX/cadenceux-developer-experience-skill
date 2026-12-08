# Review, round 2: each change comes with its test (K7 and K8)

**Status:** done. Every item approved by Darrin on 9 Dec 2026, so the story is approved. Written by the Agent on 9 Dec 2026 after your round 1
answers (`docs/reviews/2026-12-09-each-change-tested.md`), for the story in
`docs/stories/2026-12-06-each-change-tested.md`.

## What to do

1. Three items are left. Read each one: your round 1 answer is shown, then what changed.
2. Type your answer in the box. "Yes" is enough. If it's still not right, say what to change.
3. Tell the Agent you're done.

If all three are yes, the story is approved.

## Already approved in round 1

Approved by Darrin on 9 Dec 2026, carried forward:

- 1. The problem; 2. Who it's for; 3. The goal; 4. K7, each change comes with its test.
- 6. What's left out ("the agent is not in charge of user qa testing"); 7. The limits ("a hook
  later").
- 9. Go ahead without waiting; 10. One-off changes too; 11. A Tested note in every changelog
  entry; 13. The brief changes to match.

---

## Three items left

**5. Is this right for K8 now?** Your round 1 answer: "the test must pass or be approved before
continuing". The second of K8's four points now reads:

- If a later change breaks an earlier test, the Agent reports it before any changelog entry,
  and stops. It doesn't carry on until the test passes, or you approve carrying on. Your
  approval is recorded with its reason.

The other three points are unchanged. A release still never goes out with a failing test.

Your answer: yes

**8. Is this right for how to tell it worked?** Your round 1 answer: "testing of a skill is
different to testing a function written in filemaker". The measures are now in two sets:

- **The skill does it,** tested with the skill's evals: the new evals pass on Haiku, Sonnet and
  Opus and beat 3.2.1. An eval checks what the Agent says and does when asked for a change, not
  FileMaker code.
- **It works in a FileMaker project,** tested in the project over a sprint or more: every
  changelog entry has a Tested note; fewer QA items per release; breaks found when building, not
  in QA; no release with a failing test.

Your answer: yes

**12. Are you the one who approves this story and the change to the skill?** Your round 1 answer
was "yrs". It's most likely "yes", but the Agent doesn't guess, so please confirm.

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
| 5. K8 | "yes" | Yes: approved |
| 8. How to tell it worked | "yes" | Yes: approved |
| 12. Who approves | "yes" | Yes: approved |

With round 1's ten approvals, all thirteen items are approved. The story is **Approved by Darrin
Southern, 9 Dec 2026**.
