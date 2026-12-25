<div align="center">
  <img src="assets/brand/banner.png" alt="Avionics Plate — HAWK WORKS Pixhawk 6X carrier PCB" width="100%">
</div>

# Avionics Plate — Pixhawk 6X Carrier PCB (KiCad)

**Status: started, unfinished; KiCad design files not yet uploaded.**

This repository is the home for the **KiCad** avionics plate PCB that was started as part of the third-year HW-6XX project and never finished. As of 2026-12-25 **no KiCad project, schematic, layout, BOM, or fabrication file has been uploaded here yet** — this repo records what the board was meant to be and what is needed to pick it up.

## Mechanical plates are in `payload-standard`

The mechanical **Avionics Plate** and **Bottom Plate** from the same project are in the original Fusion 360 assembly *"Viterbo Payload Standard"*. Those plates, their dimensions, original `.step` / `.f3z` / `.zip` files, and the parametric build123d model are in **[`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard)**:

- [Payload Standard (spec)](https://github.com/viterbo-hawkworks/payload-standard/blob/main/standard.md)
- [Original Fusion 360 export](https://github.com/viterbo-hawkworks/payload-standard/tree/main/source/fusion-export-2026-12-25)
- [Python CAD package and exports](https://github.com/viterbo-hawkworks/payload-standard/tree/main/cad)

The **KiCad carrier PCB** described below is a separate item; it is not in that Fusion export and its design files have not been uploaded yet.

## What the KiCad board was meant to be

A single custom PCB designed in **KiCad** intended to act as **both**:

1. the **Pixhawk 6X carrier** for the third-year HW-610 / HW-620 / HW-630 aircraft, and
2. the aircraft's **avionics plate**.

The build reached some point before completion and was left unfinished. How far it got is **TBC** until the project files are uploaded and reviewed. See [`docs/design-intent.md`](docs/design-intent.md).

## KiCad starting point: the 6X library in `pixhawk-6x-reference`

Reusable Pixhawk 6X interface assets now live in [`pixhawk-6x-reference/kicad`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad) so this project (and any other carrier) does not have to redraw them:

- **Footprint library `Pixhawk6X.pretty`** — carrier-side Hirose DF40HC(3.0) land patterns for **X1** (100-pin) and **X2** (50-pin); the full-PAB composite **`Pixhawk6X_Carrier_Module`** (X1 + X2 pads, four grounded M2 holes, 36 × 29 mm module PCB outline, 38.8 × 31.8 mm case envelope); an X1-only variant; a grounded M2 hole footprint; and a 3.0 mm NPTH M3 hole footprint. All in carrier top view: microSD left, X1 right at +10.90 mm, X2 left at −15.00 mm, pin 1 bottom-right.
- **Symbol library `Pixhawk6X.kicad_sym`** — the same X1/X2 connectors and composite module symbols with the DS-010 signal names as pin names.
- **Three power-only reference plain carriers** — [`pixhawk6x-plain-x1`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad/carriers/pixhawk6x-plain-x1) and [`pixhawk6x-plain-pab`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad/carriers/pixhawk6x-plain-pab) (62 × 46 mm, 2-layer) plus the **Avionics-Plate-shaped** [`pixhawk6x-plain-avionics-plate`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad/carriers/pixhawk6x-plain-avionics-plate) — a 210 × 210 mm rounded 45° diamond (R5 tips) that follows the Payload Standard Avionics Plate outline, with its two wire cut-outs, four 3.0 mm M3 cardinal holes, 3.0 mm reference thickness, and the full-PAB 6X footprint at the plate centre **rotated −90°** so the module's grounded M2 holes sit on the plate's (±12.2, ±15.7) mm access-hole pattern. All three route +5 V and GND only and are ERC/DRC-clean in KiCad 8.0.4; they are placement/power-hookup starting points, **not** complete PAB baseboards.
- **3D viewer** — all three carriers can be seen under the Pixhawk 6X in the [live reference viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/) (*Baseboard / carrier under the 6X* → KiCad options; presets *KiCad X1*, *KiCad PAB*, *KiCad Avionics Plate*).

How to add the libraries to a project, the orientation contract, what the plain carriers leave out and the validation record are in [`pixhawk-6x-reference/docs/kicad.md`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/blob/main/docs/kicad.md). These assets are **not hardware-validated** (pin-1 orientation is derived by mirroring the DS-010/DS-012 bottom view): confirm against a physical 6X before fabrication. Also note the Payload Standard Avionics Plate's Ø6 access holes at (±12.2, ±15.7) mm are the 6X hole pattern **rotated 90°**; the Avionics-Plate-shaped reference carrier places the 6X footprint rotated −90° so its grounded holes land on that pattern (the Ø6 access holes are replaced; the stock-baseboard Ø2 holes are omitted).

## Current state

- [x] Repository created to hold the project record (2026-12-25)
- [x] Mechanical plates available (documented in `payload-standard`; CAD in `payload-standard/cad/`)
- [x] 6X KiCad footprint/symbol library and power-only reference plain carriers — including an Avionics-Plate-shaped one — available in [`pixhawk-6x-reference/kicad`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/tree/main/kicad) and shown in the [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/) (reference only, not hardware-validated)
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

- [`payload-standard`](https://github.com/viterbo-hawkworks/payload-standard) — Payload Standard; spec, original Fusion 360 files, Python CAD, STEP/STL exports
- [`pixhawk-6x-reference`](https://github.com/viterbo-hawkworks/pixhawk-6x-reference) — Pixhawk 6X / Pixhawk Autopilot Bus (PAB) interface reference for the carrier design: pinouts, mechanical placement, baseboard blocks, the reusable [KiCad footprints/symbols and reference plain carriers](https://github.com/viterbo-hawkworks/pixhawk-6x-reference/blob/main/docs/kicad.md) (including an Avionics-Plate-shaped one) and the [3D viewer](https://viterbo-hawkworks.github.io/pixhawk-6x-reference/)
- [`hw-61x`](https://github.com/viterbo-hawkworks/hw-61x), [`hw-62x`](https://github.com/viterbo-hawkworks/hw-62x), [`hw-63x`](https://github.com/viterbo-hawkworks/hw-63x) — class repos for the HW-610, HW-620 and HW-630 target aircraft
- [HAWK WORKS Handbook](https://github.com/viterbo-hawkworks/hawkworks-handbook) — program context

---

<p align="center">
  <img src="assets/brand/viterbo-university-logo.png#gh-light-mode-only" width="140" alt="Viterbo University">
  <img src="assets/brand/viterbo-university-logo-white.png#gh-dark-mode-only" width="140" alt="Viterbo University">
</p>
<p align="center">
  <sub><strong>HAWK WORKS</strong> · Holistic Alliances Whose Knowledge Will Offer Resources for Kickstarting Success<br>
  Viterbo University · La Crosse, Wisconsin · <a href="https://www.viterbo.edu/academics/college-engineering-letters-sciences/school-stem/hawk-works">Program page</a> · <a href="https://github.com/viterbo-hawkworks/hawkworks-handbook">Handbook</a> · <a href="https://github.com/viterbo-hawkworks/hawkworks-handbook/blob/main/docs/brand.md">Brand guide</a></sub>
</p>
