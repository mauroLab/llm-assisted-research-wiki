---
title: "Rapid Acoustic Survey for Biodiversity Appraisal"
type: source-note
author: "Jérôme Sueur, Sandrine Pavoine, Olivier Hamerlynck, Stéphanie Duvail"
date: 2008
source-type: article
tags: [acoustic-indices, acoustic-entropy, acoustic-dissimilarity, biodiversity-monitoring, soundscape-ecology, acoustic-niche, information-theory]
created: 2026-12-12
updated: 2026-12-12
---

# Rapid Acoustic Survey for Biodiversity Appraisal

**Author:** [Jérôme Sueur](../authors/jerome-sueur.md), Sandrine Pavoine, Olivier Hamerlynck, Stéphanie Duvail (MNHN Paris; Oxford; CEH Wallingford; IRD Nairobi)
**Year:** 2008
**Source type:** article, *PLoS ONE* 3(12): e4065 — https://doi.org/10.1371/journal.pone.0004065 — CC BY
**Raw file:** [raw/articles/sueur-2008-rapid-acoustic-survey-biodiversity.pdf](../../raw/articles/sueur-2008-rapid-acoustic-survey-biodiversity.pdf)

## Summary

The founding paper of community-level [acoustic indices](../concepts/acoustic-indices.md). Instead of identifying species, the authors treat the sound of a whole animal community as a signal and measure its heterogeneity. They introduce an α index, **acoustic entropy H** (temporal × spectral Shannon evenness), and a β index, **acoustic dissimilarity D** (temporal × spectral difference between two recordings). Both are validated on simulated choruses of known composition and then applied to two Tanzanian coastal forests, where the degraded forest shows lower H and a distinct acoustic composition.

## Key Claims

- **Change of unit.** Species inventories (all-taxa inventories, rapid assessments with morphospecies) are costly and invasive; acoustic survey moves the unit of analysis to the community and its chorus (p. 1–2).
- **Theoretical premise: partitioning makes richness audible.** More species produce more distinct simultaneous signals, raising heterogeneity. Because species compete for acoustic space and should evolve species-specific frequency/time patterns to avoid masking (the [acoustic niche](../concepts/acoustic-niche-hypothesis.md) logic), partitioning further increases heterogeneity — more so in stable than in perturbed communities (p. 2).
- **H index.** Temporal entropy Ht = Shannon entropy of the normalized amplitude envelope (Hilbert transform), divided by log2(n); spectral entropy Hf = same over the mean STFT spectrum. H = Ht × Hf, in [0, 1]: near 0 for a pure tone, near 1 for random noise (p. 2–3).
- **D index.** Dt and Df = half the summed absolute difference between two envelopes or two spectra (after Faith et al. 1987); D = Dt × Df, in [0, 1] (p. 3).
- **Validation by simulation.** 45 western Palaearctic species (15 birds, 15 amphibians, 15 insects), 30-s recordings with random amplitudes. H (300 choruses of 1–10 species) ranged 0.369–0.948 and rose logarithmically with richness (H = 0.1176·log(S) + 0.6107); its SD fell from 0.140 (1 species) to 0.051 (10 species). D (240 choruses of 7 species) rose linearly with the number of unshared species, from 0.022 to 0.191 (D = 0.0268·S′, R² = 0.908) (p. 4–5).
- **Field application.** Two dry lowland coastal forests in the Rufiji valley, Tanzania, 50 km apart: Ngumburuni (logged since colonial times) and Kichi Hills (very selectively logged before 1992, unexploited since). Hand-held omnidirectional microphone at 2 m + Edirol R-09 (44.1 kHz, 16 bit); 15-min recordings at dawn (6:00), dusk 1 (17:30) and dusk 2 (18:30) for 5 days per forest, April 2007: 30 sessions, 450 min, one discarded for heavy rain. 170 Hz high-pass filter against wind (p. 3).
- **Field result.** H was higher in the intact forest (0.891 ± 0.023, n = 14) than in the degraded one (0.836 ± 0.030, n = 15; Kruskal-Wallis P = 8.57×10⁻⁵), and rose from dawn to dusk only in the intact forest. D separated the forests (db-RDA, P < 0.001); Ward clustering misclassified only one recording, a dusk session in the degraded forest in which a dominant cicada happened to be silent (p. 4–5).
- **Interpretation.** The intact forest may host three distinct daily acoustic communities with little overlap, the degraded one a single overlapping community dominated by one cicada species. Because H measures evenness, a few dominant species lower it, as with Shannon or Simpson diversity (p. 6–7).
- **Caveats stated by the authors.** Higher error with very few species; broadband noise-like songs (cicadas) and wind, water or human noise can inflate H; a ~200 Hz high-pass filter is suggested; the method needs testing on larger samples and on sites with known fauna (p. 5, 7).
- **Confounds worth noting.** The degraded forest was warmer, drier, less windy and less cloudy (authors argue temperature stayed in a non-limiting range). *Not discussed by the authors:* the recording spots differ in altitude (41 m vs. 575 m), and n = 1 spot per forest.

