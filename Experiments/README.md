# Experimental Results

This directory provides access to the experimental results associated with the paper:

**A Stagnation- and Diversity-Driven Fuzzy Add-On for Particle Swarm Optimization Evaluated across PSO Variants**

The results are provided as MATLAB data files (`.mat`) to support the reproducibility and transparency of the experimental study.

## Data Availability

The experimental datasets are publicly available in Zenodo:

[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25097554.svg)](https://doi.org/10.5281/zenodo.25097554)

Due to their size, the MATLAB data files are hosted in Zenodo rather than directly in this GitHub repository.

| File | Description |
| --- | --- |
| `Datos30Dims.mat` | Experimental results for 30-dimensional problems. |
| `Datos50Dims.mat` | Experimental results for 50-dimensional problems. |

**Dataset:** https://doi.org/10.5281/zenodo.25097554

## Algorithms

- BLPSO
- BLPSO-Fuzzy
- CLPSO
- CLPSO-Fuzzy
- PSOGSA
- PSOGSA-Fuzzy

## Experimental Setup

- Benchmark suite: 40 test functions.
- Problem dimensions: 30 and 50.
- Independent runs: 30 per algorithm and test function.
- Population size: 50 individuals.

Additional experiments were conducted to analyze the behavior of the fuzzy controller, stagnation, population diversity, parameter adaptation, and the balance between exploration and exploitation.

## Data Description

The MATLAB files contain experimental results and, depending on the experiment, the following information:

- Best fitness values for each independent run.
- Mean, median, and standard deviation.
- Best solution vectors.
- Function evaluation histories.
- Convergence histories.
- Stagnation histories.
- Population diversity histories.
- Inertia weight histories.
- Acceleration coefficient histories.

## Loading the Results

Download the corresponding MATLAB data file from Zenodo and load it into the MATLAB workspace:

```matlab
% Experimental results for 30 dimensions
load('Datos30Dims.mat');

% Experimental results for 50 dimensions
load('Datos50Dims.mat');
```

## Associated Software

The corresponding software release (v1.0.0) is permanently archived in Zenodo:

[![Software DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25097470.svg)](https://doi.org/10.5281/zenodo.25097470)

- **Software version:** v1.0.0
- **Software DOI:** https://doi.org/10.5281/zenodo.25097470
- **GitHub repository:** https://github.com/Luis-AB/Fuzzy
- **GitHub release:** https://github.com/Luis-AB/Fuzzy/releases/tag/v1.0.0

## License

The experimental dataset is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

## Citation

If you use the software or experimental datasets in your research, please cite the corresponding Zenodo records.

These resources are provided to facilitate independent verification, statistical analysis, and reproducibility of the experimental results reported in the manuscript.
