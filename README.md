# Machine Learning for Hydrogen Storage in Metal-Organic Frameworks

This repository contains datasets, MOF structures, and a trained machine learning model from:

> **"Machine learning-derived stage-specific design rules for metal-organic framework selection in seasonal hydrogen storage"**  
> *Published in Scientific Reports* (2026) 16:4964  
> Raymond Lee, Areen Patil & Yunpeng Zhang

## Overview

We establish quantitative, stage-specific design rules for selecting metal-organic frameworks (MOFs) as pressure-swing adsorption (PSA) adsorbents in underground hydrogen storage (UHS). Using machine learning on 712 experimentally synthesized MOFs, we reveal how optimal geometric parameters shift systematically across withdrawal stages as reservoir pressure declines from 60 to 25 bar and hydrogen purity decreases from 98% to 65%.

**Our workflow integrates:**

- **Geometric characterization** computed using Zeo++ to extract seven pore descriptors: accessible volume, void fraction, pore limiting diameter, largest included sphere diameter, largest free sphere diameter, accessible surface area, and framework density.

- **High-throughput GCMC simulations** of 712 MOFs from CoRE MOF 2024 database across four UHS withdrawal stages using LAMMPS with UFF and DDEC6 charges. Component chemical potentials calculated from pure-component Peng-Robinson equation of state at partial pressures to account for non-ideal gas behavior.

- **Machine learning modeling** performed with 20 regression algorithms benchmarked across five random seeds, with CatBoost selected as best performer achieving R²=0.93 and MAE=0.08 for selectivity prediction with the lowest uncertainty.

- **Explainable AI analysis** applied using SHAP feature importance rankings and partial dependence mapping to identify dominant geometric parameters at each stage and derive quantitative design targets for MOF selection.

## Repository Contents
~~~
Data/
├── Dataset/
│   ├── MOF_UHS_Dataset.csv        # Full dataset
│   └── MOF_UHS_Dataset_Clean.csv  # Cleaned dataset used for ML
└── MOF_Structures/                # MOF structure files (712 frameworks, .cif)

CatBoost/
├── Model.pkl                      # Pre-trained CatBoost model
├── Scaler.pkl                     # Feature scaler
└── Features.pkl                   # Feature list
~~~

## Citation

If you use this code or reference our work, please cite:
```bibtex
@article{Lee2026,
  author={Lee, Raymond W. and Patil, Areen S. and Zhang, Yunpeng},
  title={Machine learning-derived stage-specific design rules for metal-organic framework selection in seasonal hydrogen storage},
  journal={Scientific Reports},
  volume={16},
  pages={4964},
  year={2026},
  doi={10.1038/s41598-026-35073-9}
}
```
