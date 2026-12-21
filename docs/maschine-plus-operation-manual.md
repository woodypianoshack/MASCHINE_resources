# MASCHINE+ condensed operation manual (standalone mode)

Our own day-to-day summary of the MASCHINE+ manual (software 1.4.0): essentials only, no
desktop-software material. For button positions see
[`maschine-front-panel-layout.md`](maschine-front-panel-layout.md); for a searchable list of every
combo see the [shortcut cheatsheet](https://woodypianoshack.github.io/MASCHINE_resources/).

**Notation**

| Written | Meaning |
| --- | --- |
| `SHIFT + PAD 5` | Hold the first, press the second |
| `PATTERN → Button 3` | Press one, then the other |
| Button 1–8 | The buttons above the displays (1–4 left, 5–8 right) |
| Knob 1–8 | The knobs below the displays |
| Pad 1–16 | Pad 1 bottom-left, Pad 16 top-right |
| CAPS | A button as printed on the hardware; the word in brackets is its SHIFT label, e.g. FOLLOW (Grid) |

## Contents

1. [Quick orientation](#1-quick-orientation)
2. [Power, storage and settings](#2-power-storage-and-settings)
3. [Project structure](#3-project-structure)
4. [Browser and loading](#4-browser-and-loading)
5. [Playing](#5-playing)
6. [Recording and sequencing](#6-recording-and-sequencing)
7. [Editing Patterns and events](#7-editing-patterns-and-events)
8. [Sounds, Groups, plug-ins and effects](#8-sounds-groups-plug-ins-and-effects)
9. [Sampling](#9-sampling)
10. [Mixing](#10-mixing)
11. [Arranging and performing](#11-arranging-and-performing)
12. [Saving and exporting](#12-saving-and-exporting)
13. [Troubleshooting and gotchas](#13-troubleshooting-and-gotchas)
14. [Top shortcuts](#14-top-shortcuts)

---

## 1. Quick orientation

### Panel areas

| Area | What's there |
| --- | --- |
| Control (top) | Mode buttons (CHANNEL, PLUG-IN, IDEAS, MIXER, BROWSER, SAMPLING, ◀ ▶ page, FILE, SETTINGS, AUTO, MACRO), Buttons 1–8, two displays, Knobs 1–8 |
| Edit | 4-D encoder; VOLUME, SWING, TEMPO (Quick Edit) |
| Performance | NOTE REPEAT (Arp), LOCK (Ext Lock), PITCH, MOD, PERFORM (FX Select), NOTES, Smart Strip |
| Groups | A–H |
| Transport | RESTART (Loop), ERASE (Replace), TAP (Metro), FOLLOW (Grid), PLAY, REC (Count-In), STOP, SHIFT |
| Pads | Pad mode row (FIXED VEL, PAD MODE, KEYBOARD, CHORDS, STEP), mode column (SCENE, PATTERN, EVENTS, VARIATION, DUPLICATE, SELECT, SOLO, MUTE), 16 pads |

### Displays, buttons, knobs

- Buttons 1–8 change function per mode; the label is shown on the display under each.
- Knobs 1–8 edit the parameter shown above them. They are touch-sensitive (touching one shows
  its list or overlay). Hold SHIFT while turning for fine steps.
- ◀ ▶ page buttons step through parameter pages. A half-lit page button means another page exists.
- Many pages show extra options while SHIFT is held (SHIFT labels appear on the display).

### 4-D encoder

- Turn: scroll lists, change the highlighted value.
- Tilt up/down/left/right: move between fields (the LEDs around it show which directions work).
- Push: confirm or load.
- With VOLUME, SWING or TEMPO lit, it adjusts that value (see 5.6).
- SHIFT + turn: scrub through the Song.

### Modes and pinning

- Default is **Control mode** (CHANNEL or PLUG-IN): pads play Sounds, knobs edit parameters.
- The mode column left of the pads, plus NOTE REPEAT and AUTO, are **momentary**: hold the button
  to stay in the mode.
- **Pin** a momentary mode: hold its button + Button 1. Press the mode button (or Button 1) again
  to unpin. Once pinned, a mode stays pinned next time you use it.
- AUTO pins with SHIFT + AUTO instead, and unpins itself when you leave.
- Grid (SHIFT + FOLLOW) and Navigate (SHIFT + VARIATION) are pinned by default.

### Focus vs selection

- **Focus** = what the displays show (one Group and one Sound at a time).
- **Selection** = what your edits affect (can be several Sounds or several Groups, never both).
- Focus a Group: press A–H (SHIFT + A–H first to change Group bank).
- Focus a Sound: press its pad (Pad mode), or SELECT + pad to focus without playing it.
- In CHANNEL or PLUG-IN: Button 1 MASTER, Button 2 GROUP, Button 3 SOUND switch the level shown.

### SHIFT + pad layer (printed on the pads)

| | | | |
| --- | --- | --- | --- |
| 13 Semitone − | 14 Semitone + | 15 Octave − | 16 Octave + |
| 9 Clear | 10 Clear Auto | 11 Copy | 12 Paste |
| 5 Quantize | 6 Quantize 50% | 7 Nudge ◀ | 8 Nudge ▶ |
| 1 Undo | 2 Redo | 3 Step Undo | 4 Step Redo |

Manual inconsistency: §6.3 gives undo/redo as SHIFT + PAD 3/4 (Step Undo/Redo); other chapters
use SHIFT + PAD 1/2. Both are printed on the hardware.

### Text entry

Turn the encoder to pick a character, tilt up/down to change row, push to enter it.
Button 5 SPACE, Button 6 BACKSPACE, Button 7 CANCEL, Button 8 ENTER.

---

## 2. Power, storage and settings

### Power and modes

- **On:** press FILE (the power button). **Off:** hold FILE.
- FILE LED: green = standalone, orange = controller mode, flashing red = standby.
- Use the supplied power supply in standalone (twist to lock; twist and pull to remove).
- Controller mode: SETTINGS → System → Button 4 (CONTROLLER). Back to standalone: same page,
  Button 4 (STANDALONE). From off with USB and PSU connected, SHIFT + FILE boots into controller
  mode.

### Rear panel

| Socket / knob | Notes |
| --- | --- |
| LINE OUT L/R + LINE OUT VOLUME | Main outputs, 1/4" balanced TRS |
| PHONES + PHONES VOLUME | Separate stereo out, carries the Cue bus by default |
| LINE IN 1/2 | Balanced line inputs (mono source → IN 1) |
| MIC IN + MIC IN GAIN | Dynamic mics only. Plugging in a mic **disables LINE IN 1/2** |
| MIDI IN / OUT | 5-pin DIN |
| PEDAL | Stereo jack: double footswitch = PLAY and REC |
| USB B | To computer (USB 2.0+): controller mode or Storage mode |
| USB A | Keyboards, audio interfaces, drives |

Turn volumes and mic gain fully down before connecting anything. Condenser mics need an external
preamp. Hear the main mix in headphones: SETTINGS → Hardware → Outputs MAIN (+Phones).

### SD card and drives

- Projects, recordings and user content live on the SD card (left side slot).
- Drives: USB 2 flash or disk up to 2.5 W (5 V, 500 mA). exFAT preferred, FAT readable.
  Format on the MASCHINE+ itself: FILE → Button 6 (STORAGE) → select device → Button 7
  (FORMAT) → Button 8 (OK). Erases everything.
- **Always eject before removing:** FILE → Button 6 (STORAGE) → select → Button 8 (EJECT).
- Samples must be **.wav or .aif**.

**Copy files to/from a computer (Storage mode)**

1. Connect USB B to the computer.
2. SETTINGS → System → Button 3 (STORAGE). The SD card appears as a drive. Transport stops and
   other modes are blocked.
3. Projects go in `Native Instruments/Maschine 2/Projects`, samples in
   `Native Instruments/Maschine 2/Samples`.
4. Eject the drive on the computer, then press Button 8 (DISCONNECT).
5. If new files don't show in the Browser: BROWSER → SHIFT + Button 1 (RESCAN).

SD card folders (under `Native Instruments/Maschine 2/`): `Projects`, `Groups`, `Sounds`,
`Samples`, `Recordings` (sampler takes, named `YYMMDDTHHMMSS.wav`).

### Settings map

SETTINGS, then tilt the encoder (or Button 5/6) to pick a tile, page buttons for pages, knobs to
change.

| Tile | Useful settings |
| --- | --- |
| General p1 | Metronome on, level, time, Auto-on (when recording); Count-in length; time signature |
| General p2 | Project Reload (last project on boot); **Auto Backup**; input Quantize mode (None / Record / Play/Rec); Scene duplicate behaviour; Link when duplicating Sections; default Pattern length; Grow (auto-length Patterns) |
| General p3 | Default colours for Scenes, Groups, Sounds; Load colours with files |
| Audio | Interface: Internal or external (KOMPLETE AUDIO 1, 2, 6 MK2); input routing; output routing (16 stereo outs) |
| MIDI p1 | MIDI Sync (Knob 1: Off / Send / Receive clock); Clock offset; default MIDI input (Focus / None); Link (Knob 4); input and output devices (select + on/off, Knob 5/6 for inputs) |
| MIDI p2 | MIDI Change: type (Scene / Section / Lock), trigger (Note / Program Change), source, channel |
| Hardware | Pad sensitivity and velocity scaling (Soft 3 … Linear … Hard 3); LED brightness; Smart Strip playhead (Off / Rec only / On); display brightness; Outputs MAIN (+Phones); Touch auto-write |
| Library | Products: Knob 1 Available / Updates / Installed, Knob 8 select, Button 8 install / update / uninstall, Button 4 RESCAN. Button 3 USER: Button 8 ADD / Button 7 REMOVE folders on external drives |
| Network | Wi-Fi list, Button 8 CONNECT / DISCONNECT, refresh, Knob 1 Airplane mode |
| System | Button 3 STORAGE, Button 4 CONTROLLER, Button 8 UPDATE. Hold SHIFT for RESET (wipes settings, no undo) and SCAN (check for updates) |
| About | Versions, credits, usage-data tracking (Knob 1) |

### Wi-Fi, updates, library

- **Wi-Fi:** SETTINGS → Network → choose network (encoder or Knob 8) → Button 8 (CONNECT) →
  enter password → ENTER. Refresh the list is Button 7 in §4.2 but Button 5 in §7.3.7.
- **System update:** SETTINGS → System → Button 8 when an update is offered (a tick on the
  System tile means one is waiting).
- **Install or update content:** SETTINGS → Library → Knob 1 (Available or Updates) → Knob 8
  pick → Button 8. Button 8 pauses/resumes, Button 7 cancels.
- Wi-Fi is also needed for Ableton Link. A USB ethernet adapter works instead of Wi-Fi.

### Sync

- **Ableton Link:** same network as the other devices → SETTINGS → MIDI → Knob 4 (Link) on.
  Playback starts on the next downbeat of the shared bar. While Link is on you can't receive
  MIDI clock (sending still works).
- **Receive MIDI clock:** SETTINGS → MIDI → Knob 1 = Receive. PLAY is disabled; the master
  device runs the transport.
- **Send MIDI clock:** Knob 1 = Send. Adjust Clock Offset if the slave is late.
- **MIDI keyboard:** plug into MIDI IN or USB; it plays the focused Sound with no setup (enable
  the input device on the MIDI page if it's silent).

---

## 3. Project structure

```
Project
├── Master ............ insert effects for everything
├── Groups A–H (banks of 8, unlimited)
│   ├── 16 Sound slots (one per pad)
│   │   └── Plug-in chain: slot 1 = instrument (or effect = bus), then effects
│   ├── Group insert effects, one Perform FX
│   └── Patterns (banks of 16, unlimited, belong to the Group)
├── Scenes (Ideas view) = one Pattern per Group
└── Song view timeline
    ├── Sections = references to Scenes, in order
    └── Clips = one-off, freely placed, override Patterns underneath
```

- **Sound:** what a pad plays. A chain of plug-ins. Instruments go only in slot 1. If slot 1 holds
  an effect, the Sound becomes a bus (send effect / external input processor).
- **Group:** 16 Sounds, its own effects, its own Patterns. A drum kit is a Group.
- **Pattern:** a sequence for one Group (notes, plus modulation). Referenced, so editing it
  changes every Scene that uses it.
- **Scene:** a combination of Patterns, one per Group. Built in Ideas view.
- **Section:** a Scene placed on the Song timeline. Edit the Scene and every Section using it
  changes.
- **Clip:** a unique sequence in Song view only; editing one copy doesn't change others.
- **Channel properties** (per Sound, Group, Master, separate from plug-ins): Input (audio source,
  MIDI in), Output (level, pan, destination, aux sends, MIDI out), Groove (swing), Macro.
- Plug-ins process top to bottom. Sounds sum into their Group, Groups sum into the Master, Master
  goes to the outputs.

---

## 4. Browser and loading

**BROWSER** opens and closes it. Left display = filters, right display = tags and results.

| Control | Function |
| --- | --- |
| Button 1 / 2 | File type: Projects, Groups, Sounds, Instruments, Effects, Loops, One-shots |
| Button 3 (magnifier) | Quick Browse: recall the search that found the focused item |
| Button 4 | USER (your files, SD card and drives) on/off; off = factory |
| Button 5 / 6 | Load previous / next result (autoload; not for Projects) |
| Button 7 | Favourites filter |
| Button 8 | LOAD |
| SHIFT + Button 1 | RESCAN for new files |
| SHIFT + Button 3 | +ROUTING (Groups: load stored audio/MIDI routing) |
| SHIFT + Button 4 | +PATTERNS (Groups: load with Patterns) |
| SHIFT + Button 5 / 6 | Choose which plug-in slot to load into |
| SHIFT + Button 7 | Add / remove the selected item as a favourite |
| SHIFT + Button 8 | PREHEAR (audition samples and instrument presets on the Cue bus) |
| Knob 1–4 | Category, product, bank, sub-bank (turn fully left = All) |
| Knob 5–7 | Type, sub-type, mode/character tags |
| Knob 8 | Scroll results (SHIFT + turn = 10 at a time) |
| ERASE | Deletes the selected **file** (on the card) |

Encoder method: tilt left/right to pick a field, turn to change, tilt right into the results,
turn to choose, push to load. Push and hold on a tag field to see the list of tags.

**Load a drum kit**

1. Press the Group button to load into (e.g. A).
2. BROWSER → Button 1/2 to GROUPS. Button 4 unlit for factory content.
3. Knob 5 = Kits (optionally Knob 6 for a sub-type).
4. SHIFT + Button 4: +PATTERNS off to keep your own Patterns, on to get the kit's demo Patterns.
5. Knob 8 to choose (SHIFT + Button 8 to prehear), Button 8 to load. It replaces the whole
   Group.

**Load an instrument:** focus an empty Sound → BROWSER → INSTRUMENTS → Knobs 1/2 (category,
product), 5–7 (tags) → Knob 8 → Button 8.

**Load your own files:** BROWSER → Button 4 (USER) → file type → for Projects, Groups and Sounds
Knob 2 = Maschine; for loops and one-shots Knob 2 = the card or drive name → Knob 8 → Button 8.

- Prehear on: Button 5/6 audition instead of autoloading.
- Loading a sample tagged Loops into an empty Sound loads the Audio plug-in (tempo-synced);
  a one-shot loads the Sampler.
- Bass Synth and Poly Synth presets: SOUNDS → Maschine → Bass Synth / Poly Synth.

---

## 5. Playing

### Pad input modes

| Button | Pads play | Notes |
| --- | --- | --- |
| PAD MODE | One Sound per pad (Group mode, default) | Buttons 5–8 Base Key; Knobs 1–4 Choke and Link groups |
| KEYBOARD | The focused Sound, 16 pitches | Buttons 5/6 octave −/+, 7/8 semitone −/+ of the root (Pad 1); Knob 1 scale bank, Knob 2 scale type; bright pads = root notes |
| CHORDS | A chord per pad | Knob 3 chord mode, Knob 4 chord type; page 2: Position (inversions), Fix Vel |
| STEP | 16 steps of the sequencer | See 6.4 |
| FIXED VEL | Every hit at one velocity (any mode) | Level set on the mode's page (Fix Vel) |
| SHIFT + FIXED VEL | 16 velocities of the focused Sound | Group mode only |

- Press the lit mode button again to hide its page and keep the mode.
- SHIFT + PAD MODE / KEYBOARD / CHORDS / STEP changes the pad mode without changing the displays.

### Scales and chords

- Default: chromatic, root C3. Scale banks include Main, Modes, Jazz, World, 5-Tone, Modern,
  Major, Minor.
- Scale and chord settings are **per Group**, saved with the Project but **not** with a saved
  Group.
- They affect live pad input only, not incoming MIDI or recorded notes (what you play through them
  is recorded as notes).
- Chord mode **Harmonizer**: builds the chord from the current scale (1-3, 1-5, 1-3-5, 1-3-5-7 …;
  in chromatic: Major, Minor, 7ths, sus4, etc.).
- Chord mode **Chord Set**: 12 ready-made chords on Pads 1–12 (Major 1–8, Minor 1–8 sets),
  follows the root only. Pads 13–16 are off. Erasing by pad doesn't work in Chord Set.
- **Position** Auto gives smooth inversions between chords.

### Note Repeat (pads in Group mode)

Hold NOTE REPEAT + hold pads. Pressure changes velocity.

| Control | Function |
| --- | --- |
| Knob 3 / Knob 4 | Rate (1/1–1/128) / Unit (Normal, Triplet, Dotted) |
| Knob 8 | Gate length (%) |
| Button 5–8 | Four stored rates for quick switching |
| Button 1 | Pin |
| Button 2 | LOCK: keep repeating after leaving the mode |
| Button 3 | HOLD: latch |
| Button 4 | Reset gate to 100% |

Works with the transport stopped. Output is recorded into the Pattern. Settings are global to the
Project.

### Arp (pads in Keyboard or Chords mode)

- NOTE REPEAT becomes the arpeggiator in Keyboard and Chords modes.
- SHIFT + NOTE REPEAT (Arp): switch pads to Keyboard and start Arp. Pin with Button 1.
  (The Arp settings table also describes SHIFT + NOTE REPEAT as toggling Arp LOCK.)
- Page 1: Knob 2 Type (Up, Down, Up & Down, Order Played, Chord), Knob 3 Rate, Knob 4 Unit,
  Knob 5 Sequence (rhythm), Knob 6 Octaves, Knob 7 Dynamic, Knob 8 Gate. Buttons 2 LOCK,
  3 HOLD, 4 gate reset, 5–8 presets.
- Page 2: Retrigger, Repeat, Offset, Inversion (Knobs 1–4), Min / Max key (Knobs 5/6).
- Hold several pads in Chords mode to arpeggiate all their chord notes.

### Smart Strip

| Mode | Strip does | On release |
| --- | --- | --- |
| PITCH | Pitch bend (centre = no bend) | Springs back |
| MOD | Mod wheel (MIDI CC 1) | Stays where left |
| PERFORM | The Group's Perform FX (see 11.6) | Effect releases |
| NOTES | Strums the pads you hold (or all pads); left→right = up | n/a |

- PITCH or MOD + REC records the movement into the Pattern.
- With no strip mode lit, the LEDs show the playhead (Pattern in Ideas view, song in Song view).

### Quick Edit: volume, swing, tempo

Press VOLUME, SWING or TEMPO (it lights). Then:

- Turn the encoder: Master volume / Master swing / Project tempo.
- Hold a Group button + turn: that Group's volume / swing / tune.
- Hold a pad + turn: that Sound's volume / swing / tune.
- SHIFT for fine steps. Press the lit button again to return the encoder to normal.
- In Step mode these three become Velocity / Position / Tune for the selected steps.

### Tempo

- TEMPO → turn the encoder.
- Tap tempo: **manual contradicts itself.** §5.1.5 says tap TAP; §11.1.1 says SHIFT + TAP, but
  SHIFT + TAP is also given as metronome on/off. Try TAP first.

### Mute, solo, choke

- Hold MUTE (or SOLO) + pads / Group buttons. Pin with Button 1. Button 3/4 change Group bank.
  Button 5 ALL ON, Button 6 NONE.
- Muted = dim, playing = fully lit.
- Breakdown trick: solo the kick, then bring other Sounds back with MUTE + pad.
- Hold MUTE → Button 8 (AUDIO) + pad sets **audio mute** for that Sound, so muting also cuts
  tails, not just new notes. It doesn't mute by itself.
- SHIFT + MUTE (Choke): instantly cut every playing voice. Panic button and stutter effect.

---

## 6. Recording and sequencing

### Before recording

- **Metronome:** SHIFT + TAP (Metro). Level, Auto-on and count-in length: SETTINGS → General p1.
- **Count-in:** with playback stopped, SHIFT + REC.
- **Pattern length:** new Patterns grow while you record (General p2: Grow). Set a fixed length:
  hold PATTERN + turn Knob 4 (up to 256 bars), or hold REC for Pattern Preset mode and choose a
  length before recording.
- **Step grid / quantize resolution:** SHIFT + FOLLOW (Grid) → Button 4 (STEP) → press a pad for
  the value (Pad 16 = Off). Knob 4 = Nudge grid.
- **Input quantize:** SETTINGS → General p2 → Quantize Mode (Record, or Play/Rec).

### Real-time recording

1. Choose the Group (A–H) and pad mode.
2. REC + PLAY (or PLAY, then REC while playing; or SHIFT + REC for count-in).
3. Play the pads. The Pattern loops; each pass overdubs.
4. REC again to stop recording (playback continues), or STOP.

- Quantize afterwards with SHIFT + PAD 5 (100%) or SHIFT + PAD 6 (50%, repeat to tighten).
- Undo a bad take: SHIFT + PAD 1.

### Transport

| Action | Combo |
| --- | --- |
| Play / stop | PLAY (press again to stop) or STOP |
| Restart loop | RESTART |
| Loop on / off | SHIFT + RESTART |
| Move whole loop | Hold SHIFT + RESTART + turn encoder |
| Change loop end | Hold SHIFT + RESTART + push and turn encoder |
| Follow playhead | FOLLOW (turns off if you scroll manually) |
| Footswitch | Pedal 1 = play/stop, Pedal 2 = record |

### Step sequencing (STEP)

1. STEP, then SELECT + pad to choose the Sound.
2. Press pads to toggle steps (lit = note). Works stopped or playing.
3. PLAY: a light runs Pad 1 → Pad 16.
4. Repeat for each Sound.

- More than 16 steps: Knob 6 moves through the Pattern, or turn on FOLLOW (Button 5) so pads jump
  to the next 16 steps.
- **Quick edit:** hold or select step pads (or pick steps with the encoder), then:
  Knob 1 Position (or nudge with encoder left/right), Knob 2 Pitch (Button 3 KEYBOARD first),
  Knob 3 Velocity (also sets velocity for new steps), Knob 4 Length.
- **Per-step modulation:** hold step pad(s) → choose GROUP/SOUND (Button 2/3), PLUG-IN or CHANNEL,
  page → turn Knobs 1–8.

### Recording modulation (automation)

- While playing, in CHANNEL or PLUG-IN: hold AUTO + turn Knobs 1–8. Movements loop with the
  Pattern. SHIFT + AUTO pins.
- Touch auto-write (SETTINGS → Hardware): just touching a knob writes its value.
- Modulatable: Group- and Sound-level plug-in and channel parameters, mostly knobs. **Master-level
  parameters can't be modulated.**
- Erase one parameter: hold ERASE + turn its knob.
- Erase all on the focused Sound/Group: SHIFT + PAD 10 (Clear Auto).

### Swing and groove

- Quick: SWING → turn encoder (Master), hold Group button + turn (Group), hold pad + turn (Sound).
- Detailed: CHANNEL → Groove properties: Amount, Cycle (resolution), Invert.
- Swing stacks: Master + Group + Sound.

---

## 7. Editing Patterns and events

### Pattern mode (hold PATTERN, or pin)

| Action | Combo |
| --- | --- |
| Select Pattern | PATTERN + dim pad |
| New empty Pattern | PATTERN + unlit pad |
| Pattern / Clip view | Button 1 / Button 2 (SHIFT + PATTERN = Clip view) |
| Double length and content | PATTERN → pad → Button 3 (DOUBLE), or SHIFT + DUPLICATE |
| Delete Pattern | PATTERN → pad → Button 6 (DELETE) |
| Copy to another slot | PATTERN + DUPLICATE + source pad → target pad |
| Pattern bank | Button 7 / 8 |
| Length | Knob 4 (SHIFT for fine) |

Note: in Ideas view the manual gives PATTERN → pad → **Button 2 (REMOVE)** to take a Pattern out
of a Scene, while Button 2 is also CLIP view. Check the display label.

### Selecting events

- EVENTS + pad: select all events of that pad (Sound, or pitch in Keyboard mode).
- SHIFT + SELECT + pad: the same, from Select mode.
- EVENTS mode: select events and edit their position, pitch, velocity, length on the knobs.
- With nothing selected, edit commands act on the whole Pattern (all events shown).

### Edit commands (SHIFT + pad)

| Action | Combo |
| --- | --- |
| Quantize / 50% | SHIFT + PAD 5 / 6 |
| Nudge left / right | SHIFT + PAD 7 / 8 (by Nudge grid) |
| Clear selected (or whole Pattern) | SHIFT + PAD 9 |
| Copy / paste | SHIFT + PAD 11 / 12 (paste into another Pattern works) |
| Cut | Copy, then SHIFT + PAD 9 |
| Transpose semitone − / + | SHIFT + PAD 13 / 14 |
| Transpose octave − / + | SHIFT + PAD 15 / 16 |

### Erasing

| Situation | Combo |
| --- | --- |
| All notes of one pad | EVENTS + ERASE + pad (lit pads have notes; tap several) |
| Same, from Select | ERASE + SELECT + pad |
| While playing, as the playhead passes | Hold ERASE + hold pad (or Group button for the whole Group) |
| Stopped, step by step | Hold ERASE + turn encoder (erases selected Sounds along the way) |
| Automation of one knob | Hold ERASE + turn the knob |

### Variation (humanize and random)

1. Select the Group and SELECT + pad for the Sound.
2. VARIATION (Button 1 pins).
3. Choose HUMANIZE (velocity range, random timing shift ±%) or RANDOM (probability, note and
   velocity ranges, chord note count, note length, timing, distributions; extra options in
   Keyboard mode, and it follows the current scale).
4. APPLY. Undo if you don't like it.

### Duplicating Sounds and Groups

- **Sound:** hold DUPLICATE → Button 5 (+EVENTS) to bring its notes → source pad → target pad
  (another Group: press its Group button first). Target keeps blinking: tap more pads for more
  copies.
- **Group:** hold DUPLICATE → Button 5 (+EVENTS) for Patterns → source Group button → target
  Group button, or the dim white button to paste as a new Group. Button 3/4 change bank.

### Navigate mode

SHIFT + VARIATION: zoom and scroll Patterns/Scenes with pads; Button 2 (PAGE NAV) then press a pad
to jump straight to a parameter page (Button 7/8 for the next 16 pages).

---

## 8. Sounds, Groups, plug-ins and effects

### Sounds and Groups

| Action | Sound | Group |
| --- | --- | --- |
| Rename | PAD MODE → pad → SHIFT + Button 5 | PAD MODE → Group button → SHIFT + Button 2 |
| Colour | PAD MODE → pad → page 2 → Knob 2 | PAD MODE → Group → page 2 → Knob 1 |
| Move | PAD MODE → pad → SHIFT + Button 7 / 8 | PAD MODE → Group → SHIFT + Button 3 / 4 |
| Delete / reset | SHIFT + ERASE + pad | SHIFT + ERASE + Group button |
| Save | FILE → Button 3 (SAVE AS), Knob 1 = Sound | Same, Knob 1 = Group |

- **New Group:** press the dim white Group button after the last coloured one. If the bank is
  full, SHIFT + last lit Group button makes a new bank. Deleting a Group shifts later Groups left;
  deleting the last Group only resets it.
- **Multi-select:** hold SELECT → Button 8 (MULTI) → tap pads or Group buttons. Button 5 ALL,
  Button 6 NONE. Knob changes then apply to all selected; continuous values shift by the same
  amount.
- **Choke group:** PAD MODE → Knobs 1–4 (e.g. closed hi-hat chokes open hi-hat). Link groups are
  set there too.

### Plug-in basics

PLUG-IN → choose MASTER / GROUP / SOUND (Button 1–3) → select the slot with the encoder or
Button 5/6 (EMPTY = add new at the end).

| Action | Combo |
| --- | --- |
| Open plug-in browser | SHIFT + BROWSER (+Plug-In), or push the encoder |
| Type / vendor | Knob 1 (Instrument / Effect) / Knob 2 (Internal / Native Instruments) |
| Load | Knob 8 or encoder, then Button 8 (Button 5/6 step-and-load) |
| Insert after selected slot | SHIFT + Button 3 (INSERT) |
| Remove | SHIFT + Button 8 (REMOVE) |
| Bypass / un-bypass | SHIFT + Button 7 (BYPASS) |
| Move up / down the chain | SHIFT + Button 5 / 6 |
| Save plug-in preset | SHIFT + Button 4 (SAVE) |
| Quick Browse presets / samples | Button 8 |
| Parameter pages | Page buttons, Knobs 1–8 |

- Bypassing slot 1 of a Sound mutes the Sound (it's usually the instrument).
- Instruments: Sampler, Audio (synced loops), Drum Synths (Kick, Snare, Hi-hat, Tom, Percussion,
  Cymbal), Bass Synth, Poly Synth, plus installed NI instruments.

### Key instrument plug-ins

- **Sampler** (6 pages): 1 polyphony, glide, engine (Standard, MP60, S1200 variants);
  2 tune, start, reverse, envelope type (One-shot, AHD, ADSR); 3 comp, drive, sample-rate and bit
  reduction, filter (LP2, BP2, HP2, EQ); 4 mod envelope → pitch, cutoff, drive, pan; 5 LFO;
  6 velocity and mod-wheel destinations. ADSR makes pads sustain while held.
- **Audio plug-in:** Loop mode (plays with the Pattern, no notes needed) or Gate mode (only where
  notes are, note pitch transposes; C3 = original). Engine: Re-pitch (vinyl-style, drums, low CPU),
  Stretch (independent tempo and pitch), Formant (vocals). Fix wrong detection with Source
  Tempo / Length. Pattern must be at least as long as the loop to hear all of it.
- **Drum Synths:** pages Main / Advanced / Modulation; first parameter picks the engine. Playable
  chromatically.
- **Bass Synth:** mono, Shape, Octave, Cutoff, Resonance, Env amount, Decay, Drive, Glide.
- **Poly Synth:** two oscillators, up to 16 voices, 9 pages (Filter, Envelopes, Mix/Voices,
  Osc A, Osc B, LFO, Modulation, Poly Mod, Global).

### Effects

- Insert effects at Sound, Group or Master. Categories: Dynamics (Compressor, Gate, Transient
  Master, Limiter, Maximizer), Filtering (EQ, Filter, Cabinet), Modulation (Chorus, Flanger, FM,
  Freq Shifter, Phaser), Space (Ice, Metaverb, Reflex, Reverb), Delays (Beat Delay, Grain Delay,
  Grain Stretch, Resochord), Distortion (Distortion, Lofi, Saturation), plus Perform FX.
- **Side-chain** (Compressor, Gate, Limiter, Maximizer, Filter): last parameter page, Source =
  any other Sound or Group. Not at Master level.

**Send effect (e.g. shared reverb)**

1. Pick an empty Sound (or Group). PLUG-IN → SHIFT + BROWSER → Knob 1 = Effect → load the reverb
   into slot 1. It's now a bus. Rename it.
2. On each source: CHANNEL → Output → page → Aux: Knob 1 Aux 1 Dest = the bus (e.g. A1:S16-1),
   Knob 2 level, Knob 3 Pre/Post. Aux 2 for a second send.

**Process an external input**

1. SETTINGS → Audio: interface and input routing.
2. Empty Sound → CHANNEL → Button 3 (SOUND) → Input, Audio page → Knob 1 Source = Ext. 1,
   Knob 2 Gain.
3. PLUG-IN → load effects into that Sound.

**Channel routing:** CHANNEL → Output → Audio page: Dest (Group default; Master, another bus, or
Ext. 1–16), Level, Pan, Cue (send to headphones instead), Audio Mute. Master's Output sets main
and Cue outputs.

### Macros and MIDI

- MACRO: the focused channel's eight Macro knobs. SHIFT + MACRO (Set): assign parameters from
  your device. Master Macros can reach any channel; Group Macros reach their Sounds.
- **Drive external gear:** CHANNEL → Button 3 (SOUND) → Output → page 3 MIDI: Dest (MIDI port),
  Channel, Transpose. An empty Sound with MIDI out acts as a MIDI track.
- **Play a whole kit from a keyboard:** CHANNEL → Button 2 (GROUP) → Input → page 3 MIDI:
  Key Mode = Drumkit (Sounds from C2 up) or Manual (source, channel, start note, thru).
- **MIDI Change:** SETTINGS → MIDI p2 to fire Scenes, Sections or Lock snapshots from external
  notes or program changes. MIDI note 60 = C3 on MASCHINE+.

---

## 9. Sampling

**SAMPLING** opens the Sampler. Button 1 RECORD, Button 2 EDIT, Button 3 SLICE, Button 4 ZONE.
Editing works on the Sampler plug-in only (switch an Audio plug-in to Sampler first).

### Record

1. Focus the target Sound (empty is safest: recording replaces its plug-ins).
2. SAMPLING → Button 1 (RECORD).
3. Knob 1 SOURCE (Ext. Stereo, Ext. Mono, Internal), Knob 2 INPUT (In 1–4 / L-R, or a Group /
   Master for internal resampling).
4. Page 2 → Knob 1 MODE:
   - **Detect:** starts when the level passes the threshold (default −12 dB). Threshold Off =
     manual start/stop.
   - **Sync:** starts at the next bar, length 1/2/4/8/16 bars or Free.
   - **Loop:** starts at the Pattern start, loads into an Audio plug-in. Target: Take (new take in
     same Sound), Sound (each take on a new Sound, looper style), Pattern (new Sound and new
     Pattern per take).
   - **Auto:** Auto Sampler (below).
5. Page 3 → Knob 1 MONITOR to hear external input on the Cue bus.
6. Button 5 START (shows WAITING until triggered), Button 5 again STOP; CANCEL discards.

After recording: the take goes to the Audio Pool (Button 7/8 prev/next, Button 6 delete), the
Sound is named after it, a Sampler (or Audio plug-in in Loop mode) is loaded and mapped across the
full key and velocity range. Existing notes for that Sound stay, so it may play straight away at
odd pitches.

- Resample yourself: SOURCE = Internal, INPUT = your drum Group, play the pads.
- **Footswitch** (after pinning the Sampling page): press to arm/start, press while waiting to
  cancel, double-press while recording to abort, hold to undo a finished take.

### Auto Sampler

MODE = Auto. Set SAMPLE and NOTE ON lengths; Input (external with MIDI TO port and CHANNEL, or
internal Group/Sound); Note map (STRIDE, KEY LO/HI, EXTEND); Velocity map (STRIDE, VEL LO/HI,
EXTEND); Batch: FIND LOOP, TRIM SILENCE, NORMALIZE. Save the result with FILE → SAVE AS → Sound,
with samples.

### Edit (Button 2)

- Knob 5 zoom, Knob 6 scroll. Press the Sound's pad to play.
- Page 1: START / END of play range (Knobs 1/2). Page 2: selection range (Knobs 1/2).
- Button 5/6 pick a function, Button 8 apply: Truncate, Normalize, Reverse, Fade in/out,
  DC correct, Silence, Cut, Copy, Paste, Duplicate, Stretch (Button 7 settings: tune, formant,
  Beat/Free mode, BPM, length or speed).
- Each edit saves a new copy; the original file isn't overwritten.

### Slice (Button 3)

1. Knob 1 MODE: Detect (transients, adjust Sensitivity; page 2 ZERO-X avoids clicks), Split (4,
   8, 16, 32 equal), Grid (note values), Manual.
2. Audition proposed slices on the pads (SHIFT + Button 7/8 for slices beyond 16).
3. **Live slicing (Manual):** press Pad 1 to start playback, tap each flashing pad to drop the
   next slice. AUTO-SNAP snaps to transients. SHIFT + MUTE stops a long sample.
4. Edit page: Knob 1 slice, Knob 3 start, Knob 4 end. Button 5 SPLIT, Button 6 REMOVE (join with
   previous), Button 7 DELETE ALL.
5. Apply page: MONO (one voice + choke group 1 when slicing to a Group), PATTERN (create or
   replace a Pattern playing the slices), BPM.
6. Button 8 (APPLY…) → choose destination:
   - Group button → Button 8 (OK): slices on Pads 1–16 of that Group (first 16 only), pads go to
     Group mode.
   - Group button → pad → Button 8: slices across notes of one Sound from C-2, pads go to
     Keyboard mode.
   - APPLY on the Slice page alone: slices into the focused Sound itself.
   - Single slice only: APPLY TO → Button 5 (SINGLE) → target → Button 8.

Manual inconsistency: Button 7 is listed as DELETE ALL on the slice edit page, CANCEL in the
destination screen and APPLY TO in §18.5.8. Read the label on the display.

### Zone (Button 4): multisample mapping

Five pages: 1 play range; 2 loop (ACTIVE, start, end, crossfade; needs AHD or ADSR envelope in the
Sampler); 3 tune, gain, pan, ROOT KEY; 4 attack, decay; 5 KEY LO/HI, VEL LO/HI.
Button 6 (ADD) opens the Browser to add another sample as a new Zone.

---

## 10. Mixing

**MIXER** opens Mix mode. Eight channels at a time.

| Action | Combo |
| --- | --- |
| Show Groups / Sounds of focused Group | Tilt encoder up / down |
| Next / previous 8 channels | Page buttons |
| Focus a channel | Button 1–8 above it (or Group button / pad) |
| Level (or shown parameter) | Knobs 1–8; encoder adjusts the focused channel |
| Pan | Push and turn the encoder (left = pan left) |
| Fine | Hold SHIFT |
| Mute / solo channel | MUTE + Button 1–8 / SOLO + Button 1–8 |

- Peak hold resets each time you press PLAY or RESTART. Small icons show each channel's plug-ins
  (up to seven).
- Quick levels without the mixer: VOLUME → hold Group button or pad + turn encoder.
- Group and Sound mute/solo from section 5 also work in Mix mode.
- Use **Lock** (11.5) to A/B two mixes.

---

## 11. Arranging and performing

### Ideas view vs Song view

- Switch: SHIFT + IDEAS (Song) → Button 1 (IDEAS) or Button 2 (SONG). Some steps in the manual
  write it as IDEAS, then SHIFT + Button 1/2; the result is the same.
- **Ideas view:** jam Scenes, no timeline. **Song view:** Sections in order on a timeline.
- Song view: Knob 5 zoom, Knob 6 scroll, SHIFT + encoder scrubs, FOLLOW tracks the playhead.

### Scenes (Ideas view, hold or pin SCENE)

| Action | Combo |
| --- | --- |
| New empty Scene | SCENE + unlit pad |
| Select / trigger Scene | SCENE + dim pad (jumps per Perform grid when playing) |
| Put a Pattern in the Scene | Select Scene → Group button → PATTERN + pad (unlit pad = new Pattern) |
| Duplicate | SCENE → pad → unlit pad (or DUPLICATE mode) |
| Make unique (own copy of its Patterns) | SCENE → pad → Button 2 (UNIQUE) |
| Append to Song | SCENE → Button 3 (APPEND) → tap Scene pads in order |
| Delete Scene | SCENE → pad → Button 6 (DELETE) |
| Delete Scene bank | SCENE → SHIFT + Button 6 |
| Scene bank | Button 7 / 8 |
| Colour | SCENE → pad → Knob 1 |

### Sections (Song view, hold or pin SCENE)

| Action | Combo |
| --- | --- |
| New Section | SCENE + unlit pad |
| Assign a Scene | Select Section → right page button → turn encoder |
| Select Section (sets loop to it) | SCENE + dim pad |
| Move | SCENE → pad → Knob 1 (POSITION) |
| Length | Select → Knob 4 (SHIFT fine). Manual length truncates; repeats are shown darker |
| Back to auto length | SCENE → pad → Button 3 (AUTO LENGTH) |
| Duplicate | SCENE → Button 4 (DUPLICATE) → unlit pad |
| Make unique | Button 2 (UNIQUE) |
| Remove | SCENE → pad → Button 6 (REMOVE) |
| Delete Section bank | SHIFT + Button 6; banks with Button 7 / 8 |

- Sections default to the length of the longest Pattern in their Scene.
- Linked duplicates: SETTINGS → General p2 → Link when duplicating.

### Clips (Song view)

SHIFT + PATTERN (or Song view → Button 2 CLIP): Button 5 CREATE, Button 6 DELETE, Button 3 DOUBLE,
Button 4 DUPLICATE. Encoder turn = select clip, tilt left/right = move (SHIFT = by step grid),
push + turn or Knob 4 = length, Knob 3 = start. Clear: SHIFT + PAD 9. A Clip on top of a Pattern
replaces it.

### Grids (SHIFT + FOLLOW)

| Button | Grid | Used for |
| --- | --- | --- |
| Button 2 PERFORM | When Scene/Section jumps happen (bar, 1/2 … 1/16, whole Scene, Off) | Live switching |
| Button 3 ARRANGE | Timeline edits: loop, Pattern/Section length, clips, playhead | Arranging. Knob 4 = Quick grid (1, 2, 4, 8, 12, 16 … bar Pattern lengths) |
| Button 4 STEP | Note grid and quantize; Knob 4 nudge grid | Editing |

Press a pad to choose the value; Pad 16 = Off.

**Retrigger** (new Scene/Section starts from its beginning instead of the same beat position):
Ideas view → SCENE → Knob 1 (bottom left of display); Song view → SCENE → page 2 → Knob 1.
Default Off keeps the groove continuous.

### Lock snapshots

- In CHANNEL or PLUG-IN: LOCK takes a snapshot of every modulatable parameter, including mutes and
  solos. Tweak freely; LOCK (dim) again recalls it.
- SHIFT + LOCK (Ext Lock): up to 64 snapshots (4 banks × 16 pads, Button 7/8 for banks).
  Press a pad to recall. Button 5 UPDATE overwrites the selected one, Button 6 DELETE then pad.
- Morph: Knob 1 MORPH on; mode TRAVEL (starts now, lasts N bars) or TARGET (lands on the
  grid/bar).
- Save the Project afterwards (SHIFT + FILE).

### Perform FX

- One per Group: Filter, Flanger, Burst Echo, Reso Echo, Ring, Stutter, Tremolo, Scratcher.
- SHIFT + PERFORM (FX Select): pick and load it for the focused Group; the strip then controls it.
- Play: select the Group, PERFORM lit, slide on the Smart Strip; lift to release.
- Tweak: PLUG-IN → Group → knobs and pages.
- Automate: hold AUTO + slide on the strip while playing, then release AUTO. Delete with SHIFT +
  PAD 10 (Clear Auto); §16.3 calls it SHIFT + CLEAR.

---

## 12. Saving and exporting

### File menu (FILE)

NEW, SAVE AS, SAVE COPY (adds a number), EXPORT AUDIO, STORAGE, RECENT, LOAD (encoder or Knob 8,
then push or Button 8). Documented buttons: Button 3 SAVE AS, Button 5 EXPORT AUDIO, Button 6
STORAGE.

- **Quick save:** SHIFT + FILE (Save).
- **Save Project as:** FILE → Button 3 → Knob 1 = Project → Knob 3 with/without samples → Knob 4
  delete unused samples → Button 8 → name → ENTER. Save **with samples** if any came from a USB
  drive or another machine.
- **Save Group / Sound:** FILE → Button 3 → Knob 1 = Group or Sound → Knob 2 (or press the Group
  button / pad) → Knob 3 samples on/off → Knob 4 only used Sounds → Button 8 → name → ENTER.
- **Auto Backup:** SETTINGS → General p2. After a crash you're offered the autosave; decline and
  you get the last manual save.
- Moving to the desktop: save with samples, use Storage mode to copy, open in MASCHINE software.

### Export audio

1. Choose the view: Ideas (exports Scenes) or Song (exports the arrangement).
2. Set the loop range to what you want.
3. FILE → Button 5 (EXPORT AUDIO).
4. Knobs 1–8:
   - SOURCE: Master (one file) / Group / Sound (stems)
   - Range: Ideas = All or Selected Scene; Song = All or Loop
   - Sample rate 44.1–192 kHz; WAV or AIFF; 16 / 24 / 32-bit float
   - LOOP OPTIMIZE (exact loop length, tail wrapped to the start; off = keep reverb tails)
   - NORMALIZE; SPLIT BY SECTION
5. Button 8 Export (Button 7 Cancel).

Files are named `Project - BPM`, with Group or Sound names for stems; clashes get ` - 1`, ` - 2`.

---

## 13. Troubleshooting and gotchas

| Problem | Check |
| --- | --- |
| Line input silent | A mic in MIC IN disables LINE IN 1/2. Unplug it |
| Condenser mic doesn't work | No phantom power; use an external preamp |
| PLAY does nothing | MIDI Sync is set to Receive: the clock master runs the transport |
| Can't select Receive clock | Link is on (Link wins) |
| MIDI keyboard silent | Enable the device in SETTINGS → MIDI; check Sound's MIDI input isn't None |
| New files missing in Browser | BROWSER → SHIFT + Button 1 (RESCAN), or Library → Button 4 |
| Samples won't load | Only .wav / .aif. Loops and one-shots on drives: Knob 2 = drive name with USER on |
| Project opens with missing samples | They were on a drive that's no longer connected. Re-save with samples |
| Pads feel too soft / hard | SETTINGS → Hardware → Sensitivity, Scaling; check FIXED VEL isn't lit |
| Everything stuck at one pitch / weird notes | Check pad mode and scale; old notes stay when you record a new sample into a Sound |
| Hanging sound after stop | SHIFT + MUTE (choke all) |
| Recording into a Sound wiped its effects | Recording replaces that Sound's plug-ins. Record into an empty Sound |
| Can't automate a Master effect | Master parameters aren't modulatable. Put the effect on a Group |
| Edited one Pattern, it changed everywhere | Patterns and Scenes are referenced. Use UNIQUE, duplicate first, or use a Clip |
| Group loaded but my Patterns vanished | +PATTERNS was on (SHIFT + Button 4 in Browser) |
| Scale / chords lost when reusing a kit | Scales are saved with the Project, not with a saved Group |
| Followed playhead stops following | FOLLOW switches off when you scroll manually |
| Deleted a file by accident | ERASE in the Browser deletes files on the card |
| Corrupt card / lost files | Always eject (FILE → STORAGE → EJECT), and eject on the computer before leaving Storage mode |
| Storage mode: everything else frozen | Normal. Button 8 (DISCONNECT) to return |
| RESET in System settings | Wipes all preferences, no undo |
| Wrong mode stays on | A mode is pinned: press its button or Button 1 to unpin |

### Known manual contradictions

- Tap tempo: TAP (§5.1.5) vs SHIFT + TAP (§11.1.1, which is also Metro).
- Undo: SHIFT + PAD 3/4 Step Undo/Redo (§6.3) vs SHIFT + PAD 1/2 elsewhere.
- Wi-Fi refresh: Button 7 (§4.2) vs Button 5 (§7.3.7).
- Ideas/Song switch: SHIFT + IDEAS → Button 1/2 vs IDEAS → SHIFT + Button 1/2.
- Clear automation: SHIFT + PAD 10 vs "SHIFT + CLEAR" (§16.3).
- PATTERN Button 2: CLIP view (§12.1) vs REMOVE in Ideas view (§17.2.4).
- SHIFT + NOTE REPEAT: enter Arp (§5.1.3, §11.3.6) vs toggle Arp LOCK (Arp table).
- Slicing Button 7: DELETE ALL / CANCEL / APPLY TO depending on page.

---

## 14. Top shortcuts

| Task | Combo |
| --- | --- |
| Undo / redo | SHIFT + PAD 1 / PAD 2 |
| Save | SHIFT + FILE |
| Play / record / count-in | PLAY / REC / SHIFT + REC |
| Metronome | SHIFT + TAP |
| Tempo | TEMPO → encoder (tap: TAP) |
| Loop on / off | SHIFT + RESTART |
| Grid settings | SHIFT + FOLLOW |
| Pin a mode | Hold mode button + Button 1 |
| Focus Sound silently | SELECT + pad |
| Group bank | SHIFT + A–H |
| Quantize / 50% | SHIFT + PAD 5 / PAD 6 |
| Copy / paste events | SHIFT + PAD 11 / PAD 12 |
| Clear events | SHIFT + PAD 9 |
| Transpose | SHIFT + PAD 13–16 |
| Erase a pad's notes | EVENTS + ERASE + pad |
| Erase while playing | Hold ERASE + pad |
| Delete Sound / Group | SHIFT + ERASE + pad / Group button |
| Double Pattern | SHIFT + DUPLICATE |
| Pattern length | Hold PATTERN + Knob 4 |
| Clip mode | SHIFT + PATTERN |
| Ideas / Song view | SHIFT + IDEAS → Button 1 / 2 |
| New Scene / Section | SCENE + unlit pad |
| Mute / solo | Hold MUTE / SOLO + pad or Group button |
| Choke all | SHIFT + MUTE |
| Note Repeat / Arp | Hold NOTE REPEAT + pads / SHIFT + NOTE REPEAT |
| 16 velocities | SHIFT + FIXED VEL |
| Record automation | Hold AUTO + knob |
| Clear automation | SHIFT + PAD 10 (one knob: ERASE + knob) |
| Lock snapshot / Ext Lock | LOCK / SHIFT + LOCK |
| Perform FX select | SHIFT + PERFORM |
| Plug-in browser | SHIFT + BROWSER |
| Bypass / remove plug-in | SHIFT + Button 7 / SHIFT + Button 8 |
| Prehear in Browser | SHIFT + Button 8 |
| Rescan content | BROWSER → SHIFT + Button 1 |
| Macro assign | SHIFT + MACRO |
| Navigate / page jump | SHIFT + VARIATION → Button 2 |
| Storage mode | SETTINGS → System → Button 3 |

---

*Unofficial summary of the MASCHINE+ Manual (13 May 2022, software 1.4.0) by Native Instruments,
written in our own words for personal reference. Not affiliated with or endorsed by Native
Instruments. MASCHINE is a trademark of Native Instruments GmbH.*
