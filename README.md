
# 4-Channel Self-Triggered Passive Energy Harvesting Development Board (Rev 1.0)

**Author:** Alper Pektaş  
**Dimensions:** 100 mm × 80 mm (2-Layer FR-4, Solid Bottom `GND` Plane)  
**Design Tools:** KiCad 10 & ngspice  

---

## Overview

This repository provides the open hardware schematics, PCB layout, manufacturing files, and architectural documentation for a **4-channel ambient energy harvesting development board**. The design integrates an active/power-coupled master bridge (`HEAD_BR`) that coordinates switching and cold-start behavior across three slave rectification/routing stages (`BR1`–`BR3`), feeding a unified storage and I/O bus (`TANK & PINS`) alongside a dedicated **2.54 mm prototyping matrix** (`GND`, `-`, `+`, and `PINS`).

![Board Overview](media/general.png)
*Full 3D perspective of the assembled Rev 1.0 development board showing the transducer/tank headers, core `BR` blocks, passive conditioning array, and the 2.54 mm prototyping grid.*

---
![PBC SS](media/screenshot-2026-12-14-06%3A59%3A21.png)
## Hardware Architecture & Block Breakdown

![System Blocks](media/brs.png)
*Close-up of the core functional blocks (`HEAD_BR`, `BR1`, `BR2`, `BR3`) and inter-stage routing.*

### 1. What is a `BR` Block? (`BR1`, `BR2`, `BR3`)
Each **`BR` (Bridge / Rectification & Routing Unit)** is an independent energy-conditioning stage built around low-threshold MOSFETs (`Q1`–`Q9`), Schottky diodes (`D4`–`D7`), energy-transfer inductors (`L5`–`L7`), and local decoupling capacitors (`C5`–`C7`). 
* **Function:** Captures low-amplitude AC or pulsed DC energy from separate ambient sources (such as piezoelectric transducers, vibration harvesters, or micro-coils), rectifies and steers current flow with minimal forward voltage drop, and prevents reverse discharge between channels.

### 2. Why `HEAD_BR` is the "Head" Unit (Power-Coupled Master Bridge)
![HEAD_BR Detail](media/head-br.png)
*`HEAD_BR` master control and power-coupled bridge stage (`Q10`–`Q13`, `L8`, `C8`, `R5`–`R7`, `D1`).*

Unlike `BR1`–`BR3`, which operate as passive/slave harvesting stages, **`HEAD_BR` is directly coupled to the primary power/storage rail** and serves as the master reference and self-triggering head of the architecture:
* **Power-Coupled Biasing & Cold-Start Reference:** Because `HEAD_BR` is tied to the main power bus, it monitors the energy state of the storage tank and generates the gate-drive / threshold reference signals (`Q10`–`Q13`, `R5`–`R7`, `L8`) needed to wake up and synchronize the downstream `BR` stages.
* **Centralized Switching Coordination:** By isolating the power-coupled control logic inside `HEAD_BR`, the remaining three `BR` units can harvest from weak, floating, or intermittent sources without loading down each other's cold-start thresholds.

### 3. Passive Conditioning & Tank Array
![Passive Array](media/others.png)
*Input/output filtering and tank stabilization network (`L1`–`L4`, `C1`–`C4`, `R1`–`R4`).*

Located along the lower edge of the core circuitry, the passive array (`L1`–`L4`, `C1`–`C4`, `R1`–`R4`) provides impedance matching, ripple damping, and transient buffering between the four bridge stages and the main storage bus.

---

## Connectors & Prototyping Interface

### 1. `TANK & PINS` Header Bank (`J1`–`J5`)
![TANK & PINS](media/tank-pins.png)
*Top-left 2-pin header bank (`J1`–`J5`) with clear `+` and `-` polarity silkscreen markings.*

* **`J1` – `J4` (`+` / `-`):** Four independent channel terminals for connecting ambient energy transducers (piezo elements, electromagnetic coils, or low-voltage DC sources) or channel-level buffer capacitors.
* **`J5` (`+` / `-`):** Primary energy storage / tank interface for connecting a main supercapacitor, rechargeable cell, or regulated load.

### 2. `2.54 mm` Prototyping Matrix (`GND`, `-`, `+`, and `PINS`)
![Prototyping Matrix and Power Rails](media/gnd.png)
*Top-right 2.54 mm pitch prototyping grid featuring dedicated `GND`, `-`, and `+` power columns alongside uncommitted `PINS`.*

To allow rapid hardware expansion without external breadboards, the right section of the PCB integrates a standard **2.54 mm (0.1 in) through-hole matrix**:
* **`GND` Rail (Column 1):** Directly tied to the solid bottom copper (`B.Cu`) ground plane for low-impedance ground returns.
* **`-` Rail (Column 2):** Common negative reference bus routed alongside `GND` for differential or negative-rail sensor interfacing.
* **`+` Rail (Column 3):** Directly coupled to the harvested positive output bus (`J5 +`), allowing users to power external sensors, loads, or storage capacitors directly from the matrix.
* **`PINS` Grid (Remaining Columns):** Uncommitted, electrically isolated 2.54 mm through-hole pads for soldering custom circuits, load resistors, test points, or daughter modules.

---

## PCB Layout & Manufacturing Views

| Angled Component View | Edge & Corner Geometry | Full Isometric View |
| :---: | :---: | :---: |
| ![Side View](media/side-eye.png) | ![Board Edge](media/edge.png) | ![Isometric Overview](media/general-not-zoom.png) |
| *Low-profile SMD layout next to through-hole headers.* | *For now, the edge has been softened simply to ensure it doesn't cause any discomfort to your hand. In future versions, adjustments will be made to the pin placement to make it easier to carry in a bag or pocket.* | *Overall 100×80 mm form factor and prototyping area.* |

![BR3 and Matrix Interface](media/ref-br-nd.png)
*Close-up showing the routing boundary between `BR3` (`Q1`–`Q3`, `L5`, `D5`) and the `GND` / `+` rails of the prototyping matrix.*

---

## Repository Structure

```text
4ch-passive-energy-harvester/
├── LICENSE                        # Custom Open Hardware & Academic License
├── README.md                      # Technical documentation & hardware guide
├── hardware/
│   ├── schematics/                # KiCad 10 schematic files (.kicad_sch)
│   ├── pcb/                       # KiCad 10 PCB layout (.kicad_pcb, .kicad_pro)
│   └── manufacturing/
│       ├── gerber/                # Gerber & Excellon drill (.drl) files
│       └── bom.csv                # Full Bill of Materials
└── media/                         # 3D renders and architectural diagrams
    ├── general.jpg
    ├── general-not-zoom.png
    ├── brs.png
    ├── head-br.png
    ├── ref-br-nd.png
    ├── others.png
    ├── tank-pins.png
    ├── gnd.png
    ├── side-eye.png
    └── edge.png
