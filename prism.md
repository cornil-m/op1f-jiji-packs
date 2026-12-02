# PRISM

Six resonant filters that morph from one shape to another: vowels, bells, a golden-ratio flanger, crossing peaks, an
endless staircase. From a gentle EQ to resonances alone, with saturation inside each resonance.

## The page

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **prism** | MORPH | SHIFT | INTEN | CARVE |
| **image** | IMAGE | Q | DRIVE | MIX |

| Setting | What it does |
| --- | --- |
| **IMAGE** | the shape: `vowels`, `negative`, `gold`, `bell`, `cross`, `stairs`. Changing it glides |
| **MORPH** | from shape A (0 %) to shape B (100 %), and beyond: **-100 % to +200 %**. On `vowels` it is **f1** (50 Hz to 2 kHz); on `stairs` the **speed** (64 = stop, above climbs, below falls, forever) |
| **SHIFT** | moves every band up or down, **±4 octaves**. On `vowels` it is **f2** (250 Hz to 5 kHz); on `stairs` the start |
| **INTEN** | how deep: 0 = flat, 32 = ×1 (the shape), 64 = ×3, 127 = **×30** |
| **CARVE** | 0 = an EQ on the sound; 64 = the resonances alone; up to 127 (300 %): the strong resonances take over the weak ones and get narrower |
| **Q** | how narrow the bands are: 32 = the shape's own, 64 = ×4, 127 = ×40 (Q up to 400: rings like strings) |
| **DRIVE** | pushes the sound into the bands, `off` to +36 dB, until they and their sum saturate. The level stays about the same |
| **MIX** | `dry` to `100%` |

INTEN, CARVE, Q and DRIVE go one step a click: the lower half (0 to 64) is the classic range, the upper half the
extreme one. An automatic level keeps the output near the input's loudness whatever you push.

### The shapes

- **vowels**: the sound talks; f1 (mouth closed → open) and f2 ("oo" → "ee"). Outside 250–850 / 700–2600 Hz it is
  no longer vowels, just two moving formants.
- **negative**: one band in two up, the other down; MORPH turns them over (flat at 50 %).
- **gold**: six notches spaced by the golden ratio, sweeping up: a flanger that never lands in tune.
- **bell**: peaks on harmonics 1 to 6 sliding to a bell's ratios; beyond 100 %, ever more inharmonic.
- **cross**: three peaks climb while three fall; where they cross, they add up (hot spots with DRIVE).
- **stairs**: peaks one octave apart rising or falling without end (Shepard).

**Cost:** 65,000 to 72,000 cycles on average, about half with a mono sound. Heavy.

## Credits

Zero-delay state-variable filters after the published method of Andrew Simper (Cytomic) and Vadim Zavalishin. The idea
of morphing filter shapes comes from E-mu's Z-plane filters; nothing of their code or tables, the shapes are ours.
