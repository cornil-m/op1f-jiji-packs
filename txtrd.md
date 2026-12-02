# TXTRD

Takes the sound apart into frequencies, multiplies the **phase** of each, and puts it back together. It goes from a whisper to a smear to backwards.

After *Phase-Scaling Effects Using Giant FFT*, Välimäki, Salmi, Bilbao, Schlecht, Zicarelli and Clayton, J. Audio Eng. Soc. 74(7/8), 2026,
[doi 10.17743/jaes.2026.0280](https://doi.org/10.17743/jaes.2026.0280). The code is ours.

| Row (click 1) | Knob 1 | Knob 2 | Knob 3 | Knob 4 |
| --- | --- | --- | --- | --- |
| **main** | PHASE | PITCH, ±48 semitones | SIZE, 0.02 to 3 s | MIX |
| **more** | BLUR | POS | FDBK | WIDTH |

- **PHASE** is the heart. **1** leaves the sound as it is (a little later), 0.8 to 0.95 whispers, 0 mirrors each grain in time, 2 stretches it, -1 plays it backwards. It goes from -8 to 8.
- **Shift + PITCH** goes by thirds, fifths and octaves.
- **Click 2**: `hi` or `lo`. `lo` costs less, allows the longest SIZE, and keeps nothing above about 10 kHz.
- **Click 3**: SIZE in seconds, or on the tempo.
- **Click 4**: freeze. The last grain goes round without a seam.
- **BLUR** keeps some of the grain before, **POS** moves where the grain is read, **FDBK** sends the output back in, and **WIDTH** makes it stereo.

`hi`/`lo` and seconds/tempo are the same for all sounds. Freeze isn't kept.

**Cost:** 63,000 to 79,000 cycles on average, with peaks well above: a heavy one, so don't put two in a train. It uses about 2.5 MB of memory for each place it plays at.
