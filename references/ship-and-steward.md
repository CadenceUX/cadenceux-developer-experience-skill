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

## In an ADK project: the repo and the file

ADK work moves along two separate paths, and `/ship` sees only one of them:

- **The repo:** `adk.json`, `AGENTS.md`, the standards and linter tests, `webviewer-apps/`, and
  the project records. `/ship` commits these, reviews their diff and watches CI.
- **The file:** the `filemaker` CLI changes schema, scripts and layouts directly in the file
  `adk.json` points at. `adk deploy` writes the built web viewer app into that same file. No
  pull request, diff, CI or merge stands between either one and that file.

So:

- **During the build, `adk.json` points at a development copy.** If it points at the client's
  live file, every `filemaker` edit and every `adk deploy` is already in production, whatever
  state the pull request is in. Check the target before the sprint's first write. Re-point it
  with `adk connect`. Re-pointing deploys nothing by itself, but every later edit and
  `adk deploy` lands wherever it points. So look for a commit that points `adk.json` at
  production when you read what `/ship` pushed, and send it back.
- **When a target isn't clearly a copy, ask.** If it turns out to be production, say the changes
  are live now, check them there, and have the way back ready.
- **The hand-back lists the file-side changes separately** (fields, scripts, layouts, the
  deployed app), because the pull request doesn't show them. QA testing and review cover both
  the file and the repo.
- **CI on GitHub usually can't reach the file.** It checks the app code (lint, types, build),
  not the schema. A linter test that reads the schema runs where the file can be reached.
- **Deploying means running `adk deploy`, and moving the file changes, against the
  production file, after the before-deploy gate.** No merge or commit deploys anything in an
  ADK project. The exception is a repo with a pipeline that deploys on merge (see Before the
  first push).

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
