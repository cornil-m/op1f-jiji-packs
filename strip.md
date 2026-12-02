# STRIP

A console channel: high-pass and low-pass filters, a drive, a level and one EQ band, with six console characters.

## The page

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **strip** | HP | LP | DRIVE | LEV |
| **eq** | FREQ | GAIN | Q | CONSOLE |

| Setting | What it does |
| --- | --- |
| **HP** | high-pass, 12 dB/oct, 20 Hz to 2 kHz; `off` at 0 |
| **LP** | low-pass, 12 dB/oct, 200 Hz to 20 kHz; `off` at 127 |
| **DRIVE** | the console's saturation: lifts quiet sounds a little, tames loud ones |
| **LEV** | the level: `mute` at 0, 80 = 0 dB, 127 = +12 dB |
| **FREQ / GAIN / Q** | one EQ band: 40 Hz to 12 kHz, -15 to +15 dB (64 = flat), Q 0.5 to 8 |
| **CONSOLE** | `clean` (saturation only), `warm`, `round`, `bright` (a gentle high-pass and a slew limiter rounding the loudest highs), `mackity` (pushed up to +24 dB and rounded), `dirty` (hard, asymmetric clipping: a fuzz) |

The bottom line says `limit` when the output is being held.

**Cost:** about 56,000 cycles.

## Credits

The saturation follows Airwindows Channel4 (Chris Johnson, MIT), rewritten; `mackity` follows the idea of Airwindows
Mackity (the idea, not the code).
