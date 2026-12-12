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
**Raw file:** [raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.pdf](../../raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.pdf) (bibliographic pointer: [.md](../../raw/articles/buxton-2018-efficacy-acoustic-indices-biodiversity.md))

## Summary

A literature review of [acoustic indices](../concepts/acoustic-indices.md) plus an empirical test of whether they can stand in for manual counts of animal sounds. The authors computed 36 indices on recordings from US national parks and protected lands (temperate terrestrial sites in California and Colorado; marine sites in Everglades NP) and used random-forest models to predict sound richness, Shannon diversity and total number of biological sounds, against ground truth from trained technicians. Combined indices predicted terrestrial bioacoustic activity well but marine activity poorly, and accuracy fell when insects, weather or [anthropogenic noise](../concepts/anthropogenic-noise.md) were present.

## Key Claims

- **The index landscape is crowded and unevenly validated.** Web of Science review (1900–April 2017): 71 papers applying 69 unique indices (the abstract says "over 60"); 35 indices had been used just to characterize biodiversity. Across studies, indices were not significantly related to biological information 26% of the time (n = 151 tests); only 50% of the β (between-recording) indices tested were; no study had tested channel-variation (stereo) indices against biological information. Most studies were terrestrial and in the US, few in equatorial biomes; on average 17 sites and 950 h of recordings (p. 1179–1180).
- **Design.** Recordings from 9 sites in Sequoia & Kings Canyon NP (CA), 34 in the Piceance Basin (CO) and 8 marine sites in Everglades NP (FL); Song Meters, plus Edirol R-05 / Roland R26 in the Everglades only; 2–155 days per site, 2014–2016. Analysed sub-samples: Piceance, first 30 s of every 5 min from three random 2-h dawn recordings at 27 sites (972 min); Sequoia, twelve random 10-min clips from 4-h dawn recordings at 9 sites (1080 min); Everglades, random 10-min samples each hour at 7 sites plus a continuous 24 h at 1 site (7980 min) (p. 1176–1177). Audio was converted to calibrated 1-s one-third-octave-band SPLs (Leq,1s, 12.5–8000 Hz) because this needs less storage and computation than WAV files and lets different recorders be calibrated to absolute levels; biological-sound indices used 1.6–8 kHz on land and 200–500 Hz in water. β and channel-variation indices were excluded. 36 indices were computed (e.g., acoustic complexity, acoustic activity, acoustic richness, roughness, spectral persistence, spectral and temporal entropy, biophony, anthrophony ratio, soundscape index, L10–L90 exceedance levels).
- **Ground truth.** Trained technicians (tested to >90% correct identification) annotated recordings; on land only birds were identified to species (≈7% of bird sounds left as grouped unknowns), since insects and mammals were <1% of sounds; marine sounds were grouped by structure and snapping shrimp were not counted. 52 species/sound types were found at Piceance, 80 at Sequoia, 15 in the Everglades. Response variables are richness, Shannon diversity and total number of biological *sounds* (sound types), not counts of individuals.
- **Terrestrial result.** Random forests with 8–19 index covariates predicted richness (R² = 0.97), Shannon diversity (R² = 0.97) and total biological sounds (R² = 0.94) (results text and Fig. 3; abstract: R² ≥ 0.94, MSE ≤ 170.2). Most important indices: count of acoustic activity, roughness and acoustic richness (richness model); roughness, acoustic activity, acoustic richness (Shannon); roughness, spectral persistence, acoustic richness (total sounds). Individual indices were poor predictors. Predictions were good at low and high diversity, less reliable at intermediate levels, and plateaued above 15 species and 300 sounds (p. 1180–1181).
- **Marine result.** Weak prediction (R² = 0.31 richness, 0.35 Shannon, 0.40 total sounds), so marine data were dropped from further analysis. Reasons given: aquatic biological sounds overlap in frequency with anthropogenic sources, and impulsive sounds such as snapping shrimp defeat 1-s resolution; new marine-specific indices are needed (p. 1181–1182).
- **Background sound degrades indices.** Insect sounds significantly increased model residuals for richness, diversity and total sounds; rain and other weather sounds also raised residuals; anthropogenic sounds significantly raised residuals for diversity and total sounds (p. 1180).
- **Combinations beat single indices.** Flexible multi-index models with predictor selection outperform any single index; beta and channel-variation indices are less practical at scale.
- **Limits — important for tropical sites.** Because predictions saturate at high diversity, the authors warn this may limit "the utility of indices in high biodiversity, equatorial regions" (p. 1182). 1-s, one-third-octave resolution suits North American birds (calls of 0.5–2 s) but may fail with very high diversity, continuous vocalizers, saturated acoustic space (noise, wind) and fast impulsive sounds such as insects; widening bands also flatten high-frequency diversity. Standardized processing and ground-truthing are recommended.