## Connections

**Concepts:** [Acoustic Indices](../concepts/acoustic-indices.md) · [Acoustic Niche Hypothesis](../concepts/acoustic-niche-hypothesis.md) · [Soundscape Ecology](../concepts/soundscape-ecology.md) · [Anthropogenic Noise](../concepts/anthropogenic-noise.md)
**Methods:** [Passive Acoustic Monitoring](../methods/passive-acoustic-monitoring.md) (note: here recordings were hand-held, not autonomous)
**Authors:** [Jérôme Sueur](../authors/jerome-sueur.md)
**Debates:** none yet — candidate: *Do acoustic indices measure biodiversity?*
**Related source notes:**
- [Buxton et al. 2018 — Efficacy of acoustic indices](buxton-2018-efficacy-acoustic-indices-biodiversity.md) — tests spectral and temporal entropy (the components of H) among 36 indices a decade later; confirms that insect and weather sound degrade index predictions, and that β indices like D are impractical at scale.
- [Buxton et al. 2018 — Pairing camera traps and acoustic recorders](buxton-2018-pairing-camera-traps-acoustic-recorders.md)
- [Research Map: Eco-Acoustic Structural Isomorphism](mauro-2026-research-map-eco-acoustic-structural-isomorphism.md) — the "acoustic homeostasis" hypothesis gives an ecological counterpart to the research map's interest in soundscapes as self-organized structure.
**Projects:** [Postes de monitoreo acústico](../projects/postes-monitoreo-acustico/index.md)

## Direct Quotes

> "We suggest to forego species or morphospecies identification used by ATBI and RBA respectively but rather to tackle the problem at another evolutionary unit, the community level." (p. 1)

> "Acoustic space is a single resource that has to be shared by competitive singing species." (p. 2)

> "H will tend towards 0 for a single pure tone, increases with the number of frequency bands and amplitude modulations, and tends towards 1 for a random noise." (p. 3)

> "Our diversity index H measures the evenness of the acoustic space." (p. 6)

> "The following hypothesis can be drawn from our results: the intact forest would be close to an acoustic stable state while the degraded forest would have moved away from this acoustic homeostasis." (p. 7)

> "As our method does not require specific skills, biodiversity estimation through acoustics can be undertaken by non-scientists." (p. 7)

## Open Questions

- H tends to 1 for random noise: in an insect- or cicada-saturated tropical site, does high H mean high diversity or just broadband noise? (Buxton et al. 2018 found insect sound degraded index models.)
- The field test has one spot per forest and differing altitude and weather; how much of the H difference is degradation?
- For the poles: Ht and Hf are cheap to compute on-device from envelopes and mean spectra — could the poles log H and pairwise D continuously to track temporal change?
- For Mauro's frame: the paper reads a soundscape through Shannon's information theory and speaks of "acoustic homeostasis" and a "stable state" disturbed by degradation. This invites a reading in terms of self-organization far from equilibrium, but the paper itself makes no thermodynamic claim — any such link is Mauro's interpretive move, not the source's.
- The authors note a prior study by Sueur (2002) on sound partitioning in a multispecies cicada community from Mexico — possible regional reference for the project.

## Tags
`acoustic-indices` `acoustic-entropy` `acoustic-dissimilarity` `biodiversity-monitoring` `acoustic-niche` `information-theory`
