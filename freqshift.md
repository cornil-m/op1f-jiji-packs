# FREQSHIFT

A frequency shifter: every frequency of the sound moves up or down by the same number of Hz. Metallic, inharmonic, and
with feedback, endless barber-pole spirals.

## The page

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **shift** | FREQ | TIME | FEEDBACK | MIX |
| **tone** | TONE | WOW | STEREO | WOW RATE |

| Setting | What it does |
| --- | --- |
| **FREQ** | -2 kHz to +2 kHz, 0 in the middle (left goes down, right goes up) |
| **TIME** | `off`, or an echo of 5 to 600 ms in the loop, after the old bucket-brigade delays |
| **FEEDBACK** | sends the shifted sound back in. With an echo, each repeat is shifted once more: it climbs or sinks |
| **MIX** | 0 = the sound untouched |
| **TONE** | how bright the echo is: lower, and each repeat is darker |
| **WOW**, **WOW RATE** | the echo's time sways, by up to 3 %, 0.05 to 8 times a second |
| **STEREO** | the right channel shifts the other way |

**Click 2**: TIME in milliseconds, or `beat`, from 1/128 to a quarter note. A note too long for the delay is halved.

**Cost:** about 53,000 cycles with the echo.

## Credits

The classic two-path frequency shifter, with Olli Niemitalo's published 90° all-pass network (public coefficients).
