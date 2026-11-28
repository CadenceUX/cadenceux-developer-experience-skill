# Interface style: CadenceUX, the client's brand, or the platform's

The project config (`project-config.md`) names the style: `cadenceux`, `client` or `platform`.
The design guidelines decide how the interface behaves; the style decides how it looks. Apply one
style throughout, from tokens, never from one-off colour values.

## Contents
- CadenceUX
- Contrast: what each colour can carry
- Applying it in a web viewer app
- Applying it to native layouts
- The client's own brand
- The platform default

## CadenceUX

The CadenceUX look, as used in the CadenceUX talks and decks. The maintained home of these values
is `cadenceux-keynote`'s `references/deck-design.md`: change them there first, then here.

| Token | Value | Use |
|---|---|---|
| Charcoal | #232323 | Headers, the app bar, dark surfaces |
| Text | #1F1E1D | Body text and headings on light surfaces |
| Grey text | #4A4744 | Secondary text, captions |
| Accent red | #C41E1E | The one accent: links, the current tab, a rule under headings, focus |
| Dark red | #921A1A | Filled buttons and badges, with white text |
| Medium grey | #8C8A88 | Lines, borders, inactive icons; balances the red |
| Light grey | #D6D4D2 | Dividers, quiet backgrounds |
| Wordmark | "cadence" grey (#7B7B7B on white, #A0A0A0 on charcoal), "ux" red (#FF0000) | The logo only |

- **Type:** Avenir (Avenir Next on current Macs), standing in for Brandon on the CadenceUX site.
  Light for large headings, Book or Regular for body, Medium for emphasis; Menlo for code. On the
  web use the stack `"Avenir Next", Avenir, "Segoe UI", system-ui, sans-serif`, so Windows
  clients get Segoe UI rather than a fallback serif.
- **Case:** lower case for navigation and content headings, as in the CadenceUX decks.
  Sentence case for buttons, labels and body text. Record this as the project's rule, so nobody
  "fixes" it later. Where the configured guidelines ask for title case (Apple's menus and
  buttons on macOS), the guidelines win for those controls.
- **Accent with restraint:** red marks one thing per view. Use dark red for filled controls,
  because it carries white text better (below).
- **Dark mode:** charcoal surfaces, text #F2F1F0, secondary text #D6D4D2, lines #4A4744, and red
  only as a fill or a large mark, because accent red text on charcoal fails contrast.

## Contrast: what each colour can carry

WCAG 2 contrast ratios, calculated from the values above. Body text needs 4.5:1; large text
(18 pt, or 14 pt bold) and controls need 3:1.

| Colour | On white | On charcoal | So |
|---|---|---|---|
| Text #1F1E1D | 16.6 | 1.1 | Body text on light surfaces |
| Grey text #4A4744 | 9.2 | 1.7 | Secondary text on light surfaces |
| Accent red #C41E1E | 5.9 | 2.7 | Text on white, yes; text on charcoal, no |
| Dark red #921A1A | 8.8 | 1.8 | Fills with white text (8.8) |
| Medium grey #8C8A88 | 3.4 | 4.6 | Large text and lines on white only; small text on charcoal |
| Logo red #FF0000 | 4.0 | 3.9 | The logo and large marks, never body text |
| Light grey #D6D4D2 | 1.5 | 10.6 | Decoration on white; text on charcoal |

Re-check any new pairing before using it; don't assume.

## Applying it in a web viewer app

Define the tokens once, as CSS variables on `:root`, with a dark-mode set. Components read the
variables, never hex values. In an ADK app, map them into the Tailwind theme and the shadcn
variables.

```css
:root {
  --bg: #ffffff; --surface: #f7f6f5; --bar: #232323;
  --ink: #1f1e1d; --ink-2: #4a4744; --line: #d6d4d2; --muted: #8c8a88;
  --accent: #c41e1e; --accent-fill: #921a1a; --on-accent: #ffffff;
  --font: "Avenir Next", Avenir, "Segoe UI", system-ui, sans-serif;
}
@media (prefers-color-scheme: dark) {
  :root { --bg: #232323; --surface: #2c2b2a; --ink: #f2f1f0; --ink-2: #d6d4d2;
          --line: #4a4744; --muted: #8c8a88; }
}
```

Check it on every client in the config. FileMaker on Windows draws a web viewer with a
different engine, and fonts differ there.

## Applying it to native layouts

- **One custom theme,** named for the style ("CadenceUX"), set as the file's default theme, with
  its colours set from the table.
- **Named styles for repeats:** heading, secondary text, accent button.
- **Change it once:** a layout object with local formatting is a style that can't be changed in
  one place. Clear it.
- **Fonts on Windows:** FileMaker substitutes a missing font, so check Avenir's fallback on a
  Windows client, or pick a font both platforms have for native layouts.

## The client's own brand

- **Ask where the brand lives,** and record it in `styleSource`: a brand guide, a tokens file or
  the client's site.
- **Build the same token table and contrast check for the brand.** A brand colour that fails
  contrast becomes a fill or a large mark, not text.
- **Never mix in CadenceUX tokens.** CadenceUX's name and colours stay off a client's product,
  unless the Developer says otherwise.

## The platform default

- Use the configured guidelines' own look: system colours and fonts in a web viewer app, and
  FileMaker's built-in themes for native layouts.
- Keep the token discipline anyway, so a later change of style is one change.
