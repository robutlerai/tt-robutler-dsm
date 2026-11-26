## How it works

A second-order switched-capacitor delta-sigma modulator for audio-band signals, with a 1-bit output. The analog input
`ua[0]` (VIN) is sampled against the internal common-mode reference, which is brought out on `ua[1]` (VCM) for
measurement and decoupling. Two switched-capacitor integrators, a clocked comparator and a non-overlapping clock
generator make the loop; a bias generator and a reference ladder set the operating points.

The modulator runs from `clk` (design value 1.024 MHz) and gives one output bit per clock on `uo[0]` (BITSTREAM).
`uo[1]` (STROBE) and `uo[2]` (RAW_BIT) are timing and diagnostic outputs of the modulator core.

Controls: `ui[1]` POWER_UP enables the analog core, `ui[0]` DITHER_EN enables dither, and `ui[2]` INPUT_SHORT
connects the input to VCM for an offset and noise-floor measurement.

## How to test

1. Supply the tile, hold `rst_n` low, set POWER_UP high and give `clk` at 1.024 MHz.
2. Release reset. Bias `ua[0]` at VCM (read it on `ua[1]`, about VDD/2) through a series resistor and add a
   sine wave of up to about half the supply span, below 4 kHz.
3. Record `uo[0]` once per clock. A decimation filter (for example a sinc3 followed by a low-pass FIR, down to
   8 kHz) recovers the signal; the density of ones follows the input.
4. With INPUT_SHORT high the decimated output gives the offset and the noise floor.

## External hardware

A signal source with a DC bias near VCM, a decoupling capacitor on `ua[1]`, and a logic analyser or FPGA to capture
the bitstream and decimate it.
