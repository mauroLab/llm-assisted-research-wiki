# Research Wiki — Log

_Start logging here. Each entry follows the format:_

`## [YYYY-MM-DD] action | Description`

_Actions: setup, ingest, query, lint, maintenance_

## 2026-07-12 ingest | Research Map: Eco-Acoustic Structural Isomorphism | Mauro, 2026
- Created source note: [wiki/source-notes/mauro-2026-research-map-eco-acoustic-structural-isomorphism.md](wiki/source-notes/mauro-2026-research-map-eco-acoustic-structural-isomorphism.md)
- Seeded concept pages for structural isomorphism, biosemiotics, acoustemology, semiosphere, self-similarity, acoustic niche hypothesis, zoomusicology, soundscape ecology, Umwelt, 1/f noise, self-organized criticality, and fractal geometry
- Seeded author pages for Gregory Bateson, Jakob von Uexküll, Yuri Lotman, Steven Feld, Bernie Krause, Almo Farina, Stuart Gage, François-Bernard Mâche, Dario Martinelli, R. Murray Schafer, Hollis Taylor, Benoit Mandelbrot, Per Bak, Richard Voss, and John Clarke
- Updated the index to expose the new research-map cluster and source-note entry

## [2026-12-12] ingest | Pairing camera traps and acoustic recorders to monitor the ecological impact of human disturbance | Buxton, Lendrum, Crooks & Wittemyer, 2018
- Raw: created pointer file `raw/articles/buxton-2018-pairing-camera-traps-acoustic-recorders.md` (PDF could not be downloaded from the agent environment; read from the open-access copy). PDF to be added by Mauro.
- Created source note: [wiki/source-notes/buxton-2018-pairing-camera-traps-acoustic-recorders.md](wiki/source-notes/buxton-2018-pairing-camera-traps-acoustic-recorders.md)
- Created method pages (first pages in `wiki/methods/`): passive-acoustic-monitoring (stub), camera-trapping (stub), paired-camera-acoustic-monitoring
- Created concept pages: detection-probability (stub), anthropogenic-noise (stub), acoustic-indices (stub)
- Created author page: rachel-buxton
- Created project page: wiki/projects/postes-monitoreo-acustico/index.md (stub); added the project to the CLAUDE.md projects table
- Updated: soundscape-ecology (source support, related, methods links), acoustic-niche-hypothesis (related concepts), index.md (new Cluster E, author, source note, project)
- No syntheses exist yet; none updated.
- Quotes in the source note come from machine-extracted text; verify against the PDF.
- PAGE NEEDED: Darryl MacKenzie / James Nichols (occupancy modelling) — mentioned in detection-probability
- PAGE NEEDED: Bryan Pijanowski — cited for soundscape ecology definition in Buxton et al. 2018
- PAGE NEEDED: Patrick E. Lendrum, Kevin R. Crooks, George Wittemyer — co-authors (low priority)
- GAP IDENTIFIED: no deployment protocol (co-location distance, clock sync, schedules) in the wiki yet; candidate source: "Implications of the scale of detection for inferring co-occurrence patterns from paired camera traps and acoustic recorders" (Conservation Biology, 2024, doi 10.1111/cobi.14218)
- NOTE: a different Buxton et al. 2018 paper, "Efficacy of extracting indices from large-scale acoustic recordings to monitor biodiversity" (Conservation Biology), is a candidate for the acoustic-indices page; not ingested.

## [2026-12-12] ingest | Efficacy of extracting indices from large-scale acoustic recordings to monitor biodiversity | Buxton, McKenna, Clapp, Meyer, Stabenau, Angeloni, Crooks & Wittemyer, 2018
- Raw: created pointer file `raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.md` (read from open-access copy; PDF to be added by Mauro).
- Created source note: [wiki/source-notes/buxton-2018-efficacy-acoustic-indices-biodiversity.md](wiki/source-notes/buxton-2018-efficacy-acoustic-indices-biodiversity.md)
- Expanded: acoustic-indices (from stub to partial treatment)
- Updated: passive-acoustic-monitoring, soundscape-ecology, anthropogenic-noise, rachel-buxton, projects/postes-monitoreo-acustico, index.md
- No syntheses exist yet; none updated.
- FLAG: numeric inconsistencies in extracted text (site count 43 vs. listed sites; Table 1 R² vs. abstract R²). Verify against PDF.
- PAGE NEEDED: Random forest (as an analysis method) — mentioned in buxton-2018-efficacy-acoustic-indices-biodiversity
- PAGE NEEDED: Jérôme Sueur; Megan F. McKenna (NPS Natural Sounds) — mentioned in acoustic-indices / source note
- GAP IDENTIFIED: debate page "Do acoustic indices measure biodiversity?" — needs Alcocer et al. 2022 and Bradfer-Lawrence et al. 2019 to frame.

## [2026-12-12] maintenance | Verify Buxton et al. 2018 (Conservation Biology) against PDF
- Added raw PDF provided by Mauro: `raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.pdf`; updated pointer file.
- Verified all quotes and page numbers; added one quote (p. 1182) on high-biodiversity equatorial regions.
- Resolved flags: site count (51 recorded vs 43 in abstract; likely 27+9+7 analysed, inference) and R² (Table 1 cross-validated 0.78–0.86 vs in-model 0.94–0.97; abstract MSE ≤170.2 inconsistent with Table 1). Both are inconsistencies in the paper itself.
- Updated: source note (methods, results, review figures), acoustic-indices, projects/postes-monitoreo-acustico.
