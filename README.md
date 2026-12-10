# 4.7V Zener Diode Voltage Regulator — PCB Design & Hardware Prototype

![Course](https://img.shields.io/badge/Course-ECE%203773%20Circuits%20Lab-crimson)
![Tools](https://img.shields.io/badge/EDA-NI%20Multisim%20%26%20Ultiboard-blue)
![Status](https://img.shields.io/badge/Hardware-Verified%20%26%20Tested-brightgreen)

## Overview
This repository contains the theoretical design calculations, NI Multisim simulation files, NI Ultiboard 2-layer PCB layout, and physical hardware test results for a **4.7 V Zener Diode Shunt Voltage Regulator** developed for **ECE 3773 (Electrical/Computer Engineering Circuits Lab)** at the University of Oklahoma.

The objective of this project is to maintain a stable output voltage within **4.4 V to 5.0 V** across a $10\text{ k}\Omega$ load while the unregulated DC input fluctuates between **7 V, 8 V, and 10 V**, keeping series resistor power dissipation safely below the **0.25 W** component rating.

---

## Circuit Architecture & Design Calculations

### 1. Operating Principle
When reverse-biased above its breakdown voltage ($V_Z = 4.7\text{ V}$), the **1N5230B** Zener diode clamps the parallel load voltage at approximately $4.7\text{ V}$. A series current-limiting resistor ($R_s$) absorbs the excess voltage drop ($V_{in} - V_Z$) and limits current so neither the Zener diode nor the resistor exceeds thermal limits.

### 2. Series Resistor ($R_s$) Sizing
Given:
* **Target Regulated Output ($V_Z$):** $4.7\text{ V}$
* **Load Resistance ($R_{Load}$):** $10\text{ k}\Omega$
* **Input Voltage Range ($V_{in}$):** $7\text{ V},\ 8\text{ V},\ 10\text{ V}$
* **Zener Current Operating Window ($I_Z$):** $10\text{ mA} \le I_Z \le 70\text{ mA}$

**Load Current ($I_L$):**
$$I_L = \frac{V_Z}{R_{Load}} = \frac{4.7\text{ V}}{10\text{ k}\Omega} = 0.47\text{ mA}$$

To keep the Zener diode operating in breakdown ($I_Z \ge 10\text{ mA}$) at the lowest input voltage ($V_{in,\min} = 7\text{ V}$):
$$R_s = \frac{V_{in,\min} - V_Z}{I_{Z,\min} + I_L} = \frac{7\text{ V} - 4.7\text{ V}}{10\text{ mA} + 0.47\text{ mA}} = \frac{2.3\text{ V}}{10.47\text{ mA}} \approx 219.68\ \Omega$$

* **Standard Calibrated Value Selected:** $220\ \Omega$ (1/4 W through-hole)
* **Measured Bench Value:** $218.14\ \Omega$

### 3. Worst-Case Power Dissipation Verification ($0.25\text{ W}$ Limit)
Using $P_{R_s} = \frac{(V_{in} - V_Z)^2}{R_s}$ across all test voltages for $R_s = 219.68\ \Omega$:

| Input Voltage ($V_{in}$) | Voltage Drop ($V_{in} - V_Z$) | Series Current ($I_s$) | Calculated Power ($P_{R_s}$) | Rating Margin ($0.25\text{ W}$ Max) |
| :--- | :---: | :---: | :---: | :---: |
| **7 V** | $2.3\text{ V}$ | $10.47\text{ mA}$ | $24.0\text{ mW}$ | Safe (9.6% of limit) |
| **8 V** | $3.3\text{ V}$ | $15.02\text{ mA}$ | $49.5\text{ mW}$ | Safe (19.8% of limit) |
| **10 V** | $5.3\text{ V}$ | $24.13\text{ mA}$ | $127.7\text{ mW}$ | Safe (51.1% of limit) |

---

## PCB Layout Specifications (NI Ultiboard)
All schematic symbols were mapped to physical **Through-Hole (TH)** footprints prior to netlist export:
* **Input & Output Screw Terminals:** TE Connectivity `282834-2` (2-pin, TH)
* **Series & Load Resistors ($R_s, R_{Load}$):** Generic `RES0.25` (2-pin, TH)
* **4.7 V Zener Diode (`1N5230B`):** Motorola `DO-204AH` (2-pin, TH)
* **Board Constraints:** Within $3" \times 3"$ maximum dimensions, routed with clean copper traces, silkscreen labels, and verified with zero Design Rule Check (DRC) or connectivity errors.

---

## Experimental Results & Verification

The physical circuit was soldered onto a protoboard and tested with a bench DC power supply and Digital Multimeter (DMM). All simulated and measured output voltages fell well within the required **4.4 V – 5.0 V** regulation band.

| Parameter | Calculation / Design | Multisim Simulation | Hardware Measurement |
| :--- | :---: | :---: | :---: |
| **$R_{Load}$** | $10\text{ k}\Omega$ | $10\text{ k}\Omega$ | $9.8547\text{ k}\Omega$ |
| **$R_s$** | $219.68\ \Omega$ | $220\ \Omega$ | $218.14\ \Omega$ |
| **$P_{R_s}$ for 7 V Input** | $24.0\text{ mW}$ | $24.5\text{ mW}$ | $26.85\text{ mW}$ |
| **$P_{R_s}$ for 8 V Input** | $49.5\text{ mW}$ | $49.8\text{ mW}$ | $51.20\text{ mW}$ |
| **$P_{R_s}$ for 10 V Input** | $127.7\text{ mW}$ | $127\text{ mW}$ | $126.45\text{ mW}$ |
| **Output Voltage for 7 V Input** | N/A (Target $4.7\text{ V}$) | **$4.68\text{ V}$** | **$4.580\text{ V}$** |
| **Output Voltage for 8 V Input** | N/A (Target $4.7\text{ V}$) | **$4.69\text{ V}$** | **$4.658\text{ V}$** |
| **Output Voltage for 10 V Input** | N/A (Target $4.7\text{ V}$) | **$4.71\text{ V}$** | **$4.748\text{ V}$** |

---

## Visual Documentation
*(Upload your images to an `images/` folder in this repository to render them below)*

* **Multisim Schematic & Probe Simulation:** `images/multisim_schematic.png`
* **Ultiboard 2-Layer PCB Layout:** `images/ultiboard_pcb_layout.png`
* **Soldered Protoboard Hardware:** `images/protoboard_prototype.jpg`

---

## Repository Structure
```text
├── design_files/
│   ├── zener_regulator.ms14        # NI Multisim schematic & simulation file
│   └── zener_regulator.ewprj       # NI Ultiboard PCB layout file
├── images/
│   ├── multisim_schematic.png      # Simulation schematic with voltage & watt probes
│   ├── ultiboard_pcb_layout.png    # Routed PCB layout (< 3" x 3")
│   └── protoboard_prototype.jpg    # Soldered physical circuit
├── docs/
│   └── ECE_3773_PCB_Report.pdf     # Formal lab report submission
└── README.md
