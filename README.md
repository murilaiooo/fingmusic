<p align="center"><img src="docs/images/banner.png" alt="Fingmusic banner: strings of light vibrating beside the project name" width="100%"></p>

<p align="center"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

# Fingmusic

A musical instrument that runs in the browser. You pluck glowing strings with your fingers, a mouse, a keyboard, or with your hands in the air through the camera. Every sound is synthesised in real time: there are no audio samples in the project.

**[Play it now at fingmusic.netlify.app](https://fingmusic.netlify.app)**

It installs as a PWA and was designed for iPhone Safari first. The interface is in Brazilian Portuguese.

![Free play mode, with a run of harp strings vibrating while the automatic band plays](docs/images/play.webp)

## Features

### Play freely, with a band behind you

Pick a key and a scale, and every string is in tune with it. The chord strip, the automatic jam (drums, bass and chords in 8 styles), the synced arpeggiator, the metronome and tap tempo are all one tap away.

### 37 instruments

Harps, guitars, basses, keyboards, mallets, synths and drum kits. Each family has its own playing surface: strings to strum, a bass neck to pluck, keys and pads. Techniques such as slap, palm mute, harmonics, bends and hammer-ons depend on how you touch the string.

| Slap bass | Piano |
|---|---|
| ![Slap bass with horizontal strings vibrating after being plucked](docs/images/bass.webp) | ![Piano shown as wide coloured keys with note names](docs/images/piano.webp) |

![Instrument picker with harps, acoustic guitars and electric guitars](docs/images/instruments.webp)

### 14 pedals and 12 presets

Octaver, compressor, wah, overdrive, distortion, bitcrusher, EQ, filter, chorus, flanger, phaser, tremolo, delay locked to the tempo, and reverb.

![Pedalboard panel with octaver, compressor, wah and overdrive controls](docs/images/pedals.webp)

### Learn by following the lights

The instrument shows where and when to play. There are 45 built-in items (public domain songs in original arrangements, original pieces, grooves, technique lessons and ear training) and 6 ways to practise, from "just listen" to a full performance. You can also import MIDI files and JSON lessons.

| Step by step lesson | Library |
|---|---|
| ![Ode to Joy lesson waiting for the next note, with the target string highlighted](docs/images/learn.webp) | ![Library with search, categories and a list of songs](docs/images/library.webp) |

### Genius: a memory game on the instrument

Watch and listen, then repeat the sequence. It has 11 modes, 4 difficulty levels, a daily challenge, and codes to challenge friends.

![Genius demonstrating a sequence, with one string lit and the message "Watch and listen" in Portuguese](docs/images/genius.webp)

### Studio

A looper with tracks, count-in, overdub, quantisation, mute, solo, volume and pan, plus a step sequencer, a piano roll and 12 drum patterns. Sessions are saved on the device and export to WAV and MIDI.

![Studio track panel with drums, bass and chords from a funk jam](docs/images/studio.webp)

### Create and experiment

Draw your own string instrument on the screen, write lessons, or build Genius challenges. In the Playground, emitters drop orbs that play the strings they hit, in time with the music.

| Draw an instrument | Playground |
|---|---|
| ![Seven hand-drawn strings, each with its own note](docs/images/create.webp) | ![Four emitters dropping orbs between the strings, with a gravity slider](docs/images/playground.webp) |

### On the phone, or in the air

<img src="docs/images/mobile.webp" alt="Fingmusic on a phone screen with the strings vibrating" width="260" align="right">

The layout adapts to a phone held upright. In camera mode you pinch to pluck, sweep your fingers across the strings, and use the height of your other hand to control an effect. Video is processed on the device and never uploaded; the hand-tracking model is downloaded the first time you use it.

<br clear="right">

## Run it locally

You need Node.js 22.

```bash
npm install
npm run dev        # http://localhost:5173
```

| Command | What it does |
|---|---|
| `npm run build` | Builds `dist/`, including the service worker |
| `npm run preview` | Serves the build at `http://localhost:4173` |
| `npm test` | Runs the unit tests (Vitest) |
| `npm run icons` | Regenerates icons and splash screens from `public/icons/icon.svg` |

The camera needs HTTPS or `localhost`. To try it on a phone, use the published site or put the preview behind an HTTPS tunnel.

### Keyboard shortcuts

| Keys | Action |
|---|---|
| `A S D F G H J K L Ç` and `Q W E R T Y U I O P` | Play notes |
| `Shift` / `Alt` | Louder / softer |
| `Z` / `X` | Octave or position |
| `1` to `7` | Chords |
| `Space` | Play or pause |
| `.` | Record |
| `M` | Metronome |
| `Ctrl+Z` | Undo |

## How it is built

Plain JavaScript modules, Web Audio and Canvas, bundled with Vite. There are no runtime npm dependencies.

```text
src/
  audio/         synthesis, effects and the audio engine
  instruments/   instrument catalogue and pedal presets
  surfaces/      strings, neck, keys, mallets, pads, theremin
  modes/         play, learn, genius, studio, create, playground
  learn/ genius/ studio/   rules and content for each mode
  hands/         camera hand tracking
  theory/        scales, chords and note assistance
  ui/ render/ light/       interface, drawing and lighting
tests/unit/      unit tests
docs/            architecture, song format and testing notes
legacy/          the original single-file version
```

More detail, in Portuguese: [architecture](docs/ARCHITECTURE.md), [song format](docs/SONG_FORMAT.md) and [testing](docs/TESTING.md).

### Deployment

Netlify reads [`netlify.toml`](netlify.toml): it installs, runs the tests, builds, and publishes `dist`.

## Status

Usable and online. The unit tests cover music theory, synthesis, timing, practice and the memory game. Real-device behaviour (latency, haptics, camera with real hands) still depends on manual testing; the checklist is in [docs/TESTING.md](docs/TESTING.md).

This repository does not have a licence yet, so the default copyright rules apply.
