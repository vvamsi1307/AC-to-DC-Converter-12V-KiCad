# 12 V AC-to-DC Converter (KiCad)

A full-wave **12 V AC to DC power board** with a bridge rectifier, a bulk filter capacitor and an output indicator, designed end to end in KiCad.

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white) ![Power](https://img.shields.io/badge/Power-Electronics-e8590c?style=for-the-badge) ![Gerbers](https://img.shields.io/badge/Gerbers-ready-2ea043?style=for-the-badge)

<p align="center"><img src="pictures/Screenshot%202026-02-25%20105927.png" width="75%" alt="3D render of the AC-DC converter"></p>

## Circuit

```mermaid
flowchart LR
  IN[12 V AC<br/>screw terminal] --> BR[4 × 1N4007<br/>bridge rectifier] --> C[1000 µF<br/>filter capacitor] --> OUT[DC output<br/>screw terminal]
  C --> LED[LED + resistor<br/>power indicator]
```

| Part | Value / type | Role |
|---|---|---|
| D1–D4 | 1N4007 | Full-wave bridge rectifier |
| C1 | 1000 µF | Ripple filtering |
| R1, R2 | 10 kΩ, 2.2 kΩ | Indicator / output resistors |
| D5 | LED | Output indicator |
| J1, J2 | Screw terminals | AC in, DC out |

## Gallery

| Schematic | Layout | Copper |
|---|---|---|
| <img src="pictures/Screenshot%202026-02-25%20104011.png"> | <img src="pictures/Screenshot%202026-02-25%20105857.png"> | <img src="pictures/Screenshot%202026-02-25%20110122.png"> |

## Files
The schematic PDF and the plotted copper, mask and silkscreen layers (`*.pdf`) are in the repo root. Screenshots are in `pictures/`.

---

<sub>Designed and built by <b>Veerapalli Vamsi</b> · Embedded Systems &amp; PCB Design · <a href="https://www.linkedin.com/in/veerapallivamsi">LinkedIn</a> · <a href="https://github.com/vvamsi1307">GitHub</a> · <a href="mailto:v.vamsi1307@gmail.com">Email</a></sub>
