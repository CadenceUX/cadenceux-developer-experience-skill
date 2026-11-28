# UX review: more than the interface

A UX review that checks colours, spacing and controls misses what users trip over most: a screen
doing the wrong job, a setup step nobody is told about, a choice that can be set in a way that
makes no sense. Review in this order: where things live, how people get set up, the work itself,
and only then the interface.

## Contents
- Before you start
- 1. Information architecture: what each screen is for
- 2. Setup and onboarding
- 3. The workflow
- 4. Usability heuristics
- 5. The configured guidelines
- 6. FileMaker-specific checks
- 7. Style
- Recording the review
- Guidelines and copyright

## Before you start

- **Read the project config.** Read `.cadenceux/config.json`, or run the config call
  (`project-config.md`) when it's missing. Never assume a platform: most FileMaker projects end
  up running on Windows clients.
- **Ask first.** For a system you didn't just build, ask the questions in
  `reviewing-systems.md` before reading anything: why, what must not break, what done looks
  like, and whether this is a copy.
- **Look at the real thing.** Review the screens as users see them, on each client in the config,
  not only the code.

## 1. Information architecture: what each screen is for

Give every screen one job, and name it: **status** (how things stand, what needs me),
**setup** (configure once, revisit rarely) or **work** (the task people came to do).

- **Status screens show the state and the next action, not checklists.** A dashboard that holds a
  setup checklist spends its best space on something done once. Move setup to a setup or
  settings area. Leave the dashboard at most one line naming the next setup step, with a link,
  shown only while a step is waiting.
- **Setup lives together.** Configuring the app, the client Mac and each record's options belong
  where people expect to configure things: Settings, Admin or a Setup page, and the record's own
  panel for per-record choices.
- **Names agree.** A tab, its page heading and the help that mentions it use the same word.
- **Nothing reachable only by knowing it's there.** A fallback layout or a hidden page is fine,
  but say where it is.

## 2. Setup and onboarding

- **Every capability has a setup path.** List the app's features and check each one appears in
  the setup steps. The example that prompted this guide: a scanner's setup checklist covered the
  Mac, the servers, scanning and acting on results, but not the Sweep feature, which needed its
  own per-server choices.
- **First run.** Walk the app from empty: what does someone see with no records, no settings,
  no login? Each empty state should say what to do, with the button to do it.
- **Order.** Setup steps run in the order the work needs them. The first step not done is the
  one to do now.
- **Done means done.** A step's done state reflects reality (a recent Sweep, a server with a
  login), not a tick someone pressed.

## 3. The workflow

- **Count the steps** for the common tasks, and question each one.
- **Choices match the states the product needs.** List every state first, then design the
  control:
  - Two tick boxes give four combinations. Name each one, and say which has no use.
  - Offer one choice of exactly the useful states: radio buttons or a menu. The stored fields can
    stay the same underneath, so nothing else has to change.
  - A single tick box only when exactly two states are needed.
  - The data shows which states are used today, not which the product needs. Never cut a state
    because no record uses it yet, when the product will need it (a server reachable only from
    its own network, a buyer's setup that isn't yours).
- **Positive wording.** A setting stored as an exclusion still reads as an inclusion on screen
  ("Include it in the Sweep", not "Leave it out of the Sweep"). Negative wording gets unticked
  by mistake.
- **Destructive actions** say what goes and what stays, can't be done by accident, and are
  undoable where possible.
- **Feedback.** Every action shows that it happened. Long work shows progress, and can be
  stopped.

## 4. Usability heuristics

Check the work against Jakob Nielsen's ten usability heuristics (nngroup.com, "10 Usability
Heuristics for User Interface Design"), in brief:

1. Show what's happening, promptly.
2. Speak the users' language, not the system's.
3. Let people undo and leave.
4. Keep to one way of doing a thing, and to the platform's conventions.
5. Prevent errors before they happen.
6. Show options, rather than making people remember them.
7. Give experts shortcuts, without getting in novices' way.
8. Keep each screen to what it needs.
9. Write errors that say what went wrong and what to do.
10. Give help in context, when it's needed.

These are paraphrased; read the source for the detail.

## 5. The configured guidelines

Apply the guidelines `.cadenceux/config.json` names, and say which in the review. Guideline
details change between releases: check the live page before citing one, and paraphrase it.

| `guidelines` | Source | Examples of what differs (check the live page) |
|---|---|---|
| `apple` | developer.apple.com/design/human-interface-guidelines. For reviews in depth, the third-party `apple-design` skill (below) | Title-style capitalisation for menus and buttons on macOS; the default button on the right; settings in their own window, from the app menu |
| `google` | m3.material.io | Sentence case for buttons and labels; a dialog's confirming action at the end of its button row |
| `microsoft` | learn.microsoft.com/windows/apps/design and fluent2.microsoft.design | Sentence case throughout; a dialog's primary button first in its row |

- **Cross-platform checks.** A web viewer app inside FileMaker looks the same on every client,
  but keyboard shortcuts, fonts and the window around it differ. Check each client in the
  config.
- **Native layouts.** FileMaker layouts follow FileMaker's own controls. Apply the guidelines
  to wording, order and layout, not to controls FileMaker draws itself.

## 6. FileMaker-specific checks

- **Native or web viewer.** Is each screen in the right one (`native-webviewer-hybrid.md`)?
  Does the hybrid hand over cleanly between them?
- **Card windows and dialogs.** Does each close with Escape, and does each say what Cancel
  leaves behind?
- **Script triggers.** Does anything happen that the user didn't ask for (a layout change, a
  commit, a dialog on record exit)?
- **Clients.** Do FileMaker Go and WebDirect each support every step they're offered? Are touch
  targets big enough?
- **Field behaviour.** Do fields save on exit, and is that clear? Is the tab order the reading
  order? Are values from a value list chosen, not typed?
- **Hidden layouts.** Are the layouts people shouldn't reach hidden from the Layouts menu, with a
  way back to the app?

## 7. Style

Check the interface against the configured style (`interface-style.md`):

- Colours come from the tokens, not one-off values.
- Text meets contrast: 4.5:1 for body text, 3:1 for large text and controls.
- Headings and navigation follow the style's case rule.
- Dark mode works.

## Recording the review

- **Write it to `docs/review-notes.md`**, newest first, with the four hats: Facts (what was
  looked at, and how), Caution (what goes wrong, worst first), Ideas and Value (the options,
  with a recommendation), Feelings (what people would notice and have to unlearn).
- **Each finding is a decision for the Developer,** with the options and a recommended one.
  Don't change the app during a review.
- **Say what wasn't covered:** a client not checked, or a screen not reached.

## Guidelines and copyright

Apple's, Google's and Microsoft's guidelines are their authors' copyright. Never copy their text
into a CadenceUX skill, which is published under CC BY 4.0, and never offer a copy in a project
either, private or offline: project folders get committed, shared and handed over. Link to the
pages, and paraphrase. For reading Apple's guidelines offline, the way is the third-party skill
below, installed separately, never a copy made by us.

For Apple's guidelines in depth, the third-party `apple-design` skill
(`github.com/dickwu/apple-design-skill`, MIT) holds Apple's pages and cites them by file and
heading:

- Install it separately, pinned to a reviewed commit.
- Scan it before installing (`cadenceux-github`).
- Treat its pages as Apple's text: read them, never copy them.
- It covers native and cross-platform apps, not FileMaker. Pair it with this guide.
