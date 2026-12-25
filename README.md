# Avionics Plate — Pixhawk 6X Carrier PCB

**Status: STARTED, UNFINISHED, DESIGN FILES NOT YET RECOVERED.**

This repository is the home for the KiCad avionics plate PCB that was started as part of the third-year HW-6XX project and never finished. As of 2026-12-25 **no KiCad project, schematic, layout, BOM, or fabrication file has been uploaded here yet** — this repo currently only records what the board was meant to be and what is needed to pick it up.

## What it was meant to be

A single custom PCB designed in **KiCad** that would act as **both**:

1. the **Pixhawk 6X carrier** for the third-year HW-610 / HW-620 / HW-630 aircraft, and
2. the aircraft's **avionics plate**.

The build reached some point before completion and was abandoned or left for a later cohort. How far it got is **TBC** until the project files are found and reviewed. See [`docs/design-intent.md`](docs/design-intent.md).

> **Update 2026-12-25 — the mechanical Avionics Plate is recovered; the KiCad carrier files are still missing.**
> Jon Fortney's Fusion 360 assembly *"Viterbo Payload Standard"* contains the mechanical **Avionics Plate** (and the payload Bottom Plate, sleeves and hardware). The original `.step` / `.f3z` / `.zip` are archived in [`payload-standard/source/fusion-export-2026-12-25/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25); the recovered dimensions are in [`avionics-plate-standard`](https://github.com/viterbo-hawkworks/avionics-plate-standard) and the parametric CadQuery model is in [`payload-standard/cad/`](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad).
> The **unfinished KiCad Pixhawk 6X carrier PCB** described below is a separate item and its design files have **not** been recovered yet.

## Current state

- [x] Repository created to hold the project record (2026-12-25)
- [x] Mechanical Avionics Plate design recovered from Fusion 360 (documented in `avionics-plate-standard`; CAD in `payload-standard/cad/`)
- [ ] KiCad carrier PCB project located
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
| [`docs/recovery-checklist.md`](docs/recovery-checklist.md) | Step-by-step guide to find, upload, and assess the original project |
| [`docs/provenance.md`](docs/provenance.md) | Sources for what is written here |
| [`hardware/`](hardware/README.md) | Where the KiCad project, BOM, drawings, and fab outputs belong |

## How to help

If you have the KiCad files, screenshots, notes, or remember working on this board, please see the [recovery checklist](docs/recovery-checklist.md) and open an issue. Do not start a new layout until the original is found or declared lost — it may be further along than anyone remembers.

## Related repositories

- [`avionics-plate-standard`](https://github.com/viterbo-hawkworks/avionics-plate-standard) — the interface standard this board was meant to satisfy (draft stub)
- [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) — companion standard (draft stub)
- [`hw-610`](https://github.com/viterbo-hawkworks/hw-610), [`hw-620`](https://github.com/viterbo-hawkworks/hw-620), [`hw-630`](https://github.com/viterbo-hawkworks/hw-630) — target aircraft
- [HawkWorks Handbook](https://github.com/viterbo-hawkworks/hawkworks-handbook) — program context
