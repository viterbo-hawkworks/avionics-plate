<div align="center">
  <img src="assets/brand/banner.png" alt="Avionics Plate — HAWK WORKS Pixhawk 6X carrier PCB" width="100%">
</div>

# Avionics Plate — Pixhawk 6X Carrier PCB (KiCad)

**Status:** unfinished; KiCad design files not uploaded yet.

This repo is for the KiCad carrier PCB started during the third-year HW-6XX project and never finished. No KiCad project, schematic, layout, BOM, or fabrication file has been uploaded yet. For now the repo records what the board was meant to be and how to pick it up.

## What the board was meant to be

One custom PCB that served as both the Pixhawk 6X carrier and the avionics plate for HW-610 / HW-620 / HW-630. The work stopped before completion; how far it got is TBC until the files are found. See [`docs/design-intent.md`](docs/design-intent.md).

## Related mechanical plates

The mechanical Avionics Plate and Bottom Plate from the same project are documented in [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard):

- [Payload Standard spec](https://github.com/viterbo-hawkworks/payload-standard/blob/main/standard.md)
- [Original Fusion 360 export](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25)
- [Python CAD and exports](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad)

The KiCad PCB is separate and is not in that Fusion export.

## Starting point in `pixhawk-6x-reference`

[`pixhawk-6x-reference/kicad`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad) now has Pixhawk 6X footprints, symbols, and four reference carriers: two plain 62 x 46 mm boards (X1-only and full PAB), a 4-layer **Avionics-Plate-shaped 6X FMU breakout carrier** (`pixhawk6x-avionics-plate`: GPS1, GPS2, TELEM1-3, UART4 & I2C, I2C, SPI, FMU Debug, FMU PWM OUT, RC IN, CAN1/2 with TJA1051T/3 transceivers, servo VDD input, buzzer driver), and a **CM5 Avionics Plate** planning reference for a Raspberry Pi Compute Module 5. All four appear in the [6X 3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/); with the KiCad Avionics-Plate carrier selected and the Payload Standard stack ticked, it replaces the recovered Avionics Plate on the sleeves. They are reference assets, not hardware-validated baseboards and not the recovered board from this project.

Read [`docs/kicad.md`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/blob/main/docs/kicad.md) before using them. Pin-1 orientation is derived from bottom-view drawings; confirm it on a physical 6X before fabrication. Even the breakout carrier is incomplete (no IO MCU / MAIN PWM, power path or protection, current-limited 5 V switches, ID EEPROM, USB, Ethernet PHY, 3.3 V regulator or ESD protection), and the viewer's placement is illustrative.

## Current state

- [x] Repo created for the project record (2026-12-25)
- [x] Mechanical plates documented in `payload-standard`
- [x] 6X KiCad library and reference carriers available in `pixhawk-6x-reference` (incl. the Avionics-Plate-shaped 6X FMU breakout carrier and the CM5 Avionics Plate planning reference)
- [ ] Original KiCad carrier project located and uploaded under `hardware/`
- [ ] Project state assessed: completeness, KiCad version, ERC/DRC, BOM, fab outputs
- [ ] Decision recorded: continue, redesign, or retire

## Files

| Path | Contents |
|---|---|
| [`docs/design-intent.md`](docs/design-intent.md) | What the board was for, what is known, and open questions |
| [`docs/recovery-checklist.md`](docs/recovery-checklist.md) | How to find, upload, and assess the original project |
| [`docs/provenance.md`](docs/provenance.md) | Sources |
| [`hardware/`](hardware/README.md) | Where the KiCad project, BOM, drawings, and fab outputs belong |

## How to help

If you have the KiCad files, screenshots, or notes, or worked on this board, read the [recovery checklist](docs/recovery-checklist.md) and open an issue. Do not start a new layout until the original is found or declared lost; it may be further along than anyone remembers.

## Related repositories

- [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard): Payload Standard, original Fusion 360 files, Python CAD, exports
- [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference): 6X / PAB interface reference, KiCad library, reference carriers, [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/)
- [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x), [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x), [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x): class repos for the target aircraft
- [`hawkworks-handbook`](https://github.com/viterbo-hawkworks/hawkworks-handbook): program context

---

<p align="center">
  <img src="assets/brand/viterbo-university-logo.png#gh-light-mode-only" width="140" alt="Viterbo University">
  <img src="assets/brand/viterbo-university-logo-white.png#gh-dark-mode-only" width="140" alt="Viterbo University">
</p>
<p align="center">
  <sub><strong>HAWK WORKS</strong> · Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success<br>
  Viterbo University · La Crosse, Wisconsin · <a href="https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works">Program page</a> · <a href="https://github.com/viterbo-hawkworks/hawkworks-handbook">Handbook</a> · <a href="https://github.com/viterbo-hawkworks/hawkworks-handbook/blob/main/docs/brand.md">Brand guide</a></sub>
</p>
