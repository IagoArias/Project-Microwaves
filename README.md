# Atmospheric Profile Retrieval from Microwave Brightness Temperatures

Machine learning pipeline for retrieving vertical atmospheric temperature profiles ($T$) from satellite microwave brightness temperature ($BT$) measurements across multiple frequency channels.

## Overview

Passive microwave sounders measure thermal radiation emitted by atmospheric constituents—primarily oxygen ($\text{O}_2$, 50–70 GHz) for temperature profiling and water vapor ($\text{H}_2\text{O}$) for humidity profiling. Because $\text{O}_2$ is well-mixed in the atmosphere, brightness temperatures at different frequencies correspond to emissions from distinct altitude (pressure) levels.

This repository evaluates dimensionality reduction techniques and regression models for mapping multi-channel brightness temperatures to vertical atmospheric temperature profiles, alongside altitude-dependent error visualization.

## Project Structure

```text
├── data/
│   └── MW_instr2.nc          # NetCDF dataset containing BT spectra, noise (Sigma), and atmospheric profiles
├── notebooks/
│   └── Final.ipynb       # Main analysis, model training, cross-validation, and visualization notebook
|        Others.ipynb      # Some other notebook for EDA and visualization purposes
└── README.md
