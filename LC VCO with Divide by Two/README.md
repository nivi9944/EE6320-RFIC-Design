# LC VCO with Divide by Two

A fully differential LC VCO at 6.9 to 7.1 GHz followed by a divide-by-two that gives 0°, 90°, 180° and 270° LO signals at 3.45 to 3.55 GHz for the [IQ mixer](../Double%20Balanced%20Gilbert%20Cell%20IQ%20Mixer). Built in IBM 130 nm CMOS with at most two inductors.

The tank is tuned two ways. A 5-bit binary-weighted capacitor bank (5, 10, 20, 40 and 80 fF) does coarse tuning, and a MOS varactor driven by Vc from 0 to 1.2 V does fine tuning. A tail LC filter and an RC low-pass on the bias reduce noise from the tail current source. The divider is two cross-coupled latches, followed by self-biased inverter buffers.

## Schematics

VCO with the cross-coupled pair, capacitor bank, varactors and tail filter:

![](images/vco%20schematic.png)

Divider latch:

![](images/divider%20latch%20schematic.png)

## Results

| Tuning curves for all coarse codes | Phase noise at 3.5 GHz |
|---|---|
| ![](images/tuning%20curves.png) | ![](images/phase%20noise.png) |

| Start-up transient | Quadrature divider outputs |
|---|---|
| ![](images/startup%20transient.png) | ![](images/quadrature%20divider%20outputs.png) |

| Metric | Spec | Simulated |
|---|---|---|
| Differential amplitude (Vpp/2) | ≥ 1.2 V | 1.33 to 1.35 V |
| Phase noise at 1 MHz | −122 dBc/Hz | −123.4 to −124.0 dBc/Hz |
| Phase noise at 20 MHz | −154 dBc/Hz | −145.0 to −145.3 dBc/Hz (not met) |
| Tuning range | 200 MHz | 446.8 MHz |
| Average K_VCO | 70 MHz/V | 69.4 MHz/V (35 % variation) |
| Power | Minimize | 32.0 mW, plus 510 µA bias |

## Files

| Path | Contents |
|---|---|
| `Simulation/vco` | VCO and divider schematic with Maestro setup |
| `Report.pdf` | Full report, including the design procedure |
| `Problem Statement.pdf`, `Help Document.pdf` | Project specification and course help document |
