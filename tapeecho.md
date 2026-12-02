# TAPEECHO

A tape echo with 1 to 3 heads, a loop that saturates and darkens at each pass, a tape that wobbles a little, and a dub
GLIDE: turn TIME and the pitch of the echoes dives or rises like a tape slowing down.

## The page

| Row | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **echo** | FEEDBACK | TIME | DRIVE | MIX |
| **loop** | LP | HP | HEADS | GLIDE |

| Setting | What it does |
| --- | --- |
| **TIME** | head 1's time, **5 ms to 2.7 s**, in 256 steps of 2.5 %. It glides as GLIDE says. **Shift + TIME**: a jump, no glide. Below ~20 ms with FEEDBACK: a ringing comb |
| **FEEDBACK** | 0 to 115 %. Past ~100 % the echo sustains itself; saturation holds it, it never runs away |
| **DRIVE** | pushes the input into the tape, and wears the tape with it: the wobble is always there a little, and grows with the saturation. The last quarter goes a lot further |
| **MIX** | 0 = dry only (the sound untouched), 64 = dry and echo, 127 = echo only |
| **LP / HP** | filters inside the loop: each echo darker / thinner than the one before. `off` at the ends |
| **HEADS** | 1, 2 or 3 heads at 1, 2 and 3 × TIME (like a Space Echo); the 2.79 s tape is shared |
| **GLIDE** | `jump`, or how fast the tape changes speed, ~30 ms to 2 s per octave. The tape has inertia and never runs backwards |

**Click 2**: TIME in milliseconds, or `beat`, from 1/128 to a bar. The echo follows the tempo, at the pace GLIDE sets. A note too long for the tape is halved, so it stays in time.

**Cost:** about 60,000 cycles, very little when nothing sounds. It uses about 500 KB of memory for each place it plays at.

## Credits

The idea of the variable-speed loop and of the MIX law comes from Airwindows TapeDelay2 (Chris Johnson, MIT): the
idea, none of its code.
