# Drought Resilience Event-Based Framework

Supplementary materials for: ***Assessing ecosystem resilience to drought: an event-based framework*** (Torrassa et al., in production, Environmental and Sustainability Indicators).

## Overview

This repository contains the notebook and data to reproduce the figures presented in the manuscript.

## Requirements

Conda environment file with requirements: **`env_medrou.yml`**.

1. Create the environment

```bash
conda env create -f env_medrou.yml
```

1. Activate the environment

```bash
conda activate env_medrou
```

## Contents

### Notebook

- **`Analyses&Figures.ipynb`** - Main analysis notebook with visualizations and statistical results
- **`settings.json`** - Settings names for sites and land cover classes

### Data

- **`MedMask.tif`** - Mediterranean Basin Biome mask
- **`LCCS_2010_1km.tif`** - Mediterranean Basin Land Cover Classes layer (2010)
- **`ai_1981_2010.tif`** - Mediterranean Basin Aridity Index
- **`DEM_med_1km.tif`** - Mediterranean Basin Digital Elevation Model

- **`BurnedArea_2_{site}.tif`** - Burned Area for single site

- **`drought_obs.csv`** - Vegetation response to observed droughts episodes for all sites
- **`surrogate_stattest.csv`** - vegetation response to observed droughts episodes for all sites
