# DRIVE

A saturation with five curves that blend into each other, a sag that squashes the hits, and a low-end tilt.

## The page

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **drive** | DRV | COLR | MIX | SAG |
| **tilt** | TILT | TFREQ | LEVEL | — |

| Setting | What it does |
| --- | --- |
| **DRV** | how hard into the curve, 0 to +24 dB; 0 = the curve is bypassed. The level stays about the same |
| **COLR** | the character, blending between `lamp` (soft, even harmonics), `tape` (soft, symmetric), `trns` (harder knee), `fuzz` (+18 dB, hard, asymmetric), `octv` (rectified: an octave up) |
| **MIX** | dry / saturated |
| **SAG** | the peaks lower the gain and shift the curve: loud hits squash |
| **TILT** | adds mono lows before the curve and removes them after: the saturation bites in the low end |
| **TFREQ** | below which frequency TILT works, 60 Hz to 15 kHz |
| **LEVEL** | output level, -12 to +12 dB |

**Cost:** about 33,000 cycles.

## Credits

The saturation of DRIVE FILTER MK2 (the author's Octatrack project OCTABAM 85, MIT; itself after Airwindows, MIT),
translated from its floating-point model.
