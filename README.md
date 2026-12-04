# EE6320: RFIC Design

Four Cadence design projects in the IBM 130 nm CMOS process (VDD = 1.2 V). Together they build the blocks of a 3.5 GHz direct-conversion transceiver: an LNA, an IQ mixer, an LC VCO with a quadrature divider for the LO, and a power amplifier. All inductors carry a parallel resistor for Q = 20 at 3.5 GHz, so none of them are ideal.

| Project | Specs | Result |
|---|---|---|
| [Differential Cascode Low Noise Amplifier](Differential%20Cascode%20Low%20Noise%20Amplifier) | 3.45 to 3.55 GHz, gain ≥ 20 dB, NF ≤ 2 dB, IIP3 ≥ −10 dBm | 20.6 to 21.1 dB gain, 1.47 dB NF, −1.8 dBm IIP3, 5.16 mW |
| [Double Balanced Gilbert Cell IQ Mixer](Double%20Balanced%20Gilbert%20Cell%20IQ%20Mixer) | Gain > 20 dB, SSB NF ≤ 12 dB, IIP2 ≥ +20 dBm, IIP3 ≥ −5 dBm | 22.0 dB gain, 8.55 dB NF, +42.2 dBm IIP2, +1.5 dBm IIP3, 0.88 mW |
| [LC VCO with Divide by Two](LC%20VCO%20with%20Divide%20by%20Two) | 6.9 to 7.1 GHz VCO, 3.45 to 3.55 GHz IQ LO, −122 dBc/Hz at 1 MHz | 447 MHz tuning range, −123.8 dBc/Hz at 1 MHz, 69.4 MHz/V K_VCO |
| [Differential Power Amplifier](Differential%20Power%20Amplifier) | Output P1dB ≥ +13 dBm, AM-PM ≤ 3° at P1dB, gain ≥ 2 V/V | +13.5 dBm P1dB, 1.4° AM-PM, 6.5 V/V gain |

## Layout

```
<project>/
├── README.md               overview with the main schematics and plots
├── Problem Statement.pdf   project specification
├── Help Document.pdf       course help document for the project
├── Report.pdf              full report with hand calculations
├── images/                 figures used in the README
└── Simulation/             Cadence cells (schematic, symbol, Maestro setup)
```

Simulation results are not included; re-running the Maestro setups regenerates them. The cells come from a library named `ee6320_2026`, so create a library with that name (or remap it) before opening them.
