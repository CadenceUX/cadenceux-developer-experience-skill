# Project records: where they go, who approves them, and the copy in the file

The project's records (the brief, plans, decisions, hand-backs, test reports, the changelog) are
how Developer Next learns why the solution is the way it is. This file says where they live,
how each one is approved, how every reply reports on them, and how a copy travels inside the
FileMaker file.

## Contents
- Where the records go
- Status and approval
- The records table in every reply
- A copy inside the FileMaker file
- What not to do

## Where the records go

In the project, under `docs/`, unless it already has a place for them. The project folder, in
git, is the master copy: every change is tracked, and diffs show what changed. Say so whenever
the copy inside the file comes up: the file's copy is never the master.

| Record | Default file | Stage |
|---|---|---|
| Project brief | `docs/project-brief.md` (`project-brief.md`) | Analyst |
| Sprint plan | `docs/sprint-plan.md`, the current sprint's plan at the top | Planner |
| Design decision records | `docs/decisions.md`, newest first | Architect |
| Build hand-back, test report, review notes | `docs/sprint-log.md`, one entry per sprint, newest first | Developer, Tester, Reviewer |
| User test | `docs/user-test-[version or sprint].md` (`user-testing.md`) | Tester, then the users |
| Release checklist | `docs/release-checklist.md`, one per deploy, newest first | Orchestrator |
| Changelog | `CHANGELOG.md` at the project root, newest first, with the why, the stories served, and a one-line Tested note: what was tested, how, and what wasn't. Written only after the tests pass; the detail stays in the sprint log (`stage-gates.md`) | Orchestrator, at each release |
| Project config | `.cadenceux/config.json` (`project-config.md`) | Orchestrator |
| Reviews | `docs/reviews/[date]-[what].md`: each review in the reviewer's own words (`reviews.md`) | Whoever reviews |

## Status and approval

Every record carries its status at the top: a single record (the brief, the config) for the whole
file, and a log (sprint log, decisions, changelog) on each entry.

| Status | Means |
|---|---|
| **Draft** | Still being written; nobody needs to look yet |
| **Needs approval** | Finished; waiting for the Developer (or the client, for the brief) |
| **Approved by [who], [date]** | Confirmed, in their own words |

- **The Agent never marks a record approved.** Approval comes from the Developer in the
  conversation ("yes, that's right", "approved"), or the client's, relayed by the Developer.
  For a brief, a test or a checklist, approval is a review answered item by item
  (`reviews.md`).
  Record who and the date. The same rule as gates: the Agent claims, the Orchestrator confirms.
- **Changing an approved record sets it back to Needs approval,** with a line saying what
  changed.

## The records table in every reply

Every answer that used this skill in a project ends with the records, after the skills and tools
(SKILL.md, Disclosure). It lists **every record the project has**, not only the ones this reply
touched, so the Developer can see at a glance what's waiting on them:

```markdown
**Project records**
| Record | This reply | Status |
|---|---|---|
| docs/project-brief.md | — | Approved by Sam Lee, 2026-11-20 |
| docs/sprint-plan.md | Read | Approved by Sam Lee, 2026-11-26 |
| docs/sprint-log.md | Updated: Sprint 3 hand-back | Needs your approval |
| docs/decisions.md | — | Needs your approval (D4, since 2026-11-27) |
| CHANGELOG.md | — | Draft (0.4.0, not released) |
| docs/user-test-0.4.0.md | Not written yet: needed before deploy | — |
```

- **This reply:** what the reply actually did. Created or Updated (and what) only for a file it
  wrote; Read only for a file it opened. A record it knows of only from the conversation, or a
  draft shown in the reply but not written to the file, is "—" or "Drafted above, not written".
  Never report a read or a write that didn't happen.
- **A record the work needs and the project doesn't have** gets a row saying so, and when it's
  needed.
- **No project** (a general question, no project folder): leave the table out.
- **Several work streams** (`project-brief.md`): one table per stream, headed with its name, or
  one table with a Stream column.
- **Keep it to one row a record.** The detail is in the records themselves.

## A copy inside the FileMaker file

Developer Next may only ever receive the .fmp12. So, unless the project's config says not to,
each release puts a copy of the **project brief** and the **changelog** inside the file. The
project folder stays the master; the file's copy is written from it, never edited in the file.

**First ask how the solution is updated,** once per project, because the copy has to travel the
same way, and record the answer in the project config (`project-config.md`). When the config
doesn't say, open the answer with the question, before any advice, and give the advice for each
answer below it:

| How it's updated | Where the copy goes |
|---|---|
| **New schema:** the file is replaced, or a new copy's schema is deployed with production's data migrated into it (the Data Migration Tool, OttoFMS) | **Comment-only scripts** in a `Project records` script folder: one for the project brief, and one per release for its changelog entry ("Changelog 0.4.0, 2026-11-29"), each made only of comment steps, a paragraph a step. Scripts are schema, so they deploy with it. Developer Next reads them in the Script Workspace |
| **Content:** the file loads its working parts (HTML, JavaScript, JSON, scripts held as text) from a URL, a bundle or a record, the way OttoDeploy updates itself, and the schema rarely changes | **In the update package,** beside the content: the brief and the changelog ship with each release and load into the file the same way the content does, and the solution shows them where it shows its developer notes (an About page, say) |
| **Both** | Both: the comment scripts carry the schema's history, the package the content's |

- **Not a table in the development copy.** A table's rows are data. A deploy that migrates
  production's data keeps production's rows and drops the copy's, so the records would vanish at
  the first deploy. A solution updated by content can keep them in a table only when its own
  update path loads them there.
- **Written by ADK, on the copy, before deploy.** Comment-only scripts with the `filemaker` CLI
  (create or update the script; `fm-cli` has the shapes). A package through the project's own
  build step. Read it back after writing. Without ADK (FileMaker 26.0.3 or earlier), give the
  Developer the script names and the comment text to paste.
- **Names follow the project's standards** (ADK's `filemaker-standards`), with no triggers and
  nothing that runs.
- **Only the brief and the changelog by default.** Decisions can go in when the Developer asks.
  Sprint logs, test reports, user feedback and review notes stay out: they hold people's words
  and real data, and the file may travel further than the project folder.
- **Check before writing** that nothing in the copy is a secret, a password or another client's
  name.
- **A solution that's sold or published** ships its own copy, written for the buyer: the master's
  brief and changelog name the client, its servers and its people. Add a step to the project's
  publishing checklist that replaces or scrubs them in the public build.
- **Hide them in any mode for showing the solution to others** (a presentation or demo mode), for
  the same reason.
- **Use the solution's own loading path.** A solution that already fills its pages from bundled
  files (lists, settings, HTML) can carry the records the same way: the build step packs them,
  and the loader puts them where the developer notes are. First tried on fms-sweep, 29 Nov 2026.
- **It's a release step:** the release checklist (`stage-gates.md`) has a line for it.

## What not to do

- Don't let a record's status say Approved because the work went well.
- Don't keep records only in the conversation: a fresh session can't read it.
- Don't edit the copy inside the file; change the master and write the copy again.
