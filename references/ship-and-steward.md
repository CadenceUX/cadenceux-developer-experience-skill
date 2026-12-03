# Claude Code's /ship and /steward

Two Claude Code commands for work kept in a git repo on GitHub: a web viewer app, an ADK
project, a skill. `/ship` commits and pushes, opens a pull request if there isn't one, reviews
the change, then fixes CI failures, conflicts and review comments while it watches the pull
request. `/steward` does the watching and fixing without the review. Neither merges.

What they do in detail changes between Claude Code releases. Check the description Claude Code
lists for each one today, not this page (delegate the perishable).

## Where they sit: the end of implementation

They are the pull-request code check, and it stays inside implementation. After `/ship`, the
work still needs a build hand-back, QA testing on each client, review and optimise, the users'
test and the before-deploy gate. **A merged pull request isn't a deploy.** It's a change in the
repo, not on the client's server. The hand-back after `/ship` names QA testing as the next stage.

Native FileMaker work (schema, scripts and layouts changed in the file through ADK) usually
isn't a pull request at all. `/ship` covers only the parts that live in the repo.

## Only the Developer starts them

Only a line the Developer types starts `/ship` or `/steward`. The Agent can't start either one,
and mustn't say it has. When the build is ready, end the hand-back with "Ready for you to type
`/ship`", and say what it will do and what it won't. Asked to "ship it", tell the Developer to
type `/ship`, and list the stages still to come.

## Its review is evidence, not the review

When `/ship` runs in the session that built the work, the builder is checking its own work. In
a fresh session it's still a check of the diff, not a judgement of the whole result against
the need. Either way:

- Put what it found and fixed in the hand-back's **Facts**.
- QA testing comes next. Review and optimise follows it, from a fresh session, another skill or
  time away, and judges the code, the tests, the UI and the UX against the brief.
- "/ship found nothing, can we count that as review?" No. Say why, and say which stage is next.

## Hands off the referee, inside the fix loop

`/ship` and `/steward` fix failures without asking each time, so a failing linter test is where
a quick fix loosens the rule. The rule in `linter-tests.md` holds in the loop too: fix the code
to meet the rule, and treat a wrong rule as its own change, flagged for the Developer.

Before QA testing, read every commit the command pushed. If a commit in the same pull request
changes a test, fixture, standard or linter rule, send that commit back. The hook in
`linter-tests.md` blocks that edit whoever makes it, so it enforces the rule inside the loop.
Offer it.

## A new contractor

The first time either command works on a project, and after a Claude Code update that changes
it, treat it as a new contractor. Before trusting its second pull request, read the first: the
commits, every fix it pushed and anything it posted on the pull request.

## Before the first push

`/ship` pushes to GitHub, and a push can't be taken back from anyone who has seen it. Before its
first push on a project:

- **Visibility.** A client's solution goes in a private repo unless the client says otherwise.
- **Scrub client material first:** names, server addresses, accounts, credentials, and exports
  or test files holding real records. `cadenceux-github` owns the scrub, and the recovery if
  something has already been committed.
- **Development stays off production.** If the repo deploys when a pull request merges, then
  merging *is* deploying: the before-deploy gate comes before that merge.

## Merging

Merging is the Developer's call, never the command's and never the Agent's. A merge that
deploys waits for the before-deploy gate. A merge that doesn't deploy still leaves QA testing
and review to pass before anything reaches the client.