> **Verified against the PDF (2026-12-12) — two real inconsistencies in the paper itself, not extraction errors:**
> - **Sites.** Recordings came from 51 sites (9 + 34 + 8), but the abstract says 43. The analysed sub-samples cover 27 + 9 terrestrial sites and 7 hourly-sampled marine sites (+1 continuous), and 27 + 9 + 7 = 43; the paper does not state this explicitly, so this reconciliation is an inference.
> - **R² / MSE.** Table 1 (p. 1179) reports lower values for the same three models: richness MSE 1.01, R² 0.86; Shannon MSE 0.12, R² 0.78; total sounds MSE 558.7, R² 0.81. The methods say final models were chosen by bootstrapped cross-validation on MSE and R² "between test data and predicted values", while Fig. 3 says its R² is "calculated from random-forest models". So Table 1 is probably held-out performance and the 0.94–0.97 figures are in-model fit (inference, not stated). The abstract's MSE ≤ 170.2 matches neither Table 1's 558.7 for total sounds. **When citing, prefer Table 1's more conservative figures.**

## Connections

**Concepts:** [Acoustic Indices](../concepts/acoustic-indices.md) · [Soundscape Ecology](../concepts/soundscape-ecology.md) · [Anthropogenic Noise](../concepts/anthropogenic-noise.md) · [Acoustic Niche Hypothesis](../concepts/acoustic-niche-hypothesis.md)
**Methods:** [Passive Acoustic Monitoring](../methods/passive-acoustic-monitoring.md)
**Authors:** [Rachel T. Buxton](../authors/rachel-buxton.md)
**Debates:** none yet — candidate: *Do acoustic indices measure biodiversity?* (with Alcocer et al. 2022 meta-analysis)
**Related source notes:** [Buxton et al. 2018 — Pairing camera traps and acoustic recorders](buxton-2018-pairing-camera-traps-acoustic-recorders.md) (same lead author and group; that review cites this paper for indices that "reflect bioacoustic activity")
- [Sueur et al. 2008 — Rapid Acoustic Survey for Biodiversity Appraisal](sueur-2008-rapid-acoustic-survey-biodiversity.md) — origin of the entropy and dissimilarity indices tested here (spectral/temporal entropy; β indices).
**Projects:** [Postes de monitoreo acústico](../projects/postes-monitoreo-acustico/index.md)

## Direct Quotes

> All quotes checked against the PDF in `raw/` (2026-12-12).

> "Acoustic indices (i.e., a mathematical summary of acoustic energy) offer a relatively rapid method" (p. 1174)

> "Performance of index models was negatively affected by insect, weather, and anthropogenic sounds." (p. 1174)

> "An acoustic index is a mathematical summary of the distribution of acoustic energy" (p. 1176)

> "Acoustic indices were less reliable at predicting bioacoustic activity in marine environments." (p. 1182)

> "Thus, combinations of acoustic indices are more effective at predicting bioacoustic activity, rather than single indices" (p. 1182)

> "Thus, acoustic indices may be better proxies of bioacoustic activity below high diversity thresholds, potentially limiting the utility of indices in high biodiversity, equatorial regions, where further research is needed before indices are applied." (p. 1182)

## Open Questions

- The study predicts *sound* diversity, not number of individuals: what is the path from indices to the project's goal of population counts? (Likely needs species classifiers + density methods, e.g. Marques et al. 2013.)
- How well would these terrestrial results transfer to Mexican sites? The authors themselves flag high-diversity equatorial regions, and insect sounds (dense in the tropics) degraded predictions. A local ground-truthing study seems a prerequisite.
- What sampling schedule is sufficient? The paper does not report a required recording duration (see Bradfer-Lawrence et al. 2019).
- Should the poles store calibrated one-third-octave SPL summaries on-device (cheap) in addition to, or instead of, raw audio?
- For Mauro's frame: the index is a sign of a sign — a compression of acoustic energy standing in for biological activity. When does that semiotic shortcut hold?

## Tags
`acoustic-indices` `passive-acoustic-monitoring` `biodiversity-monitoring` `random-forest` `anthropogenic-noise`
