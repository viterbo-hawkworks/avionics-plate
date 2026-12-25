# Avionics Plate — Pixhawk 6X Carrier PCB (KiCad)

**Status: started, unfinished; KiCad design files not yet uploaded.**

This repository is the home for the **KiCad** avionics plate PCB that was started as part of the third-year HW-6XX project and never finished. As of 2026-12-25 **no KiCad project, schematic, layout, BOM, or fabrication file has been uploaded here yet** — this repo records what the board was meant to be and what is needed to pick it up.

## Mechanical plates are in `avionics-standards`

The mechanical **Avionics Plate** and **Bottom Plate** from the same project were supplied by their creator in the original Fusion 360 assembly *"Viterbo Payload Standard"*. Those plates, their dimensions, original `.step` / `.f3z` / `.zip` files, and the parametric CadQuery model are in **[`avionics-standards`](https://github.com/viterbo-hawkworks/avionics-standards)**:

- [Payload & Avionics Plate Standard (spec)](https://github.com/viterbo-hawkworks/avionics-standards/blob/main/standard.md)
- [Original Fusion 360 export](https://github.com/viterbo-hawkworks/avionics-standards/tree/main/source/fusion-export-2026-12-25)
- [Python CAD package and exports](https://github.com/viterbo-hawkworks/avionics-standards/tree/main/cad)

The **KiCad carrier PCB** described below is a separate item; it is not in that Fusion export and its design files have not been uploaded yet.

## What the KiCad board was meant to be

A single custom PCB designed in **KiCad** intended to act as **both**:

1. the **Pixhawk 6X carrier** for the third-year HW-610 / HW-620 / HW-630 aircraft, and
2. the aircraft's **avionics plate**.

The build reached some point before completion and was left unfinished. How far it got is **TBC** until the project files are uploaded and reviewed. See [`docs/design-intent.md`](docs/design-intent.md).

## Current state

- [x] Repository created to hold the project record (2026-12-25)
- [x] Mechanical plates available (documented in `avionics-standards`; CAD in `avionics-standards/cad/`)
- [ ] KiCad carrier PCB project located/uploaded
- [ ] Files uploaded under `hardware/`
- [ ] Project state assessed (what is complete, what is unfinished, KiCad version)
- [ ] Schematic / ERC status recorded
- [ ] PCB / DRC status recorded
- [ ] BOM and fab outputs (if any) recorded
- [ ] Decision recorded: continue this design, redesign, or retire

## What you will find here

| Path | Contents |
|---|---|
| [`docs/design-intent.md`](docs/design-intent.md) | What the board was for, what is known, and the open design questions |
| [`docs/recovery-checklist.md`](docs/recovery-checklist.md) | Step-by-step guide to upload and assess the original project |
| [`docs/provenance.md`](docs/provenance.md) | Sources for what is written here |
| [`hardware/`](hardware/README.md) | Where the KiCad project, BOM, drawings, and fab outputs belong |

## How to help

If you have the KiCad files, screenshots, notes, or worked on this board, please see the [recovery checklist](docs/recovery-checklist.md) and open an issue. Do not start a new layout until the original is found or declared lost — it may be further along than anyone remembers.

## Related repositories

- [`avionics-standards`](https://github.com/viterbo-hawkworks/avionics-standards) — combined payload + avionics plate standard; spec, original Fusion 360 files, Python CAD, STEP/STL exports
- [`hw-610`](https://github.com/viterbo-hawkworks/hw-610), [`hw-620`](https://github.com/viterbo-hawkworks/hw-620), [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) — target aircraft
- [HawkWorks Handbook](https://github.com/viterbo-hawkworks/hawkworks-handbook) — program context
