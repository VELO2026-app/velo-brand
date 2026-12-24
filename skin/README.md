# VELO gold -- VELO skin package

The golden look of velo (token generation 2), as data. Values were taken from
velo `frontend/tokens.json` (`deploy-machine` 1b57405e); assets are the files
of `frontend/public/` (icons, `bg/`, `onboarding/`). The font is VELO Marmelad
(since 0.3.0, FE-278).

```
primer-package.yaml          schema: 1, contract: "2.11"
tokens/brand.tokens.json     $extensions["velo-skin"]: displayName, shortName,
                             themeColor, backgroundColor, fonts, supportEmail
tokens/skin.tokens.json      W3C DTCG values at the paths of velo's
                             frontend/tokens.json (velo.*, bare.font-body)
assets/                      logos, mandalas, favicon, PWA icons;
                             assets/bg/, assets/onboarding/, assets/fonts/
LICENSE                      SIL OFL 1.1 of VELO Marmelad (the shipped font)
                             and the scope of that license
```

## Dashboard action label (velo FE-376)

`velo.dashboard.action.fs` = `{velo.fs.20}`: the call and Check-in labels of the two dashboards are 20 px, as on
the golden frames (DSGN-48). velo's core keeps 14. It is the only token of contract 2.8 this package sets.

## Secondary text on the light-blue tint (velo FE-244)

`velo.text.on.tint.secondary` = `#506686` (contract 2.9, since 0.6.10): the filter chips at rest, the muted badge and
the picked time zone row sit on the tint `#e7ebf0`, where `velo.text.secondary` is 3.92:1; this value is 4.89:1 there
(the designer's value of DSGN-37, the owner's decision of 21.12). velo's core sets it to `velo.text.secondary`.

## Menu colors (velo FE-494, FE-495)

`velo.menu.border` = `#aabedc` (the frame and the dividers of the open three-dots menu) and `velo.menu.danger` =
`#cf243d` (the text and icons of the destructive commands), contract 2.10, since 0.6.11; the designer's values for
DSGN-19, the owner's decision of 21.12. velo's core sets them to `velo.border` and `velo.danger.text`.

## Colors of DSGN-19 (velo FE-496 to FE-502)

Contract 2.11, since 0.6.12; the designer's values for DSGN-19, the owner's decision of 22.12. In velo's core each one
equals an existing token.

| Token | Value | Where | Core |
|---|---|---|---|
| `velo.secondary.text.70` | `rgba(76, 101, 137, 0.7)` | secondary text and dates, student profile, check-ins | `velo.text.secondary` |
| `velo.feedback.danger.text` | `#ad3444` | block notice, record-deleted notice | `velo.danger.text` |
| `velo.diary.input.bg` | `rgba(98, 122, 156, 0.15)` | the student's input and search fields | `velo.glass.blue.15` |
| `velo.checkin.done.bg` | `rgba(118, 221, 230, 0.3)` | Done status of a check-in, fill | `velo.glass.teal.30` |
| `velo.checkin.done.text` | `#2f9ea8` | Done status of a check-in, text | `velo.success.text` |
| `velo.practice.checkins.bg` | `rgba(255, 255, 255, 0.01)` | Check-ins button of a practice | `velo.glass.white.01` |
| `velo.friend.badge.bg` | `#feecdb` | "Friend" badge | `velo.glass.peach.40` |

Two text colors are under WCAG AA for small text on white: `velo.secondary.text.70` 3.12:1 and `velo.checkin.done.text`
3.19:1. The owner knows and approved them.

## Font: VELO Marmelad (FE-278)

Marmelad, modified and renamed by VELO (SIL OFL 1.1, no reserved font name;
the notice of the modification is in `LICENSE`). Three faces of a four-face
family (Light stays in `fonts-src/` until the app uses it), each a `woff2`
subset of Latin + Cyrillic with the Ukrainian letters (і ї є ґ), the
apostrophes (U+0027, U+2019, U+02BC), the punctuation and symbols the app text
uses, and the currencies ₽ € ₴ (530 code points; kerning and ligatures kept,
TrueType hinting kept in all three).

| File (`assets/fonts/`) | Face | `weight` | Bytes |
|---|---|---|---|
| `velo-marmelad-regular.woff2` | Regular | 400 (preloaded) | 35 552 |
| `velo-marmelad-medium.woff2` | Medium | 500 | 58 972 |
| `velo-marmelad-bold.woff2` | Bold | 700 (preloaded: the heading face) | 60 860 |

- `bare.font-body` names the family `VELO Marmelad`; `fonts` of the brand record
  lists the three faces. velo writes one `@font-face` per face, so a face
  loads when text of its weight is drawn; velo preloads Regular and the face of
  headings and buttons (Bold).
- `velo.fw.medium` = 500 and `velo.fw.bold` = 700 map the app's emphasis steps
  to the Medium and Bold faces; `velo.fw.heading` = `{velo.fw.bold}` puts
  headings, header titles and buttons on Bold (owner, 26.11; the velo core
  keeps them on its medium step, so Goodo (variable Manrope) is unchanged).
- Hinting: Regular carries the TrueType instructions it was built with (the
  same as in 0.2.0 and before); Medium and Bold had none in the sources, so
  `tools/autohint-missing.py` runs ttfautohint on them before the subset. A
  renderer that applies hinting (Chromium on Linux, DirectWrite on Windows)
  then sets all three faces alike, and Regular text sets as it did before.
- The `woff2` files are built, not edited: `tools/subset-fonts.sh` reads the TTF
  files of `fonts-src/` (the SFD files there are the editable source) and
  writes `assets/fonts/`. The metadata of the sources (Bold style bits, the
  VELO copyright line) is set by `tools/patch-font-metadata.py`. `validate-skin`
  allows no other file in the package, so the sources live next to `skin/`, not
  inside it.

## Open (owner / designer decisions)

- **Contrast (DSGN-37, since 0.6.9).** The text colors hold WCAG AA (4.5:1) on
  their surfaces with the designer's values of 15.12 (Linear DSGN-37), approved
  by the owner on 21.12. `velo.text.secondary` and `velo.text.muted` are 88% of
  the text hue (`rgba(76, 101, 137, 0.88)`, 4.54:1 on the white card), so the
  brand record no longer declares `contrastExceptions`. Three white labels stay
  under 4.5:1 by the owner's decision of 21.12: on the danger fill `velo.error`
  `#e36374` (3.33:1) and on the success fill `velo.success` `#48c3cd` (2.11:1);
  velo's accessibility check lists them as decisions, not debts. The secondary
  text on the light-blue tint has its own token since 0.6.10 (above).
- **Motion tokens** (`--velo-dur-*` except `dur.pulse`, and `--velo-shift-page`)
  are not carried: they are product motion, not brand, and the core's values
  are the golden ones. Since velo FE-230 a skin may set them; the product's
  reduced-motion rule still wins.
- The maskable icon's 80% safe zone is a manual check (as for any skin).

## Check

From velo's `frontend/`: `node scripts/validate-skin.mjs <this dir>`, then
`pnpm skin <this dir> && pnpm build`. To prove "same as golden": build with and
without the package and run `sh e2e/visual/run.sh <dist-without> <dist-with>`.
