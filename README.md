# Gabriel Chiazor Unomah

**BSc Physics · University of Lagos · Lagos, Nigeria**

During my undergraduate fieldwork in [Eruwa, Oyo State](https://github.com/TheABZ/geophysical-eruwa-suite), I used electrical resistivity imaging and vertical electrical sounding to assess groundwater potential. Different layer models can fit the same sounding, so **how much can a good fit tell us about what’s underground?**

I use Python, NumPy and SciPy to test forecasts on unseen trajectories, compare numerical solutions with exact ones and investigate discrepancies in published models.

## Selected research projects

### [Dynamical Systems and Koopman Lab](https://github.com/TheABZ/dynamical-systems-and-koopman-lab)

For the Van der Pol oscillator, I compared dynamic mode decomposition (DMD) with extended DMD (EDMD) using cubic features. Each of 32 splits used four training trajectories and eight unseen starts. Free-running cubic EDMD had lower error on **32 of 32 splits at step 1**, **1 of 32 at step 50** and **24 of 32 at step 100**.

![Van der Pol forecast errors over 100 steps. Free cubic EDMD loses its early lead over DMD and later recovers. Re-lifting gives the lowest median error at step 50.](https://raw.githubusercontent.com/TheABZ/dynamical-systems-and-koopman-lab/main/reference/robustness.png)

In a free forecast, the predicted value of x³ can drift away from the cube of the predicted position x. Recomputing the polynomial features from each predicted state reduced the median step-50 root mean square error from **0.895 to 0.070** with the same fitted matrix and no new measurements.

[Forecast notebook](https://github.com/TheABZ/dynamical-systems-and-koopman-lab/blob/main/notebooks/05_forecast_drift.ipynb) · [3,200 forecast comparisons](https://github.com/TheABZ/dynamical-systems-and-koopman-lab/blob/main/reference/splits.csv) · [Study design](https://github.com/TheABZ/dynamical-systems-and-koopman-lab/blob/main/docs/methods.md#paired-forecast-study) · [Run the lab](https://github.com/TheABZ/dynamical-systems-and-koopman-lab#run-locally)

### [Computational Fluid Dynamics Lab](https://github.com/TheABZ/computational-fluid-dynamics-lab)

I started with heat diffusion along a rod and across a square plate, two cases with exact solutions. With the time step proportional to the square of the grid spacing, halving the spacing cut the error roughly fourfold in both cases. On the plate, going from 64 to 128 intervals per axis took **4,096 time steps instead of 1,024**.

These benchmarks isolate diffusion. I’d like to vary the time step on a fixed grid next, then extend the lab to fluid flow.

[Convergence and stability plots](https://github.com/TheABZ/computational-fluid-dynamics-lab/blob/main/reference/analysis.png) · [Error data](https://github.com/TheABZ/computational-fluid-dynamics-lab/blob/main/reference/convergence.csv) · [Solver tests](https://github.com/TheABZ/computational-fluid-dynamics-lab/blob/main/tests/test_diffusion.py) · [Run the lab](https://github.com/TheABZ/computational-fluid-dynamics-lab#run-the-lab)

### [GeoSeis AI](https://github.com/TheABZ/geoseis-ai)

I built a browser workbench for fitting layered Earth models to measured or synthetic sounding data. It also plots seismic ray paths and exports figures and residuals.

**[Try the inversion](https://theabz.github.io/geoseis-ai/)** on the default synthetic aquifer. Select **Run auto-inversion**, then **Reveal True Model**. The fitted middle layer is about **17.7 m** thick. The [model that generated the noisy data](https://github.com/TheABZ/geoseis-ai/blob/main/docs/js/ves/presets.mjs) used **19 m**.

[Workbench guide](https://github.com/TheABZ/geoseis-ai#interactive-browser-workbench) · [Inversion code](https://github.com/TheABZ/geoseis-ai/blob/main/docs/js/ves/inversion.mjs) · [Synthetic acoustic benchmark](https://github.com/TheABZ/geoseis-ai/blob/main/examples/benchmark.png) · [Benchmark metrics](https://github.com/TheABZ/geoseis-ai/blob/main/examples/metrics.json)

### [Nonlinear vibration absorber](https://github.com/TheABZ/electro-magnetomechanical-nes)

In a replication study of [Cadiou et al. (2022)](https://doi.org/10.1016/j.jsv.2021.116508), I calculated a locked resonance of **5.945 Hz** from the published parameters. The plotted peak is near **4.85 Hz**. I kept the [original frequency sweeps](https://github.com/TheABZ/electro-magnetomechanical-nes/blob/main/results/RESULTS.md) separate from a [stiffness calibration](https://github.com/TheABZ/electro-magnetomechanical-nes/blob/main/CALIBRATION.md). The discrepancy remains open.

## Teaching

I've taught mathematics and physics to 300+ secondary school and university students. Through THEABZBRAND, I built [Physics Concept Router](https://theabz.github.io/physics-concept-router/) to help students compare related problems, check assumptions and see when an equation applies. [Explore the source](https://github.com/TheABZ/physics-concept-router).

[LinkedIn](https://www.linkedin.com/in/gabriel-unomah-56730023a/) · [Essays on Substack](https://substack.com/@gabrielunomah) · [Teaching enquiries](https://wa.me/2348131010817) · [All repositories](https://github.com/TheABZ?tab=repositories)
