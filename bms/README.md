# Battery Management System

A 4-layer BMS board (112 × 84 mm) built around the TI BQ76952 battery monitor, designed in KiCad.

![Top side of the BMS board](docs/board-top.png)

*Top side, rendered from the KiCad layout.*

## Main parts

- **Monitor / protection:** BQ76952, with cell balancing connector and two cell NTC inputs
- **MCU:** STM32G431CBT6
- **CAN:** SN65HVD230 transceiver with selectable termination
- **Power path:** BSC026N08NS5 MOSFETs, 30 A ATO fuse, XT60 battery and pack connectors
- **Regulator:** LMR36510 buck

## Files

- `kicad/*.kicad_sch` – schematics: top level, power path, AFE, MCU, power + CAN
- `kicad/bms.kicad_pro` – project settings and net classes
- `kicad/bms.kicad_pcb` – board layout (KiCad 10)
