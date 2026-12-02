# MODULATOR

An LFO of its own in the unit's list, with four to a sound. Each has two targets, tempo sync, waves that blend from a sine to chaos, and a mode that follows the loudness of a track.

## Open it

**Shift + T4**, and pick `modulator` in the list. **T4** shows its page. **Shift + click 1** goes through `modulator 1` to `modulator 4`: the first moves at once, the others wait with their depth at 0. They're kept with the sound.

The unit's own LFO goes on underneath. **T4** on MODULATOR's page shows it, and T4 again comes back.

With our `lfo.pack`, MODULATOR is also a seventh kind inside `ufo`, after `velocity`: click its knob for its page, and T4 goes back.

## What it can move

| Target | With the official packs | With our `base`, `fx train` and `lfo` |
| --- | --- | --- |
| the sound's effect (with fx train, the one under the lamp) | its first four settings | all of them, on our effects |
| the other wagons | no | yes |
| a synth engine | the ones packs add | all |
| the synth's envelope | no | yes |
| a macro, another of the four | yes | yes |

## The page

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **lfo** | SHAPE | SPEED or SYNC | CURVE | FADE |
| **trgt1** | WAGON | PARAM | PHASE | DEPTH |
| **trgt2** | WAGON 2 | PARAM 2 | PHASE | DEPTH 2 |

- **SHAPE**: sine, triangle, square, random, Lorenz and round again, blending. **Shift + SHAPE** goes to the next one exactly. **CURVE** bends it.
- **Click 2** on the first row: the speed in time (`speed`) or on the tempo (`sync`, 1/128 to 8 bars). It keeps the nearest value when you change over. Both get shorter to the right.
- **Click 3** on the first row: LFO, motif, or follower (below).
- **FADE**: the movement rises after each note, over 20 ms to 10 s. `off` is at once.
- **Click 4** on the first row: **RETRIG**, the wave starts again at each note. The label then says `fade rtrg`.
- **WAGON**, the target: `effect` or `lamp` (the sound's effect), wagons 1 to 4, `macro`, `engine` (the synth's engine), `env` (the synth's envelope), or another of the four (`mod 1` to `mod 4`). **PARAM**: which setting of it.
- **PHASE**: where in the wave this target starts. You hear it with RETRIG, with `sync`, or between the two targets.
- **Click 4** on a target's row: the polarity, `+-`, `+` or `-`.

## The motif

A wave you draw, with 2 to 16 points. One turn of SPEED or SYNC is one loop. Everything else (targets, PHASE, FADE, RETRIG) works as above.

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **motif** | the point. **Shift**: right adds one, left removes it | how far it is from the point before. **Shift** slides it alone. **Click**: the shape of the way there | its level | SPEED or SYNC. **Click**: the other one |
| **play** | the direction: `forward`, `backward`, `pingpong`, `random`, `walk` | | | FADE. **Click**: RETRIG |
| **trgt1**, **trgt2** | as above | | | |

The shapes are the ones of [MOTIF](motif.md). The dotted line is where your setting stands with the polarity `+-`. With `walk`, PHASE does nothing. The motif stays with the LFO when you go back to another wave. It's kept with the sound, and one of `ufo`'s saved LFO sets doesn't carry it.

## The follower

It turns the loudness of a source into a movement.

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **flw** | SOURCE: `off`, `t1` to `t8`, `synth`, `drum` | GAIN | ATK | REL |
| **trgt1** | WAGON | PARAM | | DEPTH |
| **trgt2** | WAGON 2 | PARAM 2 | | DEPTH 2 |

A tape track is heard only while the tape plays. Tracks 5 to 8 need `8 tracks`. The polarity `-` turns the movement over: the louder, the lower.
