# Install

## What you need

- An **OP-1 Field** on OS **1.7.3** with **open-field** installed. Its [guide](https://github.com/LaP0573/open-field/blob/main/docs/guide.md)
  says how. These packs change nothing in the firmware file, they are files that open-field loads.
- A USB cable and a computer.

## Before

**Back up.** Put the unit in disk mode and copy its whole disk to your computer: your tapes, your sounds, and the folder `packs`, so that
you can go back to the packs you have now.

## Copy

1. Put the unit in disk mode and open its folder `packs`.
2. Copy **these three first**, over the ones that are there: `base.pack`, `fx train.pack`, `lfo.pack`.
3. Copy the packs you want. Keep the file names as they are: `a macros.pack` has to come first in the alphabet.
4. Eject the disk and restart the unit.

The start screen now says **`open-field 0.34b`**. The `b` is ours: it's open-field 0.34's base with our changes.

## What our three packs change

| Pack | It is | What we added |
| --- | --- | --- |
| `base.pack` | open-field's base 52 | An effect can keep eight settings with the sound instead of four. A pack can keep the end of a drum note until its own release is over (MOTIF) |
| `fx train.pack` | open-field-packs' fx train 24 | The same eight settings for an effect on a wagon. Shift and a click of knob 1 opens the next wagon's page. An LFO or a macro can move a wagon's settings |
| `lfo.pack` | open-field-packs' lfo 13 | MODULATOR, as a seventh kind of LFO in `ufo`, and all its targets. Macros and MODULATOR can move the synth's engine and its envelope. The calls MOTIF needs |

Don't update these three from open-field's install page: you'd get the official files back, MOTIF would stop working, and MODULATOR would reach fewer targets.

On the **official** packs (open-field 0.34), the effects and MODULATOR still work. Settings beyond the first four are then shared by all your sounds.

## Go back

- **One pack:** delete its file from `packs` and restart.
- **Everything:** copy the packs from your backup over these.
- **The unit doesn't start, or something hangs:** hold **help** while you switch it on. It starts once with no packs at all. Then take out
  the pack you added last.

A sound saved with one of our effects stays in your list without the pack. It plays dry until the pack is back.

## Report a problem

Open an issue with what you did, what you heard, the version of the pack, and the newest files of the folder `logs` you see in disk mode. Look
through a log before you post it: it can hold the names of your sounds and tapes.
