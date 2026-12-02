# MOTIF

Envelopes that loop, and real envelopes for the drum.

On the **synth**, a sound can play a pattern of 2 to 32 points for as long as you hold the note, in time or on the beat. Each note has its own.
On the **drum**, each hit gets an envelope: attack, hold and decay, an ADSR, or the same looping pattern. It can be different for each key of the kit.

Needs our `lfo.pack` and `base.pack`.

## Open it

Go to the envelope page (**T2**) and press:

| On T2 | Synth | Drum |
| --- | --- | --- |
| **shift + click 1** | the unit's ADSR, or the pattern | the unit, AHD, ADSR, pattern, and round again |
| **shift + click 2** | `asr` or `adsr` (below) | |
| **shift + click 3** | `note` or `clock` (below) | the same |
| **shift + click 4** | time or beat | on our page: the whole kit, or one key |

Once it's on, **T2** goes back and forth between our page and the unit's. A small line at the top right of the unit's page says what's on.

## The pattern

A note starts at point 1, goes through the others, and comes back to point 1. The curve on the page is what you hear, and the red line shows where the last note is.

| Knob | Turn | Click | Hold half a second |
| --- | --- | --- | --- |
| 1 | picks a point | adds one after it | removes it |
| 2 | how far it is from the point before | the shape of the way there | |
| 3 | its level | the direction | |
| 4 | the length of the loop, 50 ms to 20 s or 1/32 to 8 bars | synth: `asr` or `adsr` | time or beat |

- The loop's length changes **only with knob 4**. When you move a point, the others share the same loop, so it stays in time.
- **Shift + knob 2** slides a point between its neighbours and leaves all the others where they are. Point 1 is the start and doesn't slide.

**Shapes:** `linear`, `log` (fast, then slow), `exp` (slow, then fast), `smooth`, `step` (holds, then jumps), `stairs` (four steps), `ratchet` (the same way four times over),
`bounce`, `random` (a level drawn between the two points, a new one each time).

**Directions:**

| | |
| --- | --- |
| `forward`, `backward` | as they say |
| `pingpong` | one loop forward, one back |
| `random` | each slice of time plays a piece drawn at random. The rhythm stays, the order changes |
| `walk` | each slice goes on to a neighbouring point, forward or back by chance, without jumps |

**`note` or `clock`:** with `note` each note starts its own pattern. With `clock` all the notes follow one clock, which restarts when the tape starts.

**`asr` or `adsr`:** the sound's own envelope still works over the pattern. With `asr` the attack rises to the sustain level and stays there. With `adsr` the decay counts too.
With `adsr` and a sustain of 0 the note fades away after its decay, so turn the sustain up if a pattern goes quiet. The release fades the sound out while the pattern goes on.

In legato, the pattern goes on from one note to the next. In the other play modes each note starts it again.

## The drum

| | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **AHD** | attack | hold | decay | |
| **ADSR** | attack | decay | sustain | release |
| **pattern** | as on the synth. **Shift + knob 1**: the release | gap | level | length |

- **Click 2**: the curve of the falls.
- **AHD** plays in full, however short you hit the key. Put `hold` at its lowest for a plain AD.
- A **release** at the top of its range reads `free`: letting go of the key doesn't matter.
- An envelope can't make a sample longer. When the sample ends, the sound ends.
- The unit's own drum envelope stays on behind ours, on the mix of all the hits.

**One key at a time.** On our page, **shift + click 4** switches from the kit to one key. Play a key and the page follows it (`f#3 kit` means it still follows the kit). Turn a knob and the key
has its own envelope. **Shift + click 1** goes round `kit`, AHD, ADSR, pattern. Up to 24 keys a kit. The pattern itself is shared by the whole kit.

While a release is going, the note's end goes out over MIDI late, when the release is over.

## Cost

About 2,500 cycles a block for each voice that sounds, measured on the unit: some 2.6 % of a block with six notes.
