# Chord Companion

**[▶ Open the app](https://shoogaze.github.io/chord-companion/)**  ·  works in the browser, installs to the Home Screen

[Producer Companion](https://github.com/SHOOGAZE/producer-companion) &nbsp;·&nbsp; [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) &nbsp;·&nbsp; [Patch Companion](https://github.com/SHOOGAZE/patch-companion) &nbsp;·&nbsp; **Chord Companion**

A single-file web app that teaches chords and harmony next to your own synth: it shows which keys to press and with which fingers, explains why, and checks what you play. In the Companion look: Braun-notebook monochrome, one orange lamp, IBM Plex type, dot-matrix logo.

<!-- Demo: in the GitHub editor, drag extras/demo.mp4 here; it is uploaded and plays inline. -->

## Features

- **Learn**: 23 lessons with 145 tasks, from the keyboard and intervals through scales, chords, inversions and voice leading to the basics of synthesis
- **Chords**: 34 chord types in all 12 keys, with root position, inversions, shell, rootless, drop 2 and wide voicings, finger numbers, character, matching scales and an all-12-keys drill
- **Harmony**: circle of fifths, 9 scales and modes with fingering for both hands, the chords of each key with their functions, and 18 progressions with tempo and loop
- **Sound lab**: the harmonic series with a low-pass, 13 intervals compared in equal and just tuning, and subtractive synthesis recipes
- **Practice**: five trainer modes (by name, inversions, degrees, from keys, by ear); mistakes are remembered and come up more often
- **Play along**: connect a MIDI keyboard (Web MIDI, for example Chrome on a computer or Android; Safari on iPhone does not provide it), tap the keys on screen, use the computer keyboard, or play on your synth and press *Played*
- **Share and print**: a chord card exports as a **PNG picture** and its voicings print on A4; favourite chords can be saved
- **Fidget**: triple-tap the logo for the Strum Fidget, a row of strings you sweep with a finger to hear the chord
- **Installable**: add to the Home Screen and it works offline (PWA)

Interface in RU / EN / ES / DE · light, grey and dark skins · boot screen that stacks harmonics · phone, tablet and desktop layouts.

Keys: `A` to `;` play notes, `Z` `X` octave, `Space` next, `1`–`5` sections, `M` toggle sound.

## Screenshots

<p align="center">
  <img src="screenshots/01-boot.png" alt="Boot" width="23%">
  <img src="screenshots/02-lesson.png" alt="Lesson" width="23%">
  <img src="screenshots/03-chord-card.png" alt="Chord card" width="23%">
  <img src="screenshots/04-harmony.png" alt="Circle of fifths" width="23%">
</p>
<p align="center"><sub>Boot &nbsp;·&nbsp; Lesson &nbsp;·&nbsp; Chord card &nbsp;·&nbsp; Circle of fifths</sub></p>

<p align="center">
  <img src="screenshots/05-progressions.png" alt="Progressions" width="23%">
  <img src="screenshots/06-sound-lab.png" alt="Sound lab" width="23%">
  <img src="screenshots/07-dark-practice.png" alt="Practice, dark" width="23%">
  <img src="screenshots/08-fidget.png" alt="Fidget" width="23%">
</p>
<p align="center"><sub>Progressions &nbsp;·&nbsp; Sound lab &nbsp;·&nbsp; Practice, dark &nbsp;·&nbsp; Fidget</sub></p>

### Share as a picture, print on A4

<p align="center">
  <img src="screenshots/09-share-png.png" alt="Shared PNG" width="34%">
  <img src="screenshots/10-print-a4.png" alt="A4 print" width="28%">
</p>

### Desktop and tablet

<p align="center">
  <img src="screenshots/11-desktop.png" alt="Desktop" width="65%">
  <img src="screenshots/12-tablet.png" alt="Tablet" width="29%">
</p>

## The Companion family

Four single-file apps in one design language. Each answers one question about a track and works on its own.

| App | Question | What it does | Live |
|---|---|---|---|
| [Producer Companion](https://github.com/SHOOGAZE/producer-companion) | What is the track? | genre, tempo and mood → concept, structure, names | [open](https://shoogaze.github.io/producer-companion/) |
| [Sequential Companion](https://github.com/SHOOGAZE/sequential-companion) | What is the beat? | pattern cards for 16-step sequencers | [open](https://shoogaze.github.io/sequential-companion/) |
| [Patch Companion](https://github.com/SHOOGAZE/patch-companion) | What is the sound? | knob-position cards for 50 hardware synths | [open](https://shoogaze.github.io/patch-companion/) |
| **Chord Companion** (this one) | What are the chords? | chord and harmony teacher to keep next to a synth | [open](https://shoogaze.github.io/chord-companion/) |

### How they link

Every app has a row at the bottom, `PRODUCER · SEQUENTIAL · PATCH · CHORD`. Following it carries the current choice along:

| From | To Producer | To Sequential | To Patch | To Chord |
|---|---|---|---|---|
| **Producer** | — | genre | mood, sound type | genre, tempo, key, mode |
| **Sequential** | genre, tempo | — | mood, sound type | genre, tempo |
| **Patch** | — | — | — | sound type |
| **Chord** | progression's genre, tempo | progression's genre | mood or sound type | — |

Chord sends this from its Harmony screen (the sound type from the Synthesis lab). A dash means the app simply opens.

## Run

Live build: https://shoogaze.github.io/chord-companion/

Open `index.html` in a browser. No build step. For GitHub Pages: Settings → Pages → deploy from branch `main`, root.

**Install on iPhone:** open the site in Safari → Share → Add to Home Screen. It then runs full-screen and offline. Keep `manifest.webmanifest`, `sw.js` and the `icons/` folder next to `index.html`.

## License

[MIT](LICENSE) © 2026 Kirill Kinderhart
