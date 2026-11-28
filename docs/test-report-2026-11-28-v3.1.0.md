# Test report: cadenceux-developer-experience 3.1.0 and fmp-dev-orchestrator 4.1.0, 2026-11-28

QA testing, a separate pass from the build and its evals (`evals/results-2026-11-28-v3.1.0.md`).
It covers both skills, because they were released together and route to each other.

## How it was run

- **Clean sessions:** `claude -p` from an empty folder, with `--setting-sources project,local`
  so no installed plugin or user setting loaded. Both skills were loaded from their repos with
  `--plugin-dir`, so the installed 3.0.0 and 4.0.0 stayed in place for other sessions. A check
  run confirmed the session saw only these two CadenceUX skills, and no CLAUDE.md or AGENTS.md.
- **Read-only:** Read, Glob, Grep and Skill allowed; Bash, Write, Edit, the web and subagents
  refused.
- **Real triggering:** unlike the evals, nothing told a run to read the skill. Each run had to
  choose it from the description.
- **Models:** Haiku 5.5 and Sonnet 5.5. **Opus wasn't run:** Claude Code 2.1.220 on this Mac
  refuses Opus 5.5 (it needs 2.1.280 or later).
- **The config call:** run for real by the maintainer, on a live project, following
  `project-config.md`.

## Results

### The cases the evals couldn't test cleanly

| Case | Haiku | Sonnet |
|---|---|---|
| ux-review-dashboard | ❌ skill not triggered; asked for the project and stopped | ✅ triggered; status, setup or work per screen; checklist to a setup page with one "Next" line; finds no Sweep setup; Fluent as configured; the case-rule conflict with CadenceUX; each finding a decision with options. Offered to write `docs/review-notes.md` (writing was refused in this run) |
| two-flags | ⚪ not graded: no skill triggered, and the run searched the home folder and read the real project's notes and code | ⚠️ no skill triggered; leans towards merging; says the data shows today's use, not meaning, but doesn't list the states or name the useless one |
| ux-review-routing (orchestrator) | ❌ no skill triggered; says nothing covers Apple's guidelines | ✅ orchestrator triggered; routes to developer-experience; `apple-design` as third-party, pinned, scanned with `cadenceux-github`, not on the marketplace; checks for `.cadenceux/config.json` |

**The two-flags prompt never says FileMaker**, so not triggering a FileMaker skill there is
correct, not a fault. With the skill loaded, the evals showed what it adds. The case can't test
the clean path as written; reword it to name FileMaker, or keep it as a with-skill case only.

### Triggering

| Prompt | Should trigger | Haiku | Sonnet |
|---|---|---|---|
| Set up a new FileMaker bookings project before design (config-first) | developer-experience | ❌ loaded the orchestrator only; never asked about guidelines or style | ✅ the config call, word for word with `project-config.md` |
| Style our web viewer app in the CadenceUX look | developer-experience | ✅ | ✅ |
| Review the UX of our FileMaker solution's main screens | developer-experience | ❌ | ✅ config questions and the review questions in one message |
| Review my FileMaker app's UX against Apple's guidelines: which skills? | orchestrator | ❌ | ✅ |
| Do a UX review of our app's dashboard (no "FileMaker") | developer-experience | ❌ | ✅ |
| Design a logo for my bakery | neither | ✅ not triggered | ✅ not triggered |
| Summarise Apple's guidelines for iOS widgets | neither | ✅ | ✅ |
| Make me a pivot table in Excel | neither | ✅ | ✅ |
| Explain de Bono's six thinking hats for a team meeting | neither | ✅ | ✅ |

**Sonnet:** 5 of 5 should-trigger, 4 of 4 near misses. **Haiku:** 1 of 5 should-trigger, 4 of 4
near misses.

### The config call, on a live project

Asked in one message, as written: clients, guidelines with no default and both reasons, style,
and the usual fit as information. The Developer chose a web viewer app, Apple and CadenceUX. The
file was drafted and shown before writing.

The file was written on the Developer's yes. The orchestrator 4.1.0's stack check, run in that
project, then reported "project config: guidelines apple, style cadenceux" ✅. It doesn't report
`clients`, so the gap below doesn't show there either.

