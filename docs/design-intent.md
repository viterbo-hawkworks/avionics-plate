# Design Intent — KiCad Carrier PCB

> **Note (2026-12-25):** The mechanical **Avionics Plate** and **Bottom Plate** from the same project are documented in [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) (spec, original Fusion 360 files, build123d model). The notes below describe the **KiCad carrier PCB**, whose design files have not been uploaded yet. Whether the KiCad board was meant to sit on top of, replace, or integrate with the mechanical plate is an open question.

**Source note:** Based on input from Jon Fortney on 2026-12-25. No KiCad design files have been reviewed yet; everything technical below is either stated intent or an open question.

## What is known

- The board was being designed in **KiCad**.
- It was intended to act as **both the Pixhawk 6X carrier and the avionics plate** for the third-year HW-6XX aircraft (HW-610 / HW-620 / HW-630).
- The work was started and **never finished**.
- It belongs to the same third-year project as the `payload-standard` (the Payload Standard, which includes the Avionics Plate) and the move of the aircraft to the Pixhawk 6X.
- Reusable 6X KiCad footprints, symbols, and reference carriers now live in [`pixhawk-6x-reference/kicad`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad); see [`docs/kicad.md`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/blob/main/docs/kicad.md). `pixhawk6x-avionics-plate` is a 4-layer FMU breakout carrier that follows the Payload Standard Avionics Plate outline and breaks the FMU's own PAB pins out to stock-pinout JST-GH/SH ports (GPS, telemetry, SPI, debug, PWM, RC, CAN, buzzer) — a partial reference design, not a complete baseboard. `cm5-avionics-plate` is a planning reference for a Raspberry Pi CM5 socket site on the same plate. In the [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/) the KiCad Avionics-Plate carrier can replace the recovered Avionics Plate on the Payload Standard stack. These are reference assets only: not hardware-validated, not complete baseboards, and not the recovered board from this project.

## What is not yet known

Everything below must be answered from the original files, the standard, the aircraft, or the people who worked on it — do not invent values.

### Mechanical

- Board outline and dimensions; how it mounts to the airframe; hole locations and sizes.
- Pixhawk 6X mounting pattern and standoff heights on the board.
- Layer stackup, thickness, copper weight, surface finish.
- Clearance to payload and other avionics; cut-outs and connector access.
- Material/finish requirements (if any) beyond standard PCB fabrication.

### Electrical

- Power input from battery/PDB/power module and how power is distributed or passed through.
- Voltage rails and regulation (if the board regulated anything), fusing/protection.
- Connection to ESCs, motors, GPS, RC receiver, telemetry, companion computer, payload, sensors.
- Connector types and pinouts; which connectors were planned vs already placed in schematic.
- Grounding/bonding approach; analog/power separation for compass/GPS noise.
- Whether the board carried the Pixhawk directly (headers/connectors) or only passthrough connections.

### Firmware and configuration interface

- Any boards/harnesses needed to connect the Pixhawk 6X's ports to the rest of the aircraft.
- Configuration constraints imposed by the carrier (pin mappings, serial port assignments).

### Status at the time work stopped

- Was the schematic complete? Was the layout started or finished? Were ERC/DRC run?
- Were footprints assigned, 3D models placed, BOM generated?
- Were any boards fabricated or prototyped? If so, where are they and what was wrong with them?
- What blocked completion (time, complexity, parts, team turnover)?

## Design questions to settle before continuing

1. Does the documented `payload-standard` definition of the Avionics Plate fix an outline and mounting pattern this board must follow?
2. Is a single combined carrier + avionics plate still the right architecture, or should it be split?
3. Which Pixhawk 6X variant is on the aircraft (6X, 6X Pro, etc.) and which ports actually need breakouts versus direct cable access?
4. Does the PCB need to carry payload power/data as well, or does the payload connect elsewhere?
5. Which design rules / fab capabilities should the board target?

Record decisions as they are made in `docs/decisions/` (create when the first decision is made).
