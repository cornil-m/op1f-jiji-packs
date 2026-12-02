# The gestures every effect shares

An effect shows up in the unit's own list: **shift + T3** on a synth or drum sound, and on the mixer for the master. With fx train it's also on
the wagons: turn a wagon's knob to pick an effect, tap the knob to open its page.

| Gesture | What it does |
| --- | --- |
| **turn** | changes a setting |
| **shift + turn** | a fine step. On some settings it jumps to the next stop instead: the page says so |
| **press and turn** | eight times faster |
| **click knob 1** | the next row of the page |
| **shift + click knob 1** | the next wagon's page, in fx train |
| **click knobs 2 to 4** | what the effect's page says |
| **T3** | switches the effect on and off when you let the key go. On a wagon's page it goes back to the train |
| **T3 + T4** | opens the macros, from anywhere |

- The **first row** holds the four settings the unit's LFOs can aim at, in the order of the knobs' colours.
- All the settings are kept with the sound, with our base, unless the page says otherwise.
- The page shows each value as you hear it, so it moves when an LFO or a macro moves it.
- Effects fade in and out in about 10 ms when you switch or change them.

**Cost** is given in cycles a block. A block lasts 1.45 ms and has about 580,000 cycles for everything the unit does.
