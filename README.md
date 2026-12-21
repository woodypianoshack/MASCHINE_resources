# MASCHINE+ Standalone Shortcuts Cheatsheet

A searchable, single-page cheatsheet of every hardware button combination for the
**Native Instruments MASCHINE+** in standalone mode, organised by task rather than by button.

**View it online:** https://woodypianoshack.github.io/MASCHINE_resources/

Or open `index.html` in any browser. It is one self-contained file (inline CSS and JavaScript,
no external dependencies, works offline).

## What's covered

278 shortcuts taken from the official MASCHINE+ manual (software 1.4.0, May 2022), grouped into:

| Section | Examples |
| --- | --- |
| General & Navigation | Undo / redo, mode pinning, focus, parameter pages, text entry |
| Transport | Play, loop, tap tempo, metronome, Step / Arrange / Perform grids, footswitch |
| Pattern / Scene | Create, double, duplicate, clear and delete Patterns; Clips; Scenes |
| Recording | Count-in, pad modes, scales, Note Repeat, Arp, recording modulation |
| Editing | Quantize, copy / paste, transpose, erase events, Step-mode quick edit, swing |
| Performance | Lock snapshots, Extended Lock, Smart Strip, Perform FX |
| Sampling | Recording, editing, slicing and zone mapping in the Sampler |
| Mixer | Mix mode, level, pan, mute / solo, quick volume and tune |
| Sounds, Groups & Plug-ins | Copy, move, rename, colour and delete; plug-in slot management |
| Browser | Filtering, loading, prehear, favourites, rescan |
| Arranger | Ideas / Song view, Sections, export |
| Settings | Modes, storage, Wi-Fi, Link, MIDI clock, library |

Desktop software and computer-keyboard shortcuts are deliberately left out.

## Docs

- [`docs/maschine-plus-operation-manual.md`](docs/maschine-plus-operation-manual.md): condensed
  day-to-day operation manual for standalone mode (setup, browsing, playing, recording, editing,
  sampling, mixing, arranging, saving, gotchas and a top-shortcuts table).
- [`docs/maschine-front-panel-layout.md`](docs/maschine-front-panel-layout.md): text map of the
  MASCHINE+ top panel: every button, knob, pad and display, where it sits, and its SHIFT label,
  plus a quick "where is it?" index.

## Using it

- **Search**: type in the box at the top (press `/` to jump to it, `Esc` to clear). Every word
  must match, so `shift pad` or `erase group` narrows quickly. Search covers task names,
  button names and notes.
- **Section links**: the bar under the search box jumps to each area.
- **Deep links**: `index.html?q=quantize` opens with a search already applied.
- **Print**: the page has a print stylesheet for a two-column paper copy.
- Light and dark themes follow your system setting.

### Reading the combos

| Notation | Meaning |
| --- | --- |
| `SHIFT + PAD 5` | Hold the first button, then press the second |
| `PATTERN → Button 3` | Press one, then the next |
| `Button 1–8` | The eight buttons above the displays |
| `Knob 1–8` | The eight knobs below the displays |
| `Pad 1–16` | Pads numbered from bottom-left to top-right |
| `§12.2.4` | Section of the official manual the shortcut comes from |

## Hosting on GitHub Pages

The cheatsheet is published with GitHub Pages at
**https://woodypianoshack.github.io/MASCHINE_resources/**, served from `index.html` on the
`main` branch. Changes pushed to `main` appear there after a minute or two.

## Source and disclaimer

All shortcuts are taken from the *MASCHINE+ Manual* (English, 13 May 2022) published by
Native Instruments. Where the manual contradicts itself, the cheatsheet notes it next to the
shortcut. The manual PDF is kept locally in `reference/` and is excluded from the repository
by `.gitignore`. Download it from the Native Instruments website.

This is an unofficial community reference. It is not affiliated with or endorsed by
Native Instruments. MASCHINE is a trademark of Native Instruments GmbH.
