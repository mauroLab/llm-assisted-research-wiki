---
title: "Acoustic Indices"
type: concept
tags: [acoustic-indices, ecoacoustics, soundscape-ecology, biodiversity-monitoring]
related: [soundscape-ecology, passive-acoustic-monitoring, acoustic-niche-hypothesis, jerome-sueur, rachel-buxton]
created: 2026-12-12
updated: 2026-12-12
---

# Acoustic Indices

> Partial treatment (two sources). Planned sources: Bradfer-Lawrence et al. 2019, Alcocer et al. 2022.

## Definition
"A mathematical summary of the distribution of acoustic energy" in a recording (Buxton et al. 2018, *Conservation Biology*), used as a rapid proxy for biological sound activity without identifying species. More than 60 indices exist. Families include alpha (within-recording: e.g., acoustic complexity, entropy, acoustic activity, roughness), beta (between-recording dissimilarity), ratio indices (biophony/anthrophony, soundscape index), and exceedance levels (L10–L90). Whether they track biodiversity is contested.

## Origin: the H and D indices (Sueur et al. 2008)
The first community-level indices. The premise: more species, partitioning acoustic space, produce a more heterogeneous chorus.
- **Acoustic entropy H** (α): Shannon evenness of the amplitude envelope over time (Ht) × Shannon evenness of the mean spectrum (Hf). Range [0, 1]; ~0 for a pure tone, ~1 for random noise. In simulations it rose logarithmically with species number (1–10 species).
- **Acoustic dissimilarity D** (β): half the summed absolute difference between two envelopes (Dt) × between two spectra (Df). Range [0, 1]; rose linearly with the number of unshared species (R² = 0.908).
- Field test: lower H in a degraded than in an intact Tanzanian forest; D separated the two forests.
- Built-in weakness: because noise maximizes H, broadband insects (cicadas), wind, water and human noise can inflate it.

## What the evidence says so far
- Single indices can discriminate sites with contrasting disturbance in small samples (Sueur et al. 2008: 1 spot per forest, 29 recordings).
- Combinations of indices in random-forest models predicted sound richness, diversity and counts well in temperate terrestrial sites (cross-validated R² 0.78–0.86 in Table 1; 0.94–0.97 in-model) and poorly in marine sites (R² 0.31–0.40); single indices are weaker (Buxton et al. 2018b).
- Predictions saturate at high diversity (>15 species / 300 sounds per sample); the authors caution against applying indices in high-biodiversity equatorial regions without further research.
- Most informative in that study: roughness, acoustic activity, acoustic richness. Literature-wide, indices failed to relate to biological information in 26% of tests.
- Insect, weather and anthropogenic sounds degrade predictions; saturated soundscapes and fast impulsive sounds are a problem at coarse (1-s, one-third-octave) resolution.
- Indices predict *sound* diversity, not number of individuals.

## Key Thinkers
- [Jérôme Sueur](../authors/jerome-sueur.md) — introduced the acoustic entropy (H) and dissimilarity (D) indices.
- [Rachel T. Buxton](../authors/rachel-buxton.md) — large-scale test of 36 indices against manual annotation.

## Related Concepts
- [Soundscape Ecology](soundscape-ecology.md) — the frame in which indices were developed.
- [Acoustic Niche Hypothesis](acoustic-niche-hypothesis.md) — several indices assume frequency/time partitioning.
- [Anthropogenic Noise](anthropogenic-noise.md) — confounds index-based predictions; some indices (anthrophony ratio) measure it directly.
- [Passive Acoustic Monitoring](../methods/passive-acoustic-monitoring.md) — the data source.

## Source Support
- [Sueur et al. 2008 — Rapid Acoustic Survey for Biodiversity Appraisal](../source-notes/sueur-2008-rapid-acoustic-survey-biodiversity.md) — origin of H and D.
- [Buxton et al. 2018 — Efficacy of acoustic indices](../source-notes/buxton-2018-efficacy-acoustic-indices-biodiversity.md) — main empirical source.
- [Buxton et al. 2018 — Pairing camera traps and acoustic recorders](../source-notes/buxton-2018-pairing-camera-traps-acoustic-recorders.md) — passing mention.

## Open Questions
- Which indices are robust enough to track temporal change at the poles, especially in insect- and anuran-rich tropical sites?
- Is H at a tropical site measuring diversity or broadband insect noise?
- Can indices computed on-device replace storing raw audio?

## Tags
`acoustic-indices` `ecoacoustics` `biodiversity-monitoring`
