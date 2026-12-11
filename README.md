# Fuzzy
A Stagnation- and Diversity-Driven Fuzzy Add-On for Particle Swarm Optimization Evaluated across PSO Variants

## Abstract

## Abstract

The effectiveness of Particle Swarm Optimization (PSO) is closely related to the parameters governing particle movement. This study investigates a Mamdani fuzzy inference system designed as an external adaptive mechanism for regulating the inertia weight (ω) and a variant-specific acceleration coefficient. Parameter adjustments are performed at each iteration using two indicators of the search process: global fitness stagnation and dimension-wise population diversity. In PSOGSA, the adapted acceleration coefficient controls the contribution of gravitational acceleration to particle movement.

The fuzzy mechanism is incorporated into BLPSO, CLPSO, and PSOGSA to examine its effectiveness across different learning strategies. The experimental evaluation considers 40 benchmark functions in 30 and 50 dimensions, with 30 independent runs per configuration. Statistical comparisons using the Wilcoxon rank-sum test reveal that the effectiveness of the proposed mechanism depends on the underlying algorithm. Out of 80 comparisons per variant, CLPSO achieves 63 significant improvements and 6 losses, PSOGSA obtains 49 improvements and 13 losses, and BLPSO records 40 improvements and 27 losses.

The analysis of the recorded search trajectories suggests that the fuzzy mechanism guides the three variants toward a similar operating point, with greater apparent benefits for algorithms that otherwise maintain exploratory behavior.

<img width="3200" height="990" alt="fuzzyflow" src="https://github.com/user-attachments/assets/1830dd3c-899c-44c2-bda8-7f78d0ab34ea" />


## Software and Data Availability

The source code and experimental datasets associated with this study
are publicly available and permanently archived in Zenodo.

### Software

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25097470.svg)](https://doi.org/10.5281/zenodo.25097470)

- **Version:** v1.0.0
- **DOI:** https://doi.org/10.5281/zenodo.25097470
- **Release:** [v1.0.0](https://github.com/Luis-AB/Fuzzy/releases/tag/v1.0.0)

### Experimental Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25097554.svg)](https://doi.org/10.5281/zenodo.25097554)

- **DOI:** https://doi.org/10.5281/zenodo.25097554
- Experimental results for 30 and 50 dimensions.
- Additional information: [Experiments](./Experiments)
