# Project config: the choices a project makes once

A FileMaker project makes a few choices that every later stage depends on: which clients it runs
on, whose design guidelines its interface follows, and how it looks. Asked once and written down,
they stop each review and each build from guessing. Guessing is how a review ends up applying
Apple's guidelines to a solution that runs on Windows.

## Contents
- When to run it
- The questions, in one message
- The file
- The project's own instructions
- Reading it later
- What not to do

## When to run it

- At the start of a FileMaker project, before solution design, when `.cadenceux/config.json`
  doesn't exist in the project folder.
- When the Developer asks to configure the project, or to change a choice.
- Before a UX review or styling work, if the file is missing. Say it's missing in a line, and run
  this rather than assuming a platform.

## The questions, in one message

Ask them together. Decisions are the critical path, and one question per step wastes the
Developer's time.

1. **Target clients:** FileMaker Pro on macOS, FileMaker Pro on Windows, FileMaker Go,
   WebDirect, web viewer apps inside FileMaker, or the Data API from another app. This decides
   where QA testing happens, and which platform conventions apply.
   - **A web viewer app runs inside a FileMaker client.** When web viewer apps are chosen, ask
     in the same message which clients host them, and record those too. A list that holds
     only `webviewer` doesn't say where to test: FileMaker on Windows draws a web viewer with a
     different engine, and fonts and shortcuts differ.
2. **Design guidelines:** Apple's Human Interface Guidelines, Google's Material Design, or
   Microsoft's Fluent Design.
   - **Offer all three with no default.** It's the Developer's choice, per project.
   - **Say why it can't be guessed:** a web app built in FileMaker can run on any client, and
     most FileMaker projects end up running on Windows clients, even when they're built on a
     Mac.
   - **Name the usual fit, as information, not a choice:** Apple suits Mac-only solutions, Fluent
     suits Windows, and Material suits a web app that has to feel at home in a browser.
3. **Interface style:**
   - **CadenceUX:** the CadenceUX look (`interface-style.md`).
   - **The client's own brand:** ask where its colours, type and logo are kept.
   - **The platform default:** the guidelines' own look, and FileMaker's built-in themes for
     native layouts.

   Guidelines decide how the interface behaves; style decides how it looks. A client project can
   follow Fluent in the client's brand.
4. **How the solution is updated,** so the copy of the project's records inside the file
   travels the same way (`project-records.md`): new schema (the file replaced, or a copy's
   schema deployed with production's data migrated), content the file loads from a URL or a
   bundle (the way OttoDeploy updates itself), or both. And whether the Developer wants that
   copy at all: it's on unless they say no.
5. **Who chose, and when:** recorded with the answers, so Developer Next can see whose decision
   it was.

## The file

`.cadenceux/config.json` in the project root, committed with the project. It's CadenceUX's own
file:

- **Never put these choices in `adk.json`.** ADK owns that file and rewrites it.
- Show the file to the Developer before writing it.
- Never overwrite an existing choice without saying what changes.

```json
{
  "version": 1,
  "clients": ["fmp-windows", "fmp-macos", "webviewer"],
  "guidelines": "microsoft",
  "style": "client",
  "styleSource": "docs/brand.md",
  "decidedBy": "Developer name",
  "decided": "2026-11-28",
  "records": {
    "inFile": true,
    "updates": "schema",
    "include": ["brief", "changelog"]
  },
  "notes": "Web viewer app for bookings; staff use Windows laptops."
}
```

| Key | Values |
|---|---|
| `clients` | Any of `fmp-macos`, `fmp-windows`, `go`, `webdirect`, `webviewer`, `data-api`. With `webviewer`, at least one host: `fmp-macos`, `fmp-windows`, `go` or `webdirect` |
| `guidelines` | `apple`, `google` or `microsoft` |
| `style` | `cadenceux`, `client` or `platform` |
| `styleSource` | With `client`: where the brand's colours, type and logo live in the project |
| `records.inFile` | `true` (the default) or `false`: whether each release copies records into the FileMaker file |
| `records.updates` | `schema`, `content` or `both`: how the solution is updated, which decides where the copy goes |
| `records.updatesNote` | With `content` or `both`: how the content arrives (a URL, a bundle, a record) and what loads it |
| `records.include` | `brief` and `changelog` by default; `decisions` if the Developer asks |

A project configured before `records` existed has no such key: ask the question once, the next
time a release is prepared, and add the answer.

## The project's own instructions

Once the config is written, offer to add a short section to the project's agent instructions
(`AGENTS.md`, or `CLAUDE.md` where the project uses that), naming when to load this skill and
`fmp-dev-orchestrator`.

- **Why:** some models rarely load a skill from its description alone. In QA testing on
  2026-11-28, Haiku loaded this skill for 3 of 30 requests it covers, and two rewordings of the
  description didn't change that. Project instructions are read in every session, by every model.
- **With the Developer's yes,** after showing the text. Never without it: it changes a file
  every session reads.
- **Outside any block another tool manages.** ADK keeps its own block between
  `<!-- BEGIN:filemaker-agent-rules ... -->` and `<!-- END:filemaker-agent-rules -->`, and
  rewrites it on `adk update`. Add the section after that block, never inside it.
- **Once.** If the section is there already, leave it.

```markdown
## CadenceUX skills

- Project briefs and user stories, planning, sprint plans, hand-backs, QA testing, user tests,
  reviews, UX reviews, interface style and deploys: load `cadenceux-developer-experience`
  first. This project's clients, design
  guidelines and style are in `.cadenceux/config.json`.
- Which skill or tool handles a FileMaker task, and whether the stack is current: load
  `fmp-dev-orchestrator`.
```

## Reading it later

- **Architect (solution design):** it's an input. The design records which guidelines and style
  it follows.
- **Developer role:** builds to it. A web viewer app takes its colours from the style's tokens,
  and native layouts use a theme named for the style.
- **Tester (QA testing):** tests on every client in `clients`, not only the one the Developer
  builds on.
- **Reviewer:** the UX review (`ux-review.md`) checks against the configured guidelines and
  style, and says which it used.

## What not to do

- Don't default the guidelines to the Developer's own computer.
- Don't ask the questions one at a time across a session.
- Don't treat a missing config as permission to assume. Say it's missing, then ask.
