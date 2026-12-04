# Differential Power Amplifier

A differential cascode power amplifier for 3.45 to 3.55 GHz in IBM 130 nm CMOS, using at most two inductors and driving a 50 Ω load.

With a 1.2 V supply the amplifier could not reach +13 dBm into 50 Ω, so a matching network transforms the load to a lower impedance. The matching network was tuned on its own at 3.5 GHz first. Once P1dB was met, the AM-PM deviation was still above 3°. Raising the current fixed AM-PM but pushed devices into non-linear operation and lowered P1dB. The final design balances the two through the cascode device widths and bias current.

## Schematics

PA core with the cascode devices and drain inductors:

![](images/pa%20schematic.png)

Testbench with input and output baluns and the matching network:

![](images/pa%20testbench.png)

## Results

| Output P1dB at 3.5 GHz | AM-PM deviation at 3.5 GHz |
|---|---|
| ![](images/output%20p1db.png) | ![](images/am%20pm%20deviation.png) |

| Metric | Spec | 3450 MHz | 3500 MHz | 3550 MHz |
|---|---|---|---|---|
| Output P1dB | ≥ +13 dBm | 13.42 dBm | 13.51 dBm | 13.60 dBm |
| AM-PM at P1dB | ≤ 3° | 1.68° | 1.40° | 1.10° |
| Voltage gain, gate to drain | ≥ 2 V/V | 6.42 V/V | 6.52 V/V | 6.63 V/V |

DC power is 101.1 mW, plus 13.2 µW for bias. The amplifier devices are 925 µm / 120 nm, with a 7 nH drain inductor on each side.

## Files

| Path | Contents |
|---|---|
| `Simulation/pa` | PA schematic, symbol and Maestro setup |
| `Simulation/tb_pa` | Testbench with Maestro setup |
| `Report.pdf` | Full report |
| `Problem Statement.pdf`, `Help Document.pdf` | Project specification and course help document |
