# Hardware Files

Everything hardware-related for the avionics plate PCB belongs in this folder.

## Proposed layout once the original project is found

```
hardware/
  kicad/            KiCad project files as recovered (untouched originals)
  fabrication/      Gerbers, drill files, BOM, pick-and-place, fab notes (if/when generated)
  drawings/         PDFs, mechanical drawings, pinout drawings
  photos/           Photos of physical boards/prototypes
```

## Rules

- **Originals first, untouched.** Upload the recovered project as-is before making changes.
- If several copies arrive, keep each in its own clearly named subfolder (e.g. `kicad/from-google-drive-2026-12-25/`) and record provenance in `../docs/provenance.md`.
- Don't commit KiCad backup/lock/autosave files; they are covered by the root `.gitignore`. Delete local backup folders before committing (or keep them outside the repo).
- Each time a board is fabricated, tag a release (e.g. `rev-a-fab`) and add the exact fab outputs used to that release.

No files have been added yet. See [`../docs/recovery-checklist.md`](../docs/recovery-checklist.md).
