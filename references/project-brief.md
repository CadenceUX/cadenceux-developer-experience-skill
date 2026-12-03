# The project brief: user stories before building

Every project starts with a project brief: why the work is wanted, who it's for, and what it
should do, as user stories the client has confirmed. It's the Analyst's record, and it does the
job a creative brief does in graphic design: it's agreed before anyone designs, so the work is
judged against what was asked for, not against what the Developer or the Agent made up along the
way.

An Agent makes building as you go cheap and fast, which makes the brief matter more, not less.
Without one, every sprint answers the last request, and nobody can say later why a feature
exists or whether the project is done.

## Contents
- When it's needed
- What it holds
- User stories
- Drafting it
- Keeping it current
- Several work streams
- A brief for a project already under way
- The template

## When it's needed

| Size (`stage-gates.md`) | Brief |
|---|---|
| **One-off change** | None of its own. If the project has a brief, say in a line which story the change serves, or that it serves none |
| **Multi-step work** | A user story in the project's brief. If no story covers the work, the Analyst adds one, and the client confirms it, before sprint planning |
| **A project** | The whole brief, confirmed before sprint planning starts |

No brief, and the work is bigger than a one-off change: the work starts at needs analysis. Say
so ("This starts at needs analysis: there's no brief yet. I'll draft one from your email for the
client to confirm."), and don't design schema, layouts or scripts until it's confirmed. A
throwaway sketch to help the client decide is fine, on a copy, labelled as a sketch.

## What it holds

| Part | What it answers | From design's creative brief |
|---|---|---|
| **Background** | What's happening now, and why the work is wanted now | Background |
| **Who it's for** | The people who'll use it, what they do today, and what they need from it | Audience |
| **The goal** | The one outcome that says the project worked | Objective |
| **User stories** | What it should do, story by story, each with its acceptance tests | Deliverables |
| **Out of scope** | What it won't do, so nobody assumes it will | (scope) |
| **Constraints** | Clients, FileMaker versions, deadlines, budget, data and privacy limits, the project's design guidelines and style | Mandatories |
| **How success is measured** | What will be different, in numbers where possible ("phone calls about appointments halve") | Measures |
| **Who approves** | Who confirms the brief and each change to it, and who says yes to deploy | Sign-off |

## User stories

One story per thing someone needs to do, in their words:

> As a **front desk nurse**, I want to **see today's appointments by vet**, so that **I can tell
> a caller who's free without putting them on hold**.

- **As a…** a real role, never "the user" or "the system".
- **I want…** what they want to do, not how the screen does it. No field, layout or script names.
- **So that…** why. A story with no "so that" isn't understood yet: ask.
- **Acceptance tests:** two to five plain checks that say when the story is done ("A caller asks
  for Dr Lee at 3 pm; the nurse sees whether she's free in one screen"). They become the sprint
  plan's tests of done, the Tester's QA cases, and the users' test (`user-testing.md`).
- **An ID** (S1, S2…), so the sprint plan, the changelog and the decision records can name the
  story they serve.

**Every piece of work in a sprint plan names its story.** Work with no story is either a new need
(back to the Analyst: add a story, and the client confirms it) or work nobody asked for (leave it
out, or ask). Housekeeping with no user (a backup schedule, a linter rule, a refactor) names the
story or constraint it protects, or says "maintenance".

## Drafting it

- **The Agent drafts, the Developer and the client confirm.** Draft from what's in hand: the
  client's email, meeting notes, the existing file. Mark every gap ("Not known: how many vets
  work at once"), never fill it with a guess presented as fact.
- **Ask the Analyst's questions** (`stage-gates.md`): who uses this and what they do today, the
  problem, how we'll know it's solved, what's out of scope. All at once, in one message.
- **Status: Needs approval** until the client and the Developer confirm it, then **Approved by**
  whom, and when. The Agent never marks it approved itself (`project-records.md`).
- **The review is in words, story by story** (`reviews.md`): every story, and every section, gets
  the reviewer's own answer. Save the review as its own record.
- **Write it for whoever will read it.** A brief that ships inside the solution, or goes to
  buyers, names no customer, server or person outside the team. Customer specifics go in a
  private brief of their own (see "Several work streams").

## Keeping it current

- **A change to the brief is the Analyst's.** A new story, a changed one, or one dropped: date it,
  say why, and get it confirmed again. Keep dropped stories, struck through with the reason, so
  Developer Next can see what was decided against.
- **Each sprint starts by asking whether the need still holds** (the Analyst's Facts hat).
- **The changelog names the stories each release serves,** so a feature can be traced back to
  why it was wanted.

## Several work streams

One piece of work can carry more than one stream, each with its own reader and its own records.
For example: building a skill, building the solution with it, and running the solution on a
customer's servers.

- **Each stream gets its own brief and its own records,** in the place its readers can reach:
  the skill's repo, the solution's project, a private operations folder.
- **Say which stream each request belongs to,** and file what it changes there.
- **Keep private matters in the private stream.** Customer names, their servers and their
  incidents don't go in a brief that ships.

## A brief for a project already under way

A project built without one gets a brief written after the fact, before its next multi-step
work:

- **Reconstruct it** from the changelog, the decision records, the sprint log and the file
  itself. Mark it "Reconstructed on [date] from [sources]" at the top.
- **Mark every story that was inferred,** and ask the Developer to confirm, correct or drop it.
  A reconstructed brief records what was built; only the client's confirmation says it's what
  was wanted.

## The template

`docs/project-brief.md`. An older project may have `docs/needs-brief.md`: read it as the brief,
and offer to move it.

```markdown
# Project brief: [project]

**Status:** Needs approval (drafted [date] by the Agent from [sources])

## Background
## Who it's for
## The goal
## User stories
### S1: [short name]
As a [role], I want [what], so that [why].
**Acceptance tests:**
- [plain check]
## Out of scope
## Constraints
## How success is measured
## Who approves
## Changes
- [date]: [what changed and why]. Confirmed by [who].
```
