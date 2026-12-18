# MASCHINE+ front panel layout (text version)

Our own text description of the MASCHINE+ top panel, written from the top-panel overview
diagram in the official manual (§5.1 "Top Panel Overview", manual pages 21–28). The diagram
image itself is Native Instruments' material and is kept locally only (in the ignored
`reference/` folder), not in this repository. Use this guide to find where a control
physically sits. Orientation: the unit is viewed from above, with the
displays at the top (furthest from the player) and the pads at the bottom right.

Labels: the **bold** word is the button's main function (printed in white, upper line). The
second, lighter line is its **SHIFT function** (hold SHIFT, then press the button). Text in
`[brackets]` is the function in Step mode (Quick Edit buttons only).

## Overall map

```
+---------------------------------------------------------------------------------+
| [1] CONTROL SECTION                                                             |
|  +-----------+-----------+   [B1][B2][B3][B4]   [B5][B6][B7][B8]   (Buttons 1–8) |
|  | CHANNEL   | PLUG-IN   |   +-----------------+ +-----------------+            |
|  | IDEAS     | MIXER     |   |  LEFT DISPLAY   | |  RIGHT DISPLAY  |            |
|  | BROWSER   | SAMPLING  |   |                 | |                 |            |
|  | ◀ page    | page ▶    |   +-----------------+ +-----------------+            |
|  | FILE/PWR  | SETTINGS  |                                                      |
|  | AUTO      | MACRO     |   (K1)(K2)(K3)(K4)   (K5)(K6)(K7)(K8)   (Knobs 1–8)  |
|  +-----------+-----------+                                                      |
|  MASCHINE+ logo                                                                 |
+---------------------------------+-----------------------------------------------+
| [2] EDIT        VOLUME | NOTE    | [6] PAD SECTION                              |
|   (4-D encoder) SWING  | REPEAT  |  FIXED VEL  PAD MODE  KEYBOARD  CHORDS  STEP  |
|                 TEMPO  | LOCK    |  SCENE     [13]  [14]  [15]  [16]            |
| [3] PERFORMANCE                  |  PATTERN                                     |
|   PITCH  MOD  PERFORM  NOTES     |  EVENTS    [ 9]  [10]  [11]  [12]            |
|   ......LED bar......            |  VARIATION                                   |
|   [========SMART STRIP========]  |  DUPLICATE [ 5]  [ 6]  [ 7]  [ 8]            |
| [4] GROUPS   A   B   C   D       |  SELECT                                      |
|              E   F   G   H       |  SOLO      [ 1]  [ 2]  [ 3]  [ 4]            |
| [5] TRANSPORT                    |  MUTE                                        |
|   RESTART ERASE  TAP   FOLLOW    |                                              |
|   PLAY    REC    STOP  SHIFT     |                                              |
+---------------------------------+-----------------------------------------------+
```

The unit is split into a **top strip** (section 1, full width) and a **bottom half**, which is
divided into a **left column** (sections 2–5, top to bottom) and the **pad area on the right**
(section 6). The diagram numbers 1–6 match the manual's section numbering (§5.1.1–5.1.6).

---

## Section 1: Control section (top strip, full width) — manual §5.1.1

### 1a. Mode button block (top-left corner)
Twelve buttons in **two columns × six rows**, to the left of the displays.

| Row (top→bottom) | Left column | Right column |
| --- | --- | --- |
| 1 | **CHANNEL** / SHIFT: MIDI | **PLUG-IN** / SHIFT: Instance |
| 2 | **IDEAS** / SHIFT: Song | **MIXER** (no SHIFT label) |
| 3 | **BROWSER** / SHIFT: +Plug-In | **SAMPLING** (no SHIFT label) |
| 4 | **◀** Page left | **▶** Page right |
| 5 | **FILE** / SHIFT: Save (also the **power button**, green power icon on it) | **SETTINGS** |
| 6 | **AUTO** | **MACRO** / SHIFT: Set |

- Power: press FILE to switch on; press and hold to shut down. Green = standalone, orange =
  controller mode, flashing red = standby.
- Just below this block sits the **MASCHINE+ logo**.

### 1b. Buttons 1–8 (top edge, above the displays)
Eight flat, light-grey rectangular buttons in a single row across the top, right of the mode
block. Numbered **1–8 left to right**: Buttons 1–4 sit above the left display, 5–8 above the
right display. Their function changes with the mode and is shown on the display just below each.

### 1c. Displays (centre-top)
Two colour screens side by side, **left display** and **right display**, filling the area right
of the mode block.

### 1d. Knobs 1–8 (below the displays)
Eight round endless knobs in a row directly under the displays, aligned with Buttons 1–8.
Numbered **1–8 left to right**: Knobs 1–4 under the left display, 5–8 under the right. Each
controls the parameter shown on the display above it. They are touch-sensitive and sit level
with the MASCHINE+ logo.

---

## Section 2: Edit section (left column, top) — manual §5.1.2

Directly under the MASCHINE+ logo, at the left.

- **4-D encoder**: the big round knob on the far left. Turn, push, and tilt up/down/left/right.
  Four small LEDs around it show which directions are available. SHIFT + turn scrolls the Song.
- **Quick Edit buttons**: a vertical column of three buttons immediately right of the encoder:
  1. **VOLUME** `[Velocity]` (top)
  2. **SWING** `[Position]` (middle)
  3. **TEMPO** `[Tune]` (bottom)

---

