# Differential Cascode Low Noise Amplifier

A differential cascoded common-source LNA with inductive degeneration for 3.45 to 3.55 GHz, in IBM 130 nm CMOS. The input matches a 100 Ω differential source through an ideal balun, and each output drives a 200 fF load that stands in for the mixer input. The gate inductor is treated as off-chip with Q = 50. Every other inductor has Q = 20.

The design started from the drain inductor that resonates with the load at 3.5 GHz. A bias point on the g_m vs V_GS curve then fixed g_m and C_gs, and those set the input-matching inductors L_g and L_s.

## Testbench

![](images/lna%20testbench.png)

The balun splits a 50 Ω single-ended port into two 50 Ω ports to drive the LNA. This testbench gives S11, NF and IIP3; a second one measures voltage gain.

## Results

| Voltage gain | S11 |
|---|---|
| ![](images/voltage%20gain.png) | ![](images/s11.png) |

| Noise figure | IIP3 (tones at 3.5 and 3.501 GHz) |
|---|---|
| ![](images/noise%20figure.png) | ![](images/iip3.png) |

| Metric | Spec | Simulated |
|---|---|---|
| Worst S11 in band | < −10 dB | −20.1 dB |
| Band with S11 < −10 dB | 3450 to 3550 MHz | 3369 to 3557 MHz |
| Voltage gain | ≥ 20 dB | 20.57 to 21.15 dB |
| Gain flatness | ≤ 1 dB | 0.58 dB |
| Noise figure | ≤ 2 dB | 1.46 to 1.47 dB |
| IIP3 | ≥ −10 dBm | −1.81 dBm |
| DC power | Minimize | 5.16 mW, plus 5.7 µW bias |

Main component values (one side): L_g = 29.82 nH, L_s = 104 pH, L_d = 8.5 nH, input devices W/L = 35 µm / 120 nm.

## Files

| Path | Contents |
|---|---|
| `Simulation/lna` | LNA schematic and symbol |
| `Simulation/tb_lna` | Testbench with Maestro setup |
| `Report.pdf` | Full report, including hand calculations |
| `Problem Statement.pdf`, `Help Document.pdf` | Project specification and course help document |
