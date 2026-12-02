# 2D Semiconductor Contact & Screening Regime Analysis

## Overview

This project explores physical and electronic descriptors relevant to **two-dimensional (2D) semiconductor contacts and screening regimes** using standardized Principal Component Analysis (PCA), explained-variance scree diagnostics, and PC1–PC2 biplots. It includes a fallback data-loading path so the PCA workflow runs cleanly even if earlier preprocessing cells are skipped.

## What This Project Covers

* **Physics Descriptor Selection:** Standardizes 2D electronic, energetic, dielectric, and mass/structural descriptors (`optb88vdw_bandgap`, `formation_energy_peratom`, `exfoliation_energy`, `eps_inplane_mean`, `epsz`, `eps_anisotropy`, and `log_mass_ratio`) so differing physical scales do not dominate component loadings.
* **Scree & Explained-Variance Analysis:** Tracks individual and cumulative explained variance across principal components against an 80% cumulative variance benchmark.
* **Regime Biplot & Loading Vectors:** Visualizes samples across contact/screening regimes (`Near-Ohmic / Narrow-Gap`, `Moderate-Barrier Semiconductor`, and `Wide-Gap Schottky`) alongside scaled loading vectors (`project2_cell3_pca.png`).
* **Resilient Data Initialization:** Provides a fallback initialization from `dft_2d` when `clean` is not already defined in the active notebook session.

## Why It Matters for 2D Materials & Contact Research

Understanding how band gaps, dielectric anisotropy, energetics, and layer mass/thickness descriptors co-vary helps organize candidate 2D semiconductors by screening regime before running detailed first-principles contact or heterostructure calculations.
