# 5T Operational Transconductance Amplifier (OTA)

![Technology](https://img.shields.io/badge/Technology-gpdk180%20180nm-green)
![Tool](https://img.shields.io/badge/Tool-Cadence%20Virtuoso-blue)
![Simulator](https://img.shields.io/badge/Simulator-ADE%20L%20Spectre-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Stability](https://img.shields.io/badge/Stability-Fully%20Stable-brightgreen)

A **5-Transistor Operational Transconductance Amplifier (OTA)** designed and simulated in Cadence Virtuoso using **gpdk180 (180nm)** technology. The design achieves high GBW, excellent slew rate, strong CMRR and PSRR, and is verified to be a fully stable system with all poles on the Left Half Plane (LHP).

---

## Specifications

| Parameter | Value |
|-----------|-------|
| Supply Voltage (VDD) | 1.8V |
| Technology Node | gpdk180 (180nm) |
| Topology | 5T OTA |
| Open Loop Gain | **47 dB** |
| CMRR | **76 dB** |
| PSRR | **-90 dB** |
| Phase Margin | **72.74°** |
| Gain Bandwidth Product (GBW) | **156 MHz** |
| Slew Rate | **100 V/µs** |
| Stability | ✅ Fully Stable — All poles in LHP |
| Simulator | Spectre (ADE L) |

---

## Design Overview

A **5T OTA** is a simple yet efficient transconductance amplifier consisting of 5 transistors:

```
        VDD
         │
    ┌────┴────┐
   M3        M4   ← Current Mirror Load (PMOS)
    │         │
    ├── M1  M2 ┤  ← Differential Input Pair (NMOS)
    │         │
    └────┬────┘
        M5        ← Tail Current Source
         │
        GND
```

- **M1, M2** — NMOS differential input pair
- **M3, M4** — PMOS current mirror active load
- **M5** — Tail current source setting the bias current
- **High GBW** of 156 MHz achieved through optimized transistor sizing
- **Slew Rate** of 100 V/µs ensures fast large signal response

---

## Simulations Performed

| Analysis | Purpose |
|----------|---------|
| **AC Analysis** | Open loop gain, GBW, Phase Margin, CMRR, PSRR |
| **DC Analysis** | Bias point verification, transistor operating region check |
| **Pole-Zero (PZ)** | Full stability analysis — all poles confirmed in LHP |

---

## Simulation Results

### AC Response — Gain & Phase
![AC Response](simulations/Gain.png)

Open loop gain of **47 dB** with GBW of **156 MHz** and phase margin of **72.74°**.

### CMRR
![CMRR](simulations/CMRR.png)

Common Mode Rejection Ratio of **76 dB** confirming strong rejection of common mode signals.

### PSRR
![PSRR](simulations/PSRR.png)

Power Supply Rejection Ratio of **-90 dB** confirming excellent rejection of supply noise.

### Pole-Zero Analysis
![Pole Zero](simulations/PZ.png)

All poles confirmed on the **Left Half Plane** — fully stable system.

### DC Operating Point
![DC](simulations/DC.png)

All transistors verified in saturation region at correct bias point.

---

## Key Results Summary

| Parameter | Value | Status |
|-----------|-------|--------|
| Open Loop Gain | 47 dB | ✅ |
| CMRR | 76 dB | ✅ |
| PSRR | -90 dB | ✅ Excellent |
| Phase Margin | 72.74° | ✅ |
| GBW | 156 MHz | ✅ High Speed |
| Slew Rate | 100 V/µs | ✅ |
| Stability | All poles in LHP | ✅ Fully Stable |

---

## Comparison — 5T OTA vs Two-Stage OPAMP

| Parameter | 5T OTA | Two-Stage OPAMP |
|-----------|--------|-----------------|
| Gain | 47 dB | 82 dB |
| GBW | 156 MHz | 30 MHz |
| Phase Margin | 72.74° | 146° |
| CMRR | 76 dB | 76 dB |
| PSRR | -90 dB | -70 dB |
| Slew Rate | 100 V/µs | — |
| Complexity | Low (5T) | Higher |

> The 5T OTA trades gain for significantly higher GBW and slew rate — ideal for high speed applications.

---

## Design Notes

- **5T topology** chosen for simplicity, low power, and high speed operation
- High GBW of **156 MHz** makes it suitable for high frequency analog applications
- Phase margin of **72.74°** ensures stable closed loop operation
- PSRR of **-90 dB** is excellent — strong immunity to supply noise
- All poles confirmed on **Left Half Plane** via PZ analysis — unconditionally stable
- Simulated using **Spectre** via **ADE L** in Cadence Virtuoso

---

## Future Improvements

- [ ] Transient step response simulation
- [ ] Process corner analysis (TT, FF, SS, SF, FS)
- [ ] Monte Carlo analysis for offset and mismatch
- [ ] Noise analysis
- [ ] Power consumption analysis
