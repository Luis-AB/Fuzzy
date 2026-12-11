# Experimental Results

This directory contains the experimental results associated with the paper:

**A Stagnation- and Diversity-Driven Fuzzy Add-On for Particle Swarm Optimization Evaluated across PSO Variants**

The results are provided as MATLAB data files (`.mat`) to support the reproducibility and transparency of the experimental study.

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

The experimental results can be accessed directly in MATLAB using:

```matlab
load('filename.mat');
