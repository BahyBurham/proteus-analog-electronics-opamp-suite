# Operational Amplifier & Analog Signal Conditioning Simulation Suite (`Proteus 8 Professional`)

![EDA](https://img.shields.io/badge/EDA-Proteus_8_Professional-1D4ED8?style=flat-square)
![Circuits](https://img.shields.io/badge/Circuits-LM741_Op--Amp_%7C_Diode_Clippers_%7C_Signal_Conditioning-10B981?style=flat-square)
![Analysis](https://img.shields.io/badge/Instrumentation-4--Channel_Digital_Oscilloscope-F59E0B?style=flat-square)

> **Author:** Bahy Burham — *Department of Mechatronics Engineering, Sakarya University of Applied Sciences (SUBÜ)*

---

## Overview

Analog signal conditioning—amplification, impedance buffering, level shifting, and waveform clipping—is essential between raw mechatronic transducers (such as `ACS712` current sensors, strain gauges, or tachometers) and `3.3V / 5V` microcontroller ADCs.

This repository archives **interactive Proteus 8 Professional SPICE schematics (`.pdsprj`)** and **4-channel Digital Oscilloscope measurements** covering **`LM741` operational amplifier topologies** and **nonlinear diode clipping/rectification networks**.

---

## Key Simulated Topologies & Oscilloscope Verification

### 1. `LM741` Inverting Amplifier ($A_v = -R_F / R_1 = -10\text{k}\Omega / 1\text{k}\Omega = -10$)
- **Excitation:** `1 V` peak, `1 kHz` sinusoidal input (`VSINE`).
- **Verification:** `180°` phase inversion and linear gain scaling up to `±12 V` rail saturation limits.

### 2. `LM741` Non-Inverting Amplifier ($A_v = 1 + R_F / R_1 = +11$)
- **Excitation:** `1 V` peak, `1 kHz` sinusoidal input (`VSINE`).
- **Verification:** Zero phase shift (`0°`) high-input-impedance amplification.

| Inverting Amplifier (`1 kHz` Digital Oscilloscope) | Non-Inverting Amplifier (`1 kHz` Digital Oscilloscope) |
| :---: | :---: |
| <img src="./assets/inverting_amp_1khz_oscilloscope.png" width="450" /> | <img src="./assets/non_inverting_amp_1khz_oscilloscope.png" width="450" /> |

### 3. Unity-Gain Voltage Follower / Impedance Buffer ($A_v = +1$) Across Multi-Waveform Inputs
Tested under three distinct sensor-interfacing regimes to verify slew-rate tracking, zero steady-state offset, and high-input / low-output impedance isolation:
- **AC Sinusoidal Tracking:** `5 V` amplitude, `1 kHz` `VSINE`.
- **Fast Square-Pulse Transient Tracking:** `2 V` pulse, `0.5 ms` pulse width, `1 ms` period (`50%` duty `1 kHz` `VPULSE`).
- **DC Reference Buffering:** `10 VDC` constant excitation.

| `5 V, 1 kHz` Sine Buffer Tracking | `2 V, 0.5 ms` Pulse Slew-Rate Tracking |
| :---: | :---: |
| <img src="./assets/voltage_follower_sine_5v_1khz.jpg" width="450" /> | <img src="./assets/voltage_follower_pulse_2v.jpg" width="450" /> |

### 4. Nonlinear Diode Wave-Shaping & Clipping Networks (`Deney 2–4`)

| Diode Clipper Circuit Configuration 1 | Diode Clipper Circuit Configuration 2 |
| :---: | :---: |
| <img src="./assets/diode_clipper_circuit_1.png" width="450" /> | <img src="./assets/diode_clipper_circuit_2.png" width="450" /> |

---

## Repository Structure

```text
proteus-analog-electronics-opamp-suite/
├── circuits_proteus/          # Native Proteus 8 Professional (.pdsprj) schematics (Deney 2 .. Deney 5.3)
├── docs/
│   └── OpAmp_Signal_Conditioning_Report.pdf
├── assets/                    # Multi-channel Digital Oscilloscope & schematic captures
└── README.md
```
