---
title: "Efficacy of extracting indices from large-scale acoustic recordings to monitor biodiversity"
type: source-note
author: "Rachel T. Buxton, Megan F. McKenna, Mary Clapp, Erik Meyer, Erik Stabenau, Lisa M. Angeloni, Kevin Crooks, George Wittemyer"
date: 2018
source-type: article
tags: [acoustic-indices, passive-acoustic-monitoring, biodiversity-monitoring, random-forest, anthropogenic-noise, field-methods]
created: 2026-12-12
updated: 2026-12-12
---

# Efficacy of extracting indices from large-scale acoustic recordings to monitor biodiversity

**Author:** [Rachel T. Buxton](../authors/rachel-buxton.md), Megan F. McKenna, Mary Clapp, Erik Meyer, Erik Stabenau, Lisa M. Angeloni, Kevin Crooks, George Wittemyer (Colorado State University; US National Park Service Natural Sounds and Night Skies Division; UC Davis; Sequoia & Kings Canyon and Everglades National Parks)
**Year:** 2018
**Source type:** article, *Conservation Biology* 32(5): 1174–1184 — https://doi.org/10.1111/cobi.13119 — CC BY
**Raw file:** [raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.md](../../raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.md) (pointer; PDF still to be added)

## Summary

A literature review of [acoustic indices](../concepts/acoustic-indices.md) plus an empirical test of whether they can stand in for manual counts of animal sounds. The authors computed 36 indices on recordings from US national parks and protected lands (temperate terrestrial sites in California and Colorado; marine sites in Everglades NP) and used random-forest models to predict sound richness, Shannon diversity and total number of biological sounds, against ground truth from trained technicians. Combined indices predicted terrestrial bioacoustic activity well but marine activity poorly, and accuracy fell when insects, weather or [anthropogenic noise](../concepts/anthropogenic-noise.md) were present.

## Key Claims

- **The index landscape is crowded and unevenly validated.** The review found more than 60 indices (69 in the main text, from 71 papers); "channel-variation" indices had never been tested against biological information, and beta (between-recording) indices were significant in about half the tests where used.
- **Design.** Song Meter recorders (plus Edirol/Roland recorders in the Everglades), deployed 2–155 days per site in 2014–2016. Dawn sub-samples on land (Piceance Basin, CO; Sequoia & Kings Canyon NP, CA); hourly 10-min samples in the Everglades. Audio converted to calibrated 1-s one-third-octave-band sound pressure levels (12.5 Hz–8 kHz), from which 36 indices were computed (e.g., acoustic complexity, acoustic activity, acoustic richness, roughness, spectral persistence, spectral and temporal entropy, biophony, anthrophony ratio, soundscape index, L10–L90 exceedance levels).
- **Ground truth.** Technicians annotated spectrograms in Raven Pro while listening; birds identified to species where possible; insects and mammals were <1% of sounds; anthropogenic and geophysical sounds classified separately. Individuals could not be distinguished, so the response variables are *sound* richness/diversity/counts, not population counts.
- **Terrestrial result.** Random forests combining indices predicted richness, Shannon diversity and total sound count with high accuracy (abstract: R² ≥ 0.94, MSE ≤ 170.2). Roughness, acoustic activity and acoustic richness were the most important predictors. Predictions were less reliable at intermediate diversity and plateaued above roughly 15 species / 300 sounds per sample.
- **Marine result.** Poor prediction (abstract: R² ≤ 0.40, MSE ≥ 195); new indices designed for aquatic soundscapes (e.g., snapping-shrimp-dominated) are needed.
- **Background sound degrades indices.** Insect and weather sounds increased model error for all responses; anthropogenic sounds increased error for diversity and total sounds but not richness.
- **Combinations beat single indices.** Flexible multi-index models with predictor selection outperform any single index; beta and channel-variation indices are less practical at scale.
- **Limits.** The 1-s, one-third-octave resolution may miss fast impulsive sounds (insects, shrimp) and struggle in saturated soundscapes. Tests outside the US and in other biomes, standardized processing and ecological ground-truthing are recommended.

> ⚠️ Numerical inconsistencies in the extracted text: the abstract gives 43 sites, while the methods appear to list 9 + 34 terrestrial + 8 marine; and the R² values in Table 1 (0.86 / 0.78 / 0.81) appeared lower than those in the abstract and results text. These may be extraction errors or differences between the full and the analysed site sets. Verify against the PDF before citing numbers.

## Connections

**Concepts:** [Acoustic Indices](../concepts/acoustic-indices.md) · [Soundscape Ecology](../concepts/soundscape-ecology.md) · [Anthropogenic Noise](../concepts/anthropogenic-noise.md) · [Acoustic Niche Hypothesis](../concepts/acoustic-niche-hypothesis.md)
**Methods:** [Passive Acoustic Monitoring](../methods/passive-acoustic-monitoring.md)
**Authors:** [Rachel T. Buxton](../authors/rachel-buxton.md)
**Debates:** none yet — candidate: *Do acoustic indices measure biodiversity?* (with Alcocer et al. 2022 meta-analysis)
**Related source notes:** [Buxton et al. 2018 — Pairing camera traps and acoustic recorders](buxton-2018-pairing-camera-traps-acoustic-recorders.md) (same lead author and group; that review cites this paper for indices that "reflect bioacoustic activity")
**Projects:** [Postes de monitoreo acústico](../projects/postes-monitoreo-acustico/index.md)

## Direct Quotes

> ⚠️ From machine-extracted text of the open-access PDF; verify against the PDF.

> "Acoustic indices (i.e., a mathematical summary of acoustic energy) offer a relatively rapid method" (p. 1174)

> "Performance of index models was negatively affected by insect, weather, and anthropogenic sounds." (p. 1174)

> "An acoustic index is a mathematical summary of the distribution of acoustic energy" (p. 1176)

> "Acoustic indices were less reliable at predicting bioacoustic activity in marine environments." (p. 1182)

> "Thus, combinations of acoustic indices are more effective at predicting bioacoustic activity, rather than single indices" (p. 1182)

## Open Questions

- The study predicts *sound* diversity, not number of individuals: what is the path from indices to the project's goal of population counts? (Likely needs species classifiers + density methods, e.g. Marques et al. 2013.)
- How well would these terrestrial results transfer to Mexican sites with dense insect and anuran choruses, which degraded predictions here?
- What sampling schedule is sufficient? The paper does not report a required recording duration (see Bradfer-Lawrence et al. 2019).
- Should the poles store calibrated one-third-octave SPL summaries on-device (cheap) in addition to, or instead of, raw audio?
- For Mauro's frame: the index is a sign of a sign — a compression of acoustic energy standing in for biological activity. When does that semiotic shortcut hold?

## Tags
`acoustic-indices` `passive-acoustic-monitoring` `biodiversity-monitoring` `random-forest` `anthropogenic-noise`
