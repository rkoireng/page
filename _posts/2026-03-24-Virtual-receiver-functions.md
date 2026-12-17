---
layout: post
title: Virtual Receiver Functions via Conditional Diffusion Transformers
tags: [Receiver functions, Diffusion models, Crustal imaging, Anisotropy, Subduction]
feature-img: "assets/img/feature-img/Virtual-RF.png"
thumbnail: "assets/img/feature-img/Virtual-RF.png"
categories: Research
---

## Problem Statement:
Receiver functions (RFs) are widely used to image crustal and upper-mantle structure. Their variation with backazimuth and epicentral distance holds key information about layering and azimuthal anisotropy. In practice, RFs are contaminated by nuisance effects caused by unknown earthquake source signatures and seismic noise. These effects are pseudo-random, non-Gaussian, and share the frequency band of the converted phases, so bandpass filtering cannot remove them. Sparse earthquake coverage across backazimuth and epicentral distance adds a second problem: it biases anisotropy estimates.

Common fixes either average RFs within bins (linear or phase-weighted stacking) or discard low-SNR RFs. Both reduce azimuthal coverage and work poorly when earthquake distribution is uneven. Model-based methods (Radon or curvelet transforms, CCP stacking) assume simple Earth structure and struggle in settings such as subduction zones.

## Methodology:
The key insight is that RFs from earthquakes with similar backazimuth and epicentral distance share **coherent crustal effects**, while their **nuisance effects** differ from one earthquake to the next. We train a **conditional diffusion transformer (DiT)** on real RFs, conditioned on backazimuth, epicentral distance and station location. The model learns the conditional distribution of RFs: tightly clustered along crustal directions and widely spread along nuisance directions.

After training, we draw many RF samples for a chosen condition and average them. The crustal response reinforces, and the nuisance effects, which have zero conditional mean, cancel out. The result is a **virtual RF**. Because the model is conditional, we can also generate virtual RFs at backazimuths and distances that have no earthquakes, which fills coverage gaps. All RFs are used regardless of quality, and no Earth model is needed.

{% include aligner.html images="feature-img/Virtual-RF.png" column=1 %}

*Forward diffusion (top) gradually turns RFs into Gaussian noise. Generation (bottom) denoises random samples into RFs for a given condition. Averaging them gives the virtual RF (star markers).*

## Synthetic Results:
We tested the method on synthetic RFs from a 30 km crust with 8% azimuthal anisotropy and a 20° dipping Moho. Real earthquake source signatures and ambient noise were used, with SNR between 0.1 and 1, and a backazimuth gap from 100° to 120° was left out of the training data.

- Virtual RFs correlate better with the true RFs than linear or phase-weighted averaging. The radial normalized correlation is **0.88** against 0.79 (linear) and 0.83 (phase-weighted). The transverse values are 0.68 against 0.53 and 0.53.
- The virtual radial RFs are largely unaffected by the number of earthquakes in each bin.
- Virtual RFs inside the 100°–120° gap still match the true RFs, so the model interpolates over backazimuth.
- The polarity reversal of the transverse RFs with backazimuth is clearly recovered.

{% include aligner.html images="feature-img/Virtual-RF-synthetic.png" column=1 %}

*Synthetic experiment, radial (left) and transverse (right) RFs by backazimuth: (a) our method, (b) linear averaging, (c) phase-weighted averaging, (d) true RFs. Both averages leave the 100°–120° gap empty and are noisy, while the virtual RFs fill the gap and follow the true RFs.*

## Real Data Results:

**Cascadia subduction zone.** We used 16 stations on southern Vancouver Island and the Olympic Peninsula. Virtual radial RFs image the scattered S-waves (PtS, PptS, PpcS, PscS) from the two-layer subducting Juan de Fuca slab at nearly all stations. These phases are patchy in linearly averaged RFs. The phases at station SAXON suggest the slab extends about 250 km inland from the trench, further than earlier RF studies imaged it. Amplitudes after the slab phases are small, which indicates that nuisance effects are suppressed.

{% include aligner.html images="feature-img/Virtual-RF-cascadia.png" column=1 %}

*Radial RFs along the Cascadia transect at backazimuth 300°: (a) virtual RFs, (b) linearly averaged RFs, (c) the epicentral-distance bins used in (b). Colored lines mark the slab phases PtS, PptS, PpcS, PpmS, PscS and the continental Moho PmS.*

**Southern California.** We used 80 CI-network stations. Anisotropy (fast-axis azimuth and delay time) was estimated by cosine fitting of the Moho PS arrival. Virtual RFs give better-constrained estimates, with smoother misfit surfaces and less trade-off between parameters, because they have full backazimuth coverage. The anisotropy is spatially coherent: it is small in the western Mojave and fault-perpendicular in the Central Transverse Ranges and Western Peninsular Ranges. It is stronger west of the San Andreas Fault than east of it.

{% include aligner.html images="feature-img/Virtual-RF-NBS.png" column=1 %}

*Station NBS: (a) virtual RFs and (b) linearly averaged RFs, with the backazimuth bins of (b) in (c). Panels (d) and (e) show the fit between fast-axis azimuth and delay time for each. The virtual RFs give a single well-defined maximum (ψ = −11°, δt = 0.5 s), while linear averaging gives a stretched, poorly constrained one (ψ = −65°, δt = 0.95 s).*

## Limitations and next steps:
Virtual RFs come from a neural network, so interpolation is not guaranteed to be physically accurate. We check them against held-out RFs, spatial coherence between nearby stations, and smoothness across conditions. Future work includes joint training on several phases (P, S, SKS, PKP), uncertainty quantification from the spread of generated samples, and extension to deeper mantle structure.

## For more detail read: [arXiv:2603.20902](https://arxiv.org/abs/2603.20902)

*Koireng, T. R., Gupta, P., and Bharadwaj, P. (2026). Virtual receiver functions via conditional diffusion transformers for robust crustal imaging. arXiv preprint, Centre for Earth Sciences, Indian Institute of Science.*
