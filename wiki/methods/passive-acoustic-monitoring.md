---
title: "Passive Acoustic Monitoring (PAM)"
type: method
tags: [passive-acoustic-monitoring, ecoacoustics, field-methods, autonomous-recorders]
related: [paired-camera-acoustic-monitoring, camera-trapping, acoustic-indices, soundscape-ecology, detection-probability]
created: 2026-12-12
updated: 2026-12-12
---

# Passive Acoustic Monitoring (PAM)

> Stub — requires fuller treatment. Planned sources from the curated list: Sugai et al. 2019, Gibb et al. 2019, Darras et al. 2019, Hill et al. 2018 (AudioMoth), Marques et al. 2013.

## Definition
Deployment of autonomous recorders that capture the sound of a site without a human observer present. PAM detects sound-producing taxa (birds, anurans, bats, insects, some mammals) and also non-biological sound such as [anthropogenic noise](../concepts/anthropogenic-noise.md). Its detection range is wider than a camera's field of view (sounds such as gunfire can be detected beyond 1 km), but it is blind to silent animals (Buxton et al. 2018).

## Outputs and analysis routes
- Species detections (manual or automated classification).
- [Acoustic indices](../concepts/acoustic-indices.md) summarizing the soundscape without identifying species.
- Sound pressure levels as a measure of noise exposure. Calibrated 1-s one-third-octave SPL is a compact intermediate format from which indices can be computed (Buxton et al. 2018b).
- Community-level comparison between sites or dates with β indices such as acoustic dissimilarity D (Sueur et al. 2008).

## Known limitations
- Imperfect detection: absence in a recording is not absence at the site ([Detection Probability](../concepts/detection-probability.md)).
- Background sound (insects, rain/wind, human noise) degrades index-based estimates (Buxton et al. 2018b).
- Data volume: large programmes generate hundreds of terabytes; storage and processing are the main bottleneck (Buxton et al. 2018).

## Related Methods and Concepts
- [Camera Trapping](camera-trapping.md) — complementary sensor with opposite detection biases.
- [Paired Camera–Acoustic Monitoring](paired-camera-acoustic-monitoring.md) — combined deployment.
- [Soundscape Ecology](../concepts/soundscape-ecology.md) — the theoretical frame PAM serves.

## Source Support
- [Sueur et al. 2008 — Rapid Acoustic Survey for Biodiversity Appraisal](../source-notes/sueur-2008-rapid-acoustic-survey-biodiversity.md) — hand-held, not autonomous, recordings; but establishes the index route of analysis and dawn/dusk chorus sampling.
- [Buxton et al. 2018 — Pairing camera traps and acoustic recorders](../source-notes/buxton-2018-pairing-camera-traps-acoustic-recorders.md)
- [Buxton et al. 2018 — Efficacy of acoustic indices](../source-notes/buxton-2018-efficacy-acoustic-indices-biodiversity.md) — 36 indices vs. manual annotation; Song Meter deployments in US parks.

## Relevance to the Postes project
The pole is, at minimum, a PAM station. Design choices (recorder model, schedule, storage, power) follow from this page.

## Tags
`passive-acoustic-monitoring` `ecoacoustics` `field-methods`
