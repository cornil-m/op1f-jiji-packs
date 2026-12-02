# RESO

A resonator: the sound excites tuned resonances or strings. Seven modes, from modal bells to sympathetic strings.

## The page

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **play** | NOTE | RING | TIMBRE | MIX |
| **chrd** | MODE | COLOR | CHOICE | BRIT |
| **out** | GAIN | FOLD | LEV | STER |

**Shift + click of knob 2**: TRACK, the note follows the keys you play.

| Setting | What it does |
| --- | --- |
| **NOTE** | the root, from A0 (27.5 Hz) to A6 (1760 Hz) |
| **RING** | how long it rings: a wide filter or 30 ms at 0, ~10 to 25 s at 127 |
| **TIMBRE** | depends on the mode (below) |
| **MIX** | 0 = the dry sound, exactly; 127 = the resonance alone |
| **MODE** | `modal`, `chord`, `models`, `string`, `sympa`, `inharm`, `bank` |
| **COLOR** | depends on the mode: where it is struck, a tilt, or the colour of the input |
| **CHOICE** | depends on the mode: the chord, the model, the pipes, the bank layout |
| **BRIT** | brightness: lower, the highs die sooner |
| **GAIN** | the input into the resonators, 80 = 0 dB |
| **FOLD** | a wavefolder on the resonance (after the Buchla 259): a smooth rise, 1–10 subtle, 30+ full, 127 the most |
| **LEV** | the level of the resonance, 80 = 0 dB |
| **STER** | 0 mono; 127 even resonances left, odd right |

| Mode | What it is | TIMBRE | CHOICE |
| --- | --- | --- | --- |
| **modal** | 8 resonances on a note's harmonics | stiff: from string to bell | — |
| **chord** | the 8 resonances shared by 2 to 4 notes | stiff | 28 intervals and chords |
| **models** | 11 objects: bar, bell, drum, bowl, plate, tube, 914, vowel, fifths, sympa, gamelan | morph within the model | the model |
| **string** | 1 to 3 tuned strings or pipes | shape: open / closed | 8 pipe layouts (one tube, unison, octave, fifth…) |
| **sympa** | 6 sympathetic strings, like a sitar | detune (0–50 cents) | the chord |
| **inharm** | a stiff string, from piano to metal | stiff | — |
| **bank** | 4 tuned band-pass filters | spread | 8 layouts (octaves, fifths, major…) |

**Cost:** about 57,000 cycles. Heavy: one a train.

## Credits

The modes follow the principles of Mutable Instruments' Rings (Émilie Gillet, MIT): principles, not code. The bank mode
is an idea from the Torso S-4, written anew.
