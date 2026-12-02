# FDBK

A send for each track of the tape, and a place for them to come back: into the synth, into the drum, or onto the master. Echo one track through a synth sound's effects, or let the tape feed itself.

## Open it

**Shift + mixer.** It isn't in the lists of effects.

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **sends** | TR1 (with shift: TR5) | TR2 (TR6) | TR3 (TR7) | TR4 (TR8) |
| **bus** | FDBK | POS | SEND | |

- A send goes from `off` to +12 dB, with 0 dB in the middle.
- **POS**: where it comes back. `off`, `synth`, `drum`, `follow` (the instrument you're on) or `master`.
- **SEND**: before (`pre`) or after (`post`) the track's fader.
- **FDBK**: how much of the return goes back into the bus.
- **Click 2**: FDBK on and off. **Click 3**: the next POS. **Click 4**: `pre` or `post`.
- On the **mixer**, press and turn a track's knob to change its send without leaving.

⚠️ **This can feed back for real.** A track that records while it receives its own send goes round and round. The bus is limited softly, but start low. It's kept with the tape.

Tracks 5 to 8 need `8 tracks`. A send after the fader works on tracks 1 to 4 only.

**Cost:** about 30,000 cycles with eight sends.
