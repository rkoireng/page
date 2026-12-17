---
layout: post
title: Low-velocity layer atop the 410 km discontinuity and lithospheric thickness
tags: [Receiver functions, Mantle transition zone, 410-LVL, Lithosphere, Neural fields]
feature-img: "assets/img/feature-img/LVL410-map.png"
thumbnail: "assets/img/feature-img/LVL410-map.png"
categories: Research
---

*AGU Annual Meeting 2026 poster, San Francisco, 7-11 December 2026. Tiente Rengneichuong Koireng and Pawan Bharadwaj, Indian Institute of Science, Bangalore.*

## Background: the 410-LVL and its receiver-function signature
The mantle transition zone (MTZ) lies between the 410 km and 660 km discontinuities. According to the **transition-zone water filter model** (Bercovici and Karato, 2003), the MTZ is wadsleyite-dominated and can hold far more water (up to about 2-3 wt%) than the olivine-dominated upper mantle above it (about 0.2 wt%). When material upwells across the 410, it releases water and can partially melt. This gives a thin **low-velocity layer (410-LVL)** sitting on top of the 410 km discontinuity.

In receiver functions (RFs), a P wave converts to an S wave at the 410 (the 410Ps phase). A 410-LVL adds a second conversion, 410LVLPs, which arrives just before the 410Ps phase. I modelled this with PyRaysum (Audet and Bloch, 2022) for an IASP91-based model with the LVL's shear velocity reduced by 3%, 5% or 7%. The result is a precursory shoulder on the 410Ps arrival in the averaged RF.

{% include aligner.html images="feature-img/LVL410-signature.png" column=1 %}

*Left: the water-filter model and the converted phases 410Ps and 410LVLPs. Right: the synthetic Earth model A with a 410-LVL, its RFs by slowness, and the averaged RF after 410Ps correction. RFs computed with PyRaysum.*

## A pitfall: lithospheric multiples can mimic the 410-LVL
A low-velocity layer in the lithosphere, at around 120 km depth, produces a multiple (PpPs) whose timing overlaps the window of the 410-LVL conversion. In a second synthetic model I added a lithospheric LVL, and its multiples from the top and the base of that layer land near the 410LVLPs time. A shoulder before 410Ps is therefore not, on its own, proof of a 410-LVL. The inversion has to be able to tell the two apart.

{% include aligner.html images="feature-img/LVL410-pitfall.png" column=1 %}

*Top: two lithospheric multiples (PpPs) from the top and base of a lithospheric LVL at about 120 km. Bottom: Earth model B with both a lithospheric LVL and a 410-LVL, and its RFs. The multiples cross the 410LVLPs window.*

## Method: neural-field inversion of binned RFs
- **A mesh-free model of the mantle.** The Vs model is a small neural network (an implicit neural representation, Tancik et al., 2020) that maps depth to Vs relative to SEMUCB-WM1. Each slowness and backazimuth bin modulates a shared network. No grid or layer count is fixed in advance, so sharp jumps like the 410 and thin layers can appear where the data require them.
- **Tuned on held-out data, then tested layer by layer.** The data are 2,956 bins from 196 stations. The strength of lateral coupling and the stopping point are chosen by the fit to held-out events. A likelihood scan then tests each bin: does adding a layer above its own 410 improve the fit, or does removing one?
- **Data.** 196 stations across the networks IU, II, G, IC, CN, AU, GT, GE, PS, MN, IM, AI, AK, MY and NC.

## Results
**Inverted profiles.** For stations such as KONO, TAOE, CHTO and FFC, the inverted Vs profile for each backazimuth bin is compared with the absolute Vs of SEMUCB-WM1 (French and Romanowicz, 2014). Shading marks depths where the inverted Vs is lower than in the model.

{% include aligner.html images="feature-img/LVL410-profiles.png" column=1 %}

*Inverted Vs profiles for each backazimuth bin (black) against SEMUCB-WM1 (blue) at stations KONO, TAOE, CHTO and FFC.*

