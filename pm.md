# PM

Phase modulation: a short delay whose time is moved by a modulator. Slow, it is a chorus or a flanger; at audio rate,
FM on any sound.

## The page

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **mod** | SHAPE | SPEED | CURVE | DEPTH |
| **pm** | STEREO | FEEDBACK | HP | LP |

**Click 2**: how SPEED moves: free, in semitones (QUANT), or on the `beat`, from 8 bars to 1/128. **Click 3**: OCTAVE. **Click 4**: POLARITY (`+-`, `+`, `-`). **Shift + click 2**: TRACK, the speed follows the keys. The bottom line says which are on.

| Setting | What it does |
| --- | --- |
| **SPEED** | three zones: `slow` (one cycle in 250 s to 10 s), `lfo` (0.1 to 20 Hz), `audio` (20 to 640 Hz, one click = one semitone). Shift + turn jumps zone |
| **SHAPE** | sine → triangle → square → random → Lorenz → sine…, crossfaded, endless. Shift + turn goes to the next one exactly |
| **CURVE** | the fine shape: rounded ↔ folded sine, ramp ↔ saw, pulse width, smooth ↔ sparse random, Lorenz y ↔ z |
| **DEPTH** | how far the delay moves, 0 to 10 ms; 0 = the sound untouched |
| **STEREO** | the right channel reads the modulator 0 to 180° later |
| **QUANT** | `semitones`: in the audio zone the speed snaps to notes (the screen shows the note) |
| **FEEDBACK** | -90 % to +90 %, 0 in the middle: the flanger whistles, the FM thickens |
| **LP / HP** | filters on the modulated sound, inside the feedback loop. `off` at the ends |
| **OCTAVE** | +0, +1, +2: doubles or quadruples the audio-zone speed (up to 2.56 kHz) |

**Cost:** 22,000 to 51,000 cycles, more with feedback and filters.

## Credits

The Lorenz modulator comes from the author's Octatrack project Octaboum.
