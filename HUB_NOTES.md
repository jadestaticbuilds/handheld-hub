# Jade Static Handheld — hub notes

## What was built

`index.html` — a single self-contained shelf page for the Jade Static
Handheld line:

- Dark background (#101410) with jade-green accents (#3ecf7f), matching
  the Jade Static brand; Georgia/Verdana system fonts only.
- Header: inline-SVG star badge, "JADE STATIC HANDHELD" title, and the
  line "Original Game Boy Advance games. Play in the browser, or load
  the ROMs in your own emulator."
- Two cartridge cards, each a single large tap target (`<a>` wrapping
  the whole card), one column, phone-width layout (max 520px):
  - **Pocket Posse** — gray cartridge shell with an inline-SVG label
    scene (critter, cactus, star). Blurb: "A tiny GBA monster-catcher.
    Catch critters in Posse Valley." Links to
    https://jadestaticbuilds.github.io/pocket-posse/
  - **Lone Star Legend** — tan cartridge shell with an inline-SVG
    label scene (star badge, mesas, sun, cactus). Blurb: "A tiny GBA
    western adventure. Recover the stolen Star Badge." Links to
    https://jadestaticbuilds.github.io/lone-star-legend/
  - Each card has the game's title on the cartridge label, the blurb
    under the cartridge, and a full-width jade "PLAY IN BROWSER" pill.
- Tap-text-selection disabled on all text (`user-select:none`,
  `-webkit-touch-callout:none`), per the standing build rule.
- No external images, fonts, scripts, or stylesheets — the only URLs
  in the file are the two game links.

## How it was checked

No browser binary is available on this machine, so the check was
programmatic plus a careful read-through of the markup:

- Parsed with Python's `html.parser`: tag balance is clean (no
  mismatches, nothing left unclosed).
- Grep-style assertions all pass: both link URLs exact, both blurbs and
  the tagline verbatim, zero `http://` references, exactly two
  `https://` references (the game links), no `<img>`, `<link>`,
  `@import`, or `url()` anywhere, selection-disable rules present,
  viewport meta present.
- Layout reviewed by hand: single column, card padding and the
  full-width PLAY pill give generous tap targets; the cartridge art is
  pure CSS gradients plus inline SVG, so nothing can fail to load.
