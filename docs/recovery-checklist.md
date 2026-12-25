# Recovery Checklist

Use this checklist to find the original KiCad project and get this repository to a state where a student can pick the design up cold.

## 1. Find the project

Look for `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_pcb-bak`, or backup folders (`*-backups/`), or a zip of the project on:

- [ ] Jon Fortney's old Viterbo Google Drive / school account / email (or other team members' accounts)
- [ ] Course/lab shared drives or Git hosts used at the time
- [ ] Personal laptops/desktops that were used for the project
- [ ] USB drives / external backups / SD cards
- [ ] Other team members who worked on the board

Note: old KiCad projects can be opened by newer KiCad versions, but record the original KiCad version if known (check the project file or ask).

## 2. Upload originals untouched

- Put the complete project folder under `hardware/kicad/` (keep the project's own folder structure; zip only if it contains files GitHub rejects, and note why).
- If multiple copies exist, label them by source and date (e.g. `hardware/kicad/from-google-drive-2026-12-25/`).
- Never overwrite an uploaded original with an edited version — commit new changes on top.
- Record in `docs/provenance.md` where each copy came from and who provided it.

## 3. Assess the state

Once open in KiCad, record in the README (or a new `docs/status-assessment.md`):

- [ ] KiCad version used / version opened with
- [ ] Last modified date (from file metadata or backups)
- [ ] Schematic: complete / partial / stub? Any sheets missing?
- [ ] ERC result: pass/fail and count of issues; paste summary
- [ ] PCB layout: not started / partially placed / routed? % routed? Unrouted nets?
- [ ] DRC result: pass/fail and count; paste summary
- [ ] Footprints assigned? 3D models present?
- [ ] BOM exported? Any parts marked DNP/TBD?
- [ ] Gerbers/drill/CPL ever generated or ordered? (check fab folders, order emails)
- [ ] A PDF printout of schematic/board if available

## 4. Preserve evidence

- Export a schematic PDF and board PDF/PNG into `docs/` for quick viewing.
- Photograph any physical prototype boards (top/bottom, with scale) and add them under `docs/photos/` with notes.
- If `git` history existed in an old repo, preserve it (push the original history or note the source).

## 5. Decide next steps

Open an issue summarizing the state and the options:

- continue and finish the existing layout,
- salvage parts of it (connector pinouts, footprints, mechanical outline) into a new design,
- or retire it and record why.

Write the decision as an ADR in `docs/decisions/`.
