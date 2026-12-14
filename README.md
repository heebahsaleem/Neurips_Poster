
# Beyond a Single Geomodel

### Evaluating Training Diversity in Conditional Diffusion Models for Geological Inpainting

**NeurIPS 2026-Sim2Science Workshop: ML with Imperfect Scientific Models**

Paris, France | December 2026

## Authors

Heebah Saleem¹, Nello Blaser¹, Sergey Alyaev², 
Kristian Fossum², Ahmed Elsheikh³

- ¹ University of Bergen, Norway
- ² NORCE Norwegian Research Centre, Norway
- ³ Heriot-Watt University, United Kingdom

## Overview

This research investigates the influence of geological training 
diversity on the generalization and uncertainty quantification 
of diffusion-based models for geological inpainting.

We employ Denoising Diffusion Probabilistic Models (DDPMs) 
with RePaint to generate plausible geological realizations 
conditioned on observed subsurface information, supporting 
uncertainty-aware decision-making in geosteering.

## Research Question

Does increasing the number of geological realizations used 
during training improve generalization to unseen geology?

## Experimental Setup

Three training configurations are evaluated:

| Model | Training Geomodels | Training Patches |
|-------|-------------------:|-----------------:|
| M1    | 1                  | 2,200            |
| M2    | 2                  | 4,400            |
| M3    | 4                  | 8,800            |

Each configuration is trained using eight random seeds, 
resulting in 24 independently trained models evaluated 
on a held-out geological realization.

Evaluation metrics include:

- Variogram Mean Absolute Error (MAE)
- Percentile coverage
- Spatial uncertainty
- Run-to-run variability

## Key Findings

- M3 achieved the lowest average variogram error.
- Improvements from increased training diversity were 
  comparable to variability across random seeds.
- Statistical tests did not establish significant differences 
  between the training configurations.
- All configurations exhibited undercoverage on average.

These findings highlight the importance of repeated training 
experiments when evaluating generative models for scientific 
applications.

## Paper and Poster

- [Paper — OpenReview](https://openreview.net/forum?id=bCX8JKkc1L)
- [Paper — PDF](./NIPS_Workshop.pdf)
- [NeurIPS 2026 Poster — PDF](./NeurIPS_Beyond_a_Single_Geomodel.pdf)

## Repository Structure

    Neurips_Poster/
    ├── NIPS_Workshop.pdf
    ├── NeurIPS_Beyond_a_Single_Geomodel.pdf
    ├── main.tex
    ├── M1.png
    ├── M2.png
    ├── M3.png
    ├── NeurIPS_Logo_White_Text.png
    ├── UiB_NegativMidtstilt_ENG.png
    ├── norce_logo.png
    └── README.md

The repository contains the workshop paper, conference 
poster, LaTeX source, and supporting figures.

## Data and Code Availability

The geological datasets and model implementation are not 
included in this repository.

## Citation

If you find this research useful, please cite:

Saleem, H., Blaser, N., Alyaev, S., Fossum, K., 
and Elsheikh, A. (2026).
Beyond a Single Geomodel: Evaluating Training Diversity 
in Conditional Diffusion Models for Geological Inpainting.
NeurIPS 2026, Sim2Science Workshop.

## Acknowledgements

This research is conducted as part of the DISTINGUISH project.

## Contact

Heebah Saleem  
PhD Research Fellow in Machine Learning  
University of Bergen, Norway  

Email: heebah.saleem@uib.no

## Keywords

Diffusion Models · Geological Inpainting · Geosteering ·
Uncertainty Quantification · Generative AI · Training Diversity ·
Scientific Machine Learning