**Four classes of 410-LVL evidence.** Bins are grouped by the velocity profile around 410 km:

| Class | Evidence | Bins |
|---|---|---|
| C1 | strong 410-LVL | 135 |
| C2 | moderate 410-LVL | 147 |
| C3 | weak 410-LVL | 160 |
| C4 | very weak 410-LVL | 239 |

{% include aligner.html images="feature-img/LVL410-classes.png" column=1 %}

*Mean Vs profile around the 410 for each class (shading shows the spread), with a representative station and the share of bins in each class. The map shows where KONO, TAOE, CHTO and FFC are.*

**Link to lithospheric thickness.** For each class I compared the lithosphere-asthenosphere boundary (LAB) depth from LithoRef18 (Afonso et al., 2019) and the tectonic setting from the global province maps of Hasterok et al. (2022):

| Class | C1 | C2 | C3 | C4 |
|---|---|---|---|---|
| Mean LithoRef18 LAB depth (km) | 107 | 119 | 118 | 121 |
| Share of bins in oceanic provinces | 0.28 | 0.26 | 0.18 | 0.17 |
| Share of sectors on craton or shield | 0.11 | 0.17 | 0.26 | 0.21 |

The strongest 410-LVL (C1) is found where the lithosphere is thinnest and more often in oceanic provinces. It is least common over craton and shield. The differences in mean LAB depth are modest (107 km against about 120 km), so this is a trend across many bins rather than a sharp split.

{% include aligner.html images="feature-img/LVL410-map.png" column=1 %}

*Left: global map of the classes (pie sectors are backazimuth sectors) over LithoRef18 LAB depth, with craton boundaries. Right: mean LithoRef18 thickness by class, and the table summarizing it.*

## Hypothesis: edge-driven flow feeds the 410-LVL
One possible explanation is edge-driven convection. Cold downwellings form beneath the margins of a cratonic keel (about 250 km thick) and upwellings form beneath the adjacent thin lithosphere (King and Anderson, 1998). Buoyant material rising beneath a continent is also channelled along the base of the lithosphere toward thinner regions (Ebinger and Sleep, 1998). Deep upwelling is deflected away from the keel, so the vertical flux through the 410 is weak under cratonic edges and interiors and strong just outboard of them.

This makes a testable prediction: **410-LVLs should concentrate just outboard of cratons, and be weak beneath craton edges and interiors.** The pattern above is consistent with it, but the poster presents this as a hypothesis, not a result.

{% include aligner.html images="feature-img/LVL410-hypothesis.png" column=1 %}

*Flow-diversion schematic: cold edge drips beneath the keel margin, deep upwelling deflected toward thinner lithosphere, strong LVL flux outboard of the craton and weak LVL beneath it.*

## References
- Afonso, J. C., et al. (2019). A global reference model of the lithosphere and upper mantle from joint inversion and analysis of multiple data sets. *Geophys. J. Int.*, 217, 1602-1628.
- Audet, P., and Bloch, W. (2022). PyRaysum: Software for modeling ray-theoretical body-wave propagation (v1.0.0). Zenodo.
- Bercovici, D., and Karato, S. (2003). Whole-mantle convection and the transition-zone water filter. *Nature*, 425, 39-44.
- Ebinger, C. J., and Sleep, N. H. (1998). Cenozoic magmatism throughout east Africa resulting from impact of a single plume. *Nature*, 395, 788-791.
- French, S. W., and Romanowicz, B. A. (2014). Whole-mantle radially anisotropic shear velocity structure from spectral-element waveform tomography. *Geophys. J. Int.*, 199(3), 1303-1327.
- Hasterok, D., et al. (2022). New maps of global geological provinces and tectonic plates. *Earth-Sci. Rev.*, 231, 104069.
- King, S. D., and Anderson, D. L. (1998). Edge-driven convection. *Earth Planet. Sci. Lett.*, 160, 289-296.
- Tancik, M., et al. (2020). Fourier features let networks learn high frequency functions in low dimensional domains. *Adv. Neural Inf. Process. Syst.*, 33.
