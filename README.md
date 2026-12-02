# op1f packs

Effects, an LFO, macros and looping envelopes for the OP-1 Field, for owners who run
[open-field](https://github.com/LaP0573/open-field) on OS 1.7.3. Each one is a file you copy onto the unit.

> **Early versions, tried on one unit: the author's.** Back up your unit first, and don't take a new version to a gig before you've
> played it for a while at home. This is not an official open-field release, and it has nothing to do with the maker of the device.
> If something goes wrong, tell us here, not them.
>
> **The versions here are from 2 December 2026.** They passed our checks on a computer and have just been loaded on that unit, but they haven't been played
> through yet. If you'd rather not be among the first, wait a little.

## What's in it

| Pack | What it is | Page |
| --- | --- | --- |
| `motif.pack` | **MOTIF**: looping envelopes of up to 32 points on the synth, and a real envelope for each drum hit, even for each key of a kit | [motif](manual/motif.md) |
| `mod.pack` | **MODULATOR**: four LFOs a sound, with two targets each, tempo sync, a wave you draw, and a follower that listens to a tape track | [mod](manual/mod.md) |
| `a macros.pack` | **MACROS**: eight macros a sound, learnt by turning a knob | [macros](manual/macros.md) |
| `prism.pack` | **PRISM**: six resonant filters morphing between shapes | [prism](manual/prism.md) |
| `resonateur.pack` | **RESO**: a resonator, from modal bells to sympathetic strings | [reso](manual/reso.md) |
| `tapeecho.pack` | **TAPEECHO**: a tape echo with one to three heads and a dub glide | [tapeecho](manual/tapeecho.md) |
| `ota.pack` | **OTA**: a filter with eight really different flavours | [ota](manual/ota.md) |
| `filter.pack` | **FILTER**: a light filter with an envelope that follows the sound | [filter](manual/filter.md) |
| `pm.pack` | **PM**: phase modulation, from flanger to FM | [pm](manual/pm.md) |
| `freqshift.pack` | **FREQSHIFT**: a frequency shifter with an echo in its loop | [freqshift](manual/freqshift.md) |
| `txtrd.pack` | **TXTRD**: phase scaling, from whispers to smears | [txtrd](manual/txtrd.md) |
| `strip.pack` | **STRIP**: a console channel | [strip](manual/strip.md) |
| `drive.pack` | **DRIVE**: five blending saturations | [drive](manual/drive.md) |
| `fdbk.pack` | **FDBK**: sends from the tape's tracks, back into your effects | [fdbk](manual/fdbk.md) |
| `base.pack`, `fx train.pack`, `lfo.pack` | open-field's own packs **with our changes**. MOTIF needs them, and the others do more with them | [install](manual/install.md) |

**Start here:** [install](manual/install.md), then [the gestures every page shares](manual/common.md).

## Cost

Every effect takes a share of the processor, and each page says how much. Two heavy effects in one train can be too much: start with
**one heavy effect a train** (PRISM, RESO, OTA, TXTRD, PM) and add light ones (FILTER, DRIVE, FDBK).

## The sources

The sources are not published yet. The packs in `packs/` are the built files, and `packs/SHA256SUMS.txt` lets you check your copies.

## Licence and credits

[MIT](LICENSE). Credits and the licences of others: [THIRD-PARTY.md](THIRD-PARTY.md). No code, picture, font or sound of the device's maker is in any pack.
