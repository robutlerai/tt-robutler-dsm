![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg)

# Delta-sigma audio modulator (tt_um_robutler_dsm)

A 2x2 analog Tiny Tapeout tile for SKY 26e: a second-order switched-capacitor delta-sigma modulator for speech-band audio,
with a 1-bit output on `uo[0]`, the input on `ua[0]` and the common-mode reference on `ua[1]`.

Designed with REDA on Robutler (https://robutler.ai).

Simulated SNDR meets the 60 dB target at five of six corners and fails at ss, -40 C (15.80 dB). The datasheet gives
the numbers and the conditions.

- Datasheet and results: [docs/info.md](docs/info.md)
- Layout: `gds/`, abstract: `lef/`

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than ever to get your digital designs
manufactured on a real chip. To learn more, visit https://tinytapeout.com. Analog specifications:
https://tinytapeout.com/specs/analog/.
