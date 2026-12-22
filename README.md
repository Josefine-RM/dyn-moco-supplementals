# Motion compensation in dynamic PET and its effect on kinetic modelling and model-selection: supplementary material

Supplementary material for:

> Josefine R. Madsen, André H. Dias, Lars C. Gormsen, Mikkel H. Vendelbo, Anders B. Rodell, David Pigg, Noah Birge, Joshua Schaefferkoetter, Paul Schleyer, Bruce Spottiswoode, Ole L. Munk. **Motion Compensation Improves Lesion Quantification, Parametric Imaging, and Kinetic Model Selection in Dynamic Whole-Body [¹⁸F]FDG PET.** *[Journal]* [Year];[Volume]:[Pages]. [DOI]

**Live version:** https:/Josefine-RM.github.io/dyn-moco-supplementals/

---

## Overview

This repository contains the supplementary material for a study on motion compensation in dynamic PET and its effect on parametric imaging and kinetic model selection. The framework applies two methods to every frame of a dynamic series:

1. **Data-driven gating (DDG)** to compensate for respiratory motion within the frame.
2. **WarpCT**, an AI-based registration of the CT to the non-attenuation-corrected (NAC) PET frame. The registered CT is used for attenuation and scatter correction when the frame is reconstructed.

The repository provides:

| Resource | Description |
|---|---|
| Interactive dashboard | Kinetic modelling, model selection and lesion trajectories for all lesions, with and without motion compensation |
| Videos | Example dynamic PET series reconstructed without (Standard) and with (MC) motion compensation |

## Repository structure

```
.
├── README.md
├── .gitignore
├── docs/                      Published website (GitHub Pages source)
│   ├── index.html             Landing page with links and videos
│   ├── dashboard.html         Interactive dashboard (data embedded)
│   └── videos/                Example dynamic PET series (.mp4)
└── data/                      Local input folder for the lesion data (not tracked)
```

## Dashboard

Open `docs/dashboard.html` in a web browser (or use the live version above). No installation is required, and all processing takes place in the browser.

**Lesion selection.** The I&I and Cancer groups can be switched on and off independently. All plots, group means and statistics update accordingly.

### Tab 1: Kinetic modelling and model selection

Paired plots compare Standard and MC reconstructions for each lesion:

- Patlak slope, intercept and AIC
- Logan slope, intercept and AIC
- ΔAIC = AIC<sub>Logan</sub> − AIC<sub>Patlak</sub>

Negative ΔAIC indicates a lower AIC for the Logan model (reversible behaviour); positive ΔAIC indicates a lower AIC for the Patlak model (irreversible behaviour). Each plot shows the p-value of a paired test (paired t-test or Wilcoxon signed-rank test, selectable). Hovering over a lesion highlights it in all plots; clicking displays its time–activity curve (kBq against minutes) with the Patlak and Logan fits, the model parameters, and the frame-to-frame movement.

### Tab 2: Movement and trajectories

Lesion centre-of-mass trajectories are shown for the Standard and MC reconstructions on a common scale. Any combination of the posterior (AP), cranial (CC) and medio-lateral (ML) directions can be selected for the axes. Trajectories are cumulative drift relative to the first analysed frame; line colour indicates time post-injection, and the bold line is the mean of the displayed lesions. Hovering and clicking behave as in Tab 1.

## Videos

The videos in `docs/videos/` show the 5 examples of dynamic series reconstructed with and without motion compensation in coronal and sagittal view.

## Data availability

All data in this repository are anonymised. The study was approved by The Central Denmark Region Committees on Health Research Ethics (1-10-72-131-24). The repository contains lesion-level kinetic parameters, time–activity curves and lesion trajectories (embedded in the dashboard) and anonymised example videos. Raw PET data are not included.

## License

Code and dashboard: MIT License. Data and videos: CC BY 4.0.

## Contact

Josefine Rosenskjold Madsen

Department of Nuclear Medicin, Aarhus University Hospital

jrm@clin.au.dk