## Section 3: Performance section (left column, under/right of the Edit section) — manual §5.1.3

The red outline in the diagram is L-shaped: it includes the two buttons to the right of the
Quick Edit buttons, plus the Smart Strip area below.

- Right of VOLUME/SWING/TEMPO, a column of two buttons (the furthest-right controls of the left
  column, level with the encoder):
  - **NOTE REPEAT** / SHIFT: Arp (top, a taller button, level with VOLUME and SWING)
  - **LOCK** / SHIFT: Ext Lock (bottom, level with TEMPO)
- **Strip Mode buttons**: a row of four buttons below the encoder, left to right:
  **PITCH**, **MOD**, **PERFORM** / SHIFT: FX Select, **NOTES**.
- **LED bar**: a row of small dots under those four buttons (shows the strip value / playhead).
- **Smart Strip**: the long horizontal touch strip under the LED bar, spanning the width of the
  left column.

---

## Section 4: Group section (left column, middle) — manual §5.1.4

Eight square Group buttons in **two rows of four**, below the Smart Strip:

```
A  B  C  D     (top row)
E  F  G  H     (bottom row)
```

SHIFT + Group button switches Group banks. Hold MUTE or SOLO + Group button to mute/solo a Group.

---

## Section 5: Transport section (left column, bottom-left corner) — manual §5.1.5

Eight buttons in **two rows of four**, at the bottom-left of the unit:

| Position | 1 (left) | 2 | 3 | 4 (right) |
| --- | --- | --- | --- | --- |
| Top row | **RESTART** / SHIFT: Loop | **ERASE** / SHIFT: Replace | **TAP** / SHIFT: Metro | **FOLLOW** / SHIFT: Grid |
| Bottom row | **PLAY** (green ▶ label) | **REC** / SHIFT: Count-In (red ● label) | **STOP** (■ label) | **SHIFT** (white-boxed label) |

- **SHIFT is the bottom-right button of the transport block**, directly under FOLLOW. It is the
  closest button to the player at the lower-left of the pads.
- PLAY is the bottom-left corner button of the whole unit.

---

## Section 6: Pad section (right half of the bottom area) — manual §5.1.6

### 6a. Pad Input Mode buttons (row across the top of the pad area)
Five buttons in a row, left to right:
**FIXED VEL** / SHIFT: 16 Vel, **PAD MODE**, **KEYBOARD**, **CHORDS**, **STEP**.
FIXED VEL sits above the mode column; PAD MODE, KEYBOARD, CHORDS and STEP sit above pad columns
1–4 respectively.

### 6b. Mode button column (left edge of the pad area)
Eight buttons in a vertical column, directly left of the pads, top to bottom:

| # (top→bottom) | Button | SHIFT label |
| --- | --- | --- |
| 1 | **SCENE** | Section |
| 2 | **PATTERN** | Clip |
| 3 | **EVENTS** | — |
| 4 | **VARIATION** | — |
| 5 | **DUPLICATE** | Double |
| 6 | **SELECT** | — |
| 7 | **SOLO** | — |
| 8 | **MUTE** | Choke |

Each pad row lines up with two of these buttons (top pad row: SCENE/PATTERN; next: EVENTS/
VARIATION; next: DUPLICATE/SELECT; bottom row: SOLO/MUTE).

### 6c. The 16 pads (4 × 4 grid, bottom-right)
Numbered **from bottom-left (1) to top-right (16)**, left to right within each row. The label
printed on each pad is its **SHIFT + pad** shortcut:

```
Top row:     13 Semitone -   14 Semitone +   15 Octave -     16 Octave +
Row 3:        9 Clear        10 Clear Auto   11 Copy         12 Paste
Row 2:        5 Quantize      6 Quantize 50%  7 Nudge <       8 Nudge >
Bottom row:   1 Undo          2 Redo          3 Step Undo     4 Step Redo
```

So, for example, SHIFT + Pad 1 = Undo (bottom-left pad), SHIFT + Pad 11 = Copy (third row up,
third from left).

---

## Quick "where is it?" index

| Control | Where |
| --- | --- |
| SHIFT | Bottom-left area, bottom-right button of the transport block (under FOLLOW) |
| PLAY / REC / STOP | Bottom row of the transport block, bottom-left corner of the unit |
| 4-D encoder | Big knob, left side, just under the MASCHINE+ logo |
| Knobs 1–8 | Row under the two displays |
| Buttons 1–8 | Row above the two displays |
| Page ◀ ▶ | Mode block (top-left), row 4 |
| FILE / power | Mode block, row 5 left |
| SETTINGS | Mode block, row 5 right |
| BROWSER | Mode block, row 3 left |
| MIXER | Mode block, row 2 right |
| SAMPLING | Mode block, row 3 right |
| IDEAS | Mode block, row 2 left |
| Group buttons A–H | Left column, 2×4 block between the Smart Strip and transport |
| Smart Strip | Left column, long touch strip under PITCH/MOD/PERFORM/NOTES |
| NOTE REPEAT / LOCK | Right of the VOLUME/SWING/TEMPO column |
| Pad mode buttons | Row above the pads (FIXED VEL … STEP) |
| SCENE … MUTE | Column immediately left of the pads |
| Pads | 4×4 grid, bottom-right; pad 1 bottom-left, pad 16 top-right |

Not shown in this diagram: rear-panel connections (audio, MIDI, USB, SD card, footswitch,
headphones). See the manual, §5.2 onward.
