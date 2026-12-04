# Double Balanced Gilbert Cell IQ Mixer

A fully differential, double-balanced Gilbert cell mixer with I and Q outputs for a direct-conversion receiver, in IBM 130 nm CMOS. The RF input is 3.45 to 3.55 GHz with the LO at 3.5 GHz. A one-pole load sets the 10 MHz baseband, with at most 1 dB droop at the band edge. IIP2 is simulated with a 0.5 % systematic mismatch between the two halves of the circuit.

In the second part the mixer is cascaded with the [LNA](../Differential%20Cascode%20Low%20Noise%20Amplifier), and the overall gain, NF and IIP3 are compared with hand calculations.

## Schematics

Mixer core: RF transconductor pair, LO switching quad and RC load.

![](images/gilbert%20cell%20mixer%20schematic.png)

LNA and mixer testbench, with the LNA driving the I and Q mixers:

![](images/lna%20mixer%20testbench.png)

## Results

| Conversion gain across baseband | Integrated SSB noise figure |
|---|---|
| ![](images/conversion%20gain.png) | ![](images/noise%20figure.png) |

| IIP3 | IIP2 with 0.5 % mismatch |
|---|---|
| ![](images/iip3.png) | ![](images/iip2.png) |

| Metric | Spec | Simulated |
|---|---|---|
| Conversion gain (f_RF = f_LO) | > 20 dB | 22.02 dB |
| Conversion gain (f_RF = f_LO + 10 MHz) | > 20 dB | 21.3 dB |
| SSB NF, 1 kHz to 10 MHz | ≤ 12 dB | 8.55 dB |
| IIP2 | ≥ +20 dBm | +42.15 dBm |
| IIP3 | ≥ −5 dBm | +1.52 dBm |
| DC power | Minimize | 876 µW, plus 165 µW bias |

| LNA + mixer cascade (f_LO = 3.5 GHz) | Expected | Simulated |
|---|---|---|
| Conversion gain | 43.11 dB | 54.12 dB |
| Noise figure | 1.55 dB | 1.41 dB |

The simulated cascade IIP3 is −16.51 dBm, extrapolated from a −60 dBm input.

## Files

| Path | Contents |
|---|---|
| `Simulation/mixer` | Mixer schematic and symbol |
| `Simulation/tb_mixer` | Mixer testbench, with Maestro setups for gain/linearity and noise |
| `Simulation/tb_lna_mixer` | LNA and mixer cascade testbench |
| `Report.pdf` | Full report, including hand calculations |
| `Problem Statement.pdf`, `Help Document.pdf` | Project specification and course help document |
