# LM393 & TL431 Based Smart Battery Protection Circuit

A smart battery protection PCB designed in KiCad using an **LM393** dual voltage comparator (`U2`), a **TL431** precision reference, switching transistor (`Q1`), and relay (`K1`).

## Main Components & Circuit Overview
- **Voltage Comparison & Reference:** `LM393` (`U2`) comparator paired with a `TL431` shunt voltage reference for threshold/protection monitoring
- **Switching & Protection Stage:** Transistor (`Q1`) and relay (`K1`) controlling the battery/load protection path, supported by diodes (`D1`–`D3`)
- **Adjustment & Passives:** Trimmer/potentiometer footprints (`RV1`, `RV2`), capacitors (`C1`, `C2`), and resistors (`R2`–`R7`)
- **Connectors:** Terminal/header connectors (`J1`, `J2`, `J3`) for battery, charge/load, and sense connections

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files
- `Smart Battery Protection Circuit.png` — 3D PCB preview image

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill files generated in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
