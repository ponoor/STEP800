# STEP800

![STEP800](https://user-images.githubusercontent.com/1097902/131634424-28f9508c-f418-4d1a-af06-ffac0bb8adc5.JPG)

STEP800 is an 8-axis stepper motor driver board with an Ethernet interface, designed for art installations, stage productions and exhibition machinery. It puts everything a typical motion setup needs onto one board:

- An Arduino Zero–compatible MCU (Microchip ATSAMD21G18A)
- Ethernet (WIZnet W5500)
- Eight [STMicroelectronics L6470](https://www.st.com/en/motor-drivers/l6470.html) stepper drivers (voltage mode)
- A HOME sensor input for each axis
- A microSD card slot for loading the configuration file

The board is controlled with [Open Sound Control](https://opensoundcontrol.stanford.edu/) (OSC) over Ethernet, which works natively in Max, TouchDesigner, Processing, openFrameworks, Unity and other creative coding environments.

| | |
|---|---|
| Motor type | Bipolar stepper |
| Supply voltage | 9–32 V (absolute max. 36 V) |
| Max. phase current | 2 A |
| Microstepping | Up to 1/128 |
| PCB size | 120 × 80 mm |

STEP800 is part of the STEP series. Its sibling, [STEP400](https://github.com/ponoor/STEP400), drives four larger motors with powerSTEP01 drivers and shares the same firmware and OSC commands.

## Store
https://ponoor.com/en/shop/

## Store
https://ponoor.com/en/shop/

## Documentation

- **[STEP400/STEP800 documentation](https://ponoor.com/en/docs/step-series/)** ([日本語](https://ponoor.com/docs/step-series/))
  - [Tutorial](https://ponoor.com/en/docs/step-series/tutorial/)
  - [OSC command reference](https://ponoor.com/en/docs/step-series/osc-command-reference/)
  - [Hardware details](https://ponoor.com/en/docs/step-series/technical-information/hardware-step800/)
- Questions and support: [STEP series support forum](https://github.com/ponoor/step-series-support/discussions)

## Firmware

The firmware is maintained in a separate repository, shared with STEP400:

**[ponoor/step-series-universal-firmware](https://github.com/ponoor/step-series-universal-firmware)**

The directories `STEP800_firmware/` and `firmware-platformIO/` (and `STEP800_firmware.zip`) in this repository contain the old STEP800 firmware. They and the old releases here are no longer maintained. See [Firmware update](https://ponoor.com/en/docs/step-series/technical-information/firmware-update/) in the documentation for how to update a board.

## Repository contents

### `hardware/`

Design files for the current hardware revision (r1).

| File | Description |
|---|---|
| `STEP800_r1_0_0.sch`, `STEP800_r1_0_0.brd` | STEP800 r1 schematic and board (Autodesk EAGLE). These are the reference design files for r1. |
| `step800_r1_0_0_schematics.pdf` | STEP800 r1 schematic |
| `step800_r1_0_0_dimension.pdf`, `.png` | Board dimensions and mounting holes |
| `STEP800_r1.0.1_BOM.csv` | Bill of materials for r1.0.1 (current). Encoded in Shift_JIS. |
| `STEP800_r1.0.0_BOM.csv`, `STEP800_r1.0.0 BOM.xlsx` | Bill of materials for r1.0.0. The CSV is encoded in Shift_JIS. |
| `step800_r1_3d.step` | 3D model (STEP) of the assembled r1 board (see below) |
| `step800_r1/` | KiCad project imported from the EAGLE r1 files (see below) |
| `STEP800_brakeConverter/` | Brake Board Converter for STEP800 (KiCad project and Gerber files, prototype) |

#### KiCad migration (work in progress)

We are moving the hardware design from EAGLE to KiCad for the next revision. `hardware/step800_r1/` holds the r1 design imported into KiCad 10, along with a footprint library (`step800_r1.pretty`) exported from the board.

The connectivity and footprints of this KiCad project have been checked against the EAGLE files. However, it is kept as a **reference for future work**, not as manufacturing data. The PCB still carries leftovers from the import (a missing keepout area, default design rules), so use the EAGLE files or the PDFs above if you need the exact r1 design.

A few changes were made after the import: the part names that the importer had renamed (`RESET0`, `UNK3.3V0`, etc.) were given their EAGLE names back, and five places in the schematic where a wire ran over a pin end were redrawn, so that KiCad's connectivity matches EAGLE's. For the 3D model, the production rails were removed, the footprints are linked to `step800_r1.pretty` with 3D models assigned, and the parts that are not mounted are marked DNP.

#### 3D model

**[`hardware/step800_r1_3d.step`](hardware/step800_r1_3d.step)** is a STEP model of the assembled STEP800 r1 board, intended for designing enclosures, mounting plates and jigs. It can be opened in most mechanical CAD tools (Fusion, SolidWorks, FreeCAD, etc.).

- The board outline is 120 × 80 mm, without the production rails. The Ethernet jack extends beyond the board edge, so the overall width is 122 mm. For the mounting holes, see `step800_r1_0_0_dimension.pdf`.
- All mounted parts are included. Parts that are not mounted on production boards (J3, R6, R7, CN1–CN4, CN9–CN12) and mating plugs are not.
- The part models come from the KiCad standard library, and, for the parts it does not cover (connectors, terminal blocks, Ethernet jack, DC jack, microSD slot, switches, DC-DC converter), from [`step800_r1/step800_r1.3dshapes/`](hardware/step800_r1/step800_r1.3dshapes/).
- The models in `step800_r1.3dshapes/` were made from the manufacturers' datasheets, not by measuring actual parts. Outer dimensions and pin positions follow the datasheets, but hidden details are simplified. The pins of the DC-DC converter (PS1, CUI P78E05-1000) are approximate. Please check critical dimensions against the datasheets and an actual board.
- The board model was exported from the KiCad project with `kicad-cli pcb export step --no-dnp --subst-models` (KiCad 10).

The part models are licensed under CC-BY-SA 4.0 with the same exception as the KiCad libraries: files generated from a design that uses them, such as this board model, are not bound by that license. See [`step800_r1.3dshapes/README.md`](hardware/step800_r1/step800_r1.3dshapes/README.md). The scripts that generate the models are in [ponoor/STEP400mk2](https://github.com/ponoor/STEP400mk2/tree/main/tools/3d-models).

### `configTool/`

Source of the web-based configuration tool, which creates the JSON configuration file that the board loads from its microSD card. A hosted version is available at [ponoor.com/tools/step800-config/](https://ponoor.com/tools/step800-config/). For usage, see [Setup with a microSD card](https://ponoor.com/en/docs/step-series/settings/setup-with-a-microsd-card/).

### `step800_hardware_tests/`

A PlatformIO project for the hardware inspection firmware, used to test assembled boards.

## Examples and libraries

| Environment | Repository |
|---|---|
| Max | [ponoor/step-series-example-Max](https://github.com/ponoor/step-series-example-Max) |
| TouchDesigner | [ponoor/step-series-example-TouchDesigner](https://github.com/ponoor/step-series-example-TouchDesigner) (by [@loveandsheep](https://github.com/loveandsheep)) |
| openFrameworks | [ponoor/step-series-example-openFrameworks](https://github.com/ponoor/step-series-example-openFrameworks) (by [@niimi](https://github.com/niimi)) |
| Unity | [ponoor/step-series-example-Unity](https://github.com/ponoor/step-series-example-Unity) (by [@niimi](https://github.com/niimi)) |
| Python | [ponoor/python-step-series](https://github.com/ponoor/python-step-series) |

## License

[MIT License](LICENSE) © Ponoor Experiments Inc.
