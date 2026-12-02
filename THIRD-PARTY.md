# Third parties

## open-field and open-field-packs

`base.pack`, `fx train.pack` and `lfo.pack` are [open-field](https://github.com/LaP0573/open-field)'s base (release 0.34, commit 185deda) and
[open-field-packs](https://github.com/LaP0573/open-field-packs)' fx train 24 and lfo 13 (commit 33f4e77), **changed by us** ([what we changed](manual/install.md#what-our-three-packs-change)).
Our other packs are built with open-field's tools and headers.

```text
MIT License

Copyright (c) 2026 open-field contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Ideas and published methods

Ideas and algorithms, rewritten for this unit, except where it says that code is used.

- **Airwindows** (Chris Johnson, MIT, <https://github.com/airwindows/airwindows>): STRIP's saturation and slew limiter follow Channel4's algorithm, rewritten in whole numbers. DRIVE's curves descend from
  Airwindows by way of the author's own DRIVE FILTER MK2. TAPEECHO's variable-speed loop is an idea from TapeDelay2.
- **octabam / SPECTRUM** (Sam Banks, MIT, <https://github.com/sambanks/octabam>), itself after **audiojs/filter** (Dmitry Iv, MIT, <https://github.com/audiojs/filter>): OTA's and FILTER's
  state-variable filter comes from there, by way of the author's DRIVE FILTER MK2, rewritten in whole numbers.
- **fx-wagons** (hasis, MIT): a one-line multiplication in our shared header, which PRISM includes, and the header that lets an effect sit on a wagon.
- **sidechain**, in open-field-packs (MIT, above): how FDBK reads a tape track.
- **Mutable Instruments Rings** (Émilie Gillet, MIT): the principles of RESO's modes.
- **Andrew Simper (Cytomic) and Vadim Zavalishin**: the published method of the filters in PRISM, OTA and FILTER.
- **Olli Niemitalo**: the published 90° network of FREQSHIFT.
- **Välimäki, Salmi, Bilbao, Schlecht, Zicarelli, Clayton** (JAES, 2026): the method of TXTRD.

The same MIT licence text as open-field's, above, also covers these, with their own notices:

```text
Copyright (c) 2026 Sam Banks          (octabam)
Copyright (c) Dmitry Iv               (audiojs/filter)
Copyright (c) 2026 hasis              (fx-wagons)
```

Airwindows' licence:

```text
MIT License

Copyright (c) 2018 Chris Johnson

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Names of other instruments only say what a setting reminds us of. Nobody named here has endorsed these packs.
