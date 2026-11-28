<div align="center">
# ⚡ ArduCore

### My Own Arduino Development Board

<img src="assets/ArduCore_Banner.png" alt="ArduCore Banner" width="900">
</div>
---

### So Why did I make a PCB named ArduCore?

I wanted to go one step deeper.

> Instead of using a ready-made Arduino board, I designed the **microcontroller circuit, power section, reset circuit, clock circuit, headers, and PCB layout myself**.
> I wanted my own Arduino Devboard so made this project 

---
### Schematic

<img src="assets/ArduCore_Schematics.png" alt="ArduCore Schematic" width="850">
<br><br>

### PCB Layout

<img src="assets/ArduCore_PCB.png" alt="ArduCore PCB Layout" width="850">
<br><br>

### 3D PCB View

<img src="assets/ArduCore_3D_PCB.png" alt="ArduCore 3D PCB" width="850">
</div>
---
## Programming

### Arduino ISP
ArduCore does **not** contain a dedicated USB-to-Serial programmer.
> Instead, another Arduino can be used as an **ISP programmer**.

```bash
┌───────────────────────┐
│   Arduino Programmer  │
│                       │
│     ArduinoISP        │
└───────────┬───────────┘
            │
            │ ISP
            │
            ▼
┌───────────────────────┐
│       ArduCore        │
│                       │
│     ATmega328P        │
└───────────────────────┘
```

### Detailed instructions:
[`Programming ArduCore with Arduino ISP`](documentation/Arduino-ISP.md)

---

## 🎥 Project Demo

Yet to be implemented 

---

## Manufacturing
Manufacturing files are available in:

```bash
production/gerbers/
```

### Gerber Package
[`ArduCore-Gerbers.zip`](production/gerbers/ArduCore-Gerbers.zip)

---

## Bill of Materials
The complete component list is maintained in:

```bash
production/bom/
```
### BOM
[`ArduCore-BOM.csv`](production/bom/ArduCore-BOM.csv)

---

## Tools I Used
1. Kicad
2. Arduino IDE
4. Github