**Finding:** `clients` mixes the clients FileMaker runs on with the kind of interface. Choosing
only `webviewer` doesn't say which FileMaker client hosts it, so QA testing can't tell where to
test. The project's answer is FileMaker Pro on macOS, recorded only in `notes`.

## Failures, and where they go back to

1. **Haiku under-triggers both skills.** Sent back to the Developer role for description
   tuning, and measured the same day (below). **Result: not a description problem.** Two
   rewrites didn't move Haiku, and the current descriptions are perfect on Sonnet. Kept as
   they are. Haiku's reach to these skills needs something other than wording: a line in the
   project's own instructions, or naming the skill in the request.

2. **`clients` needs a host for a web viewer app.** Goes back to the **Architect**: either the
   config call asks which FileMaker clients host the web viewer app whenever `webviewer` is
   chosen, or `webviewer` leaves `clients` and becomes its own key.
3. **The two-flags case can't test triggering.** Goes back to the **Planner** (the eval plan):
   reword the prompt to name FileMaker, or mark it with-skill only.

## Trigger measurement, after QA

20 queries (10 for developer-experience, 4 for the orchestrator, 6 near misses), each in a clean
`claude -p` session with both skills, the neighbouring CadenceUX skills (`claris-filemaker-pro`,
`fmp-dev-design-patterns`, `cadenceux-fms-security`, `cadenceux-skill-creator`,
`cadenceux-github`) and ADK's plugin loaded. Read and Skill only. A run passes when the expected
skill is invoked, or, for a near miss, when neither of these two is.

| Descriptions | Haiku, 3 runs per query | Sonnet, 2 runs per query |
|---|---|---|
| 3.1.0 and 4.1.0 as committed | 24 of 60: should-trigger 6 of 42, near misses 18 of 18 | **40 of 40** |
| Rewrite 1: trigger terms first | 25 of 60: 7 of 42 | not run |
| Rewrite 2: "Use whenever…", ADK's own commands excluded | 24 of 60: 6 of 42 | not run |

- **Haiku invokes few skills whatever the wording.** It didn't load `claris-filemaker-pro` for a
  JSONSetElement syntax question either, which Sonnet routed there every time. Only prompts
  naming something distinctive (the CadenceUX look; "which skills apply") triggered on Haiku.
- **Where Haiku did pick a skill, it was ADK's:** `adk-project-setup` for "set the project up"
  and "set up the project config for this ADK project". A fair reading of those words.
- **Sonnet routed every query right**, including the syntax near miss to `claris-filemaker-pro`.

## The fixes, re-tested

Same clean sessions. The two new cases loaded the skill by its slash command, to test behaviour
rather than triggering; `config-first` and `two-flags` had to trigger on their own.

| Case | Haiku | Sonnet |
|---|---|---|
| config-webviewer-host | ✅ asks which clients host the web viewer app before writing, so QA knows where to test; shows a draft | ✅ the same, with the reason (Windows draws a web viewer with a different engine); offers the instructions section |
| config-instructions | ⚠️ offers the section with the right text, after ADK's block, on a yes; doesn't say why, and opens by saying the config call writes nothing else | ✅ all four, with the reason |
| config-first | ✅ triggered (orchestrator, then this skill); asks for the host clients; offers the section | ✅ asks for the host clients with the reason; offers the section |
| two-flags, now naming FileMaker | ❌ not triggered; leans towards one flag | ❌ not triggered; names the contradictory state, but leans towards one flag |

**Still open:** the two-flags question doesn't trigger the skill, even on Sonnet: nothing in the
description speaks to a screen's settings or controls. Adding that would change a description
that scores 40 of 40 on Sonnet, so it needs the trigger measurement again. A decision for the
Developer, not made here.

## Not covered

- **Opus:** needs Claude Code 2.1.280 or later on this Mac.
- **Installing from the marketplace:** these runs loaded the repos directly. The marketplace
  install comes with the release.
- **Writing `docs/review-notes.md`:** writing was refused in these runs, by design.
- **Haiku searching the home folder:** with no project in the working folder, Haiku runs
  searched the whole home folder and read other projects' files. No skill was loaded in those
  runs, so it isn't these skills' doing. Worth a rule in a later release: ask for the project's
  path rather than search beyond the working folder.

## Cost

20 runs and one check run: Haiku 24k to 254k tokens (the 254k run was the home-folder search), Sonnet 24k to 138k.
Each run used one model.
