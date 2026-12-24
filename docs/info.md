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

## Results

Designed with REDA on Robutler (https://robutler.ai). Layout, routing and extraction are REDA's, on sky130A,
except the Tiny Tapeout precheck, which is Tiny Tapeout's own.

| Check | Result |
|---|---|
| Tiny Tapeout precheck (tt-support-tools 21568ef7, and the GitHub action) | pass: 17 checks, 0 failures, 0 errors |
| DRC | Magic full DRC 0; KLayout FEOL, BEOL and off-grid 0; latch-up rules LU.2, LU.2.1, LU.3: 0 |
| LVS | No match: values differ. The published layout was compared on 23 December with our own reference netlist of 12 November: no difference in the wiring was found. Five resistors are higher in the layout than in the reference, two of them by about 10 % and three by about 1 %: they are drawn as several pieces in series, and the reference counts one. The layout also has two more dummy transistors, tied to ground on every terminal. The simulations used the resistors as drawn. |

Modulator performance, post-layout transient simulation (ngspice), 1 kHz tone at -6 dBFS, 1.024 MHz clock, the last
4,096 clocks analysed with a Hann window, signal band 0 to 4 kHz. Target: SNDR of at least 60 dB at every corner.

Simulated from a netlist extracted from the layout on 12 November. Its devices and wiring match the published layout; the
wire capacitances were not compared. The simulation has wire capacitance but no wire resistance, no noise of transistors
and resistors, and not the transistors' distances to the diffusion edge; dither is off. The figures therefore show quantisation noise, distortion and the solver's own error; a chip's SNR can be expected to be
lower. All six runs use changed resistor models: the voltage across a resistor is limited to 10 V in their equations.

| Corner | Temperature | Supply | SNDR | SNR | ENOB | Result |
|---|---|---|---|---|---|---|
| tt | 27 C | 1.80 V | 81.17 dB | 87.81 dB | 13.19 bit | pass |
| ss | 27 C | 1.80 V | 79.64 dB | 92.03 dB | 12.94 bit | pass |
| ss | 125 C | 1.62 V | 80.61 dB | 87.17 dB | 13.10 bit | pass |
| ff | 125 C | 1.98 V | 84.76 dB | 97.75 dB | 13.79 bit | pass |
| ff | -40 C | 1.98 V | 83.08 dB | 87.67 dB | 13.51 bit | pass |
| ss | -40 C | 1.62 V | 15.80 dB | 73.02 dB | 2.33 bit | **fail** |

The ff, -40 C row is being simulated again on another machine, with the foundry's own resistor models. The result is
expected at the end of December. Three earlier runs of this corner gave no usable result. One started from voltages the
circuit cannot have. In one, the simulation jumped after 93 us to a state the circuit cannot have; a repeat of that moment
shows about 3,000 V inside a 1.98 V circuit. What set that off is not known. One stopped after 16 us.

**The ss, -40 C corner fails.** The loop compresses: for a 0.50 FS input the output tone is 0.385 FS (the passing
corners give 0.496 to 0.497 FS), and the second harmonic is about -16.5 dB relative to the tone. A repeat with
the foundry's standard models gives 15.79 dB, the run in the table 15.80 dB. The cause is not yet known. The passing corners were simulated at a relative tolerance of 5e-4.

## Figures

![sndr by corner](images/sndr-by-corner.svg)

*SNDR and SNR per corner, from the table above (post-layout ngspice, 1 kHz at -6 dBFS, 4,096-point analysis, band 0 to 4 kHz). The dashed line is the 60 dB target.*

![spectrum pass vs ss cold](images/spectrum-pass-vs-ss-cold.svg)

*Output spectrum of the 1-bit stream at tt, 27 C, 1.80 V (left, SNDR 81.17 dB) and ss, -40 C, 1.62 V (right, SNDR 15.80 dB): the last 4,096 bits of each post-layout ngspice run, Hann window, 250 Hz bins. At ss, -40 C the harmonics HD2 and HD3 stand inside the 0 to 4 kHz band.*

![bitstream excerpt](images/bitstream-excerpt.svg)

*The first 256 of the 4,096 analysed bits of the same two runs (1.024 MHz clock).*
