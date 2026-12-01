# IDH Mutation Status Prediction in Gliomas

Predicting the IDH mutation status of gliomas from contrast agent-free brain MRI, and measuring how much the ASL
perfusion sequence helps.

*EE491 Senior Design Project, Electrical and Electronics Engineering, Boğaziçi University. Supervised by
Prof. Esin Öztürk Işık and Prof. İbrahim Alpay Özcan.*

*This is the first semester (2025-2026 Spring) of a two-semester project. The second part (EE492) is in progress in the
2026-2027 Fall semester.*

## Overview

IDH mutation status is a key part of glioma diagnosis, but today it is found through invasive tissue sampling.
This project asks whether it can be predicted from MRI alone, using only sequences that need no contrast agent:
T2w, FLAIR and ASL (a perfusion sequence).

![MRI sequences](figures/sequences.png)

*The three contrast agent-free sequences. Top row: IDH-wildtype, bottom row: IDH-mutant.*

## Data

The project uses the **University of California San Francisco Preoperative Diffuse Glioma MRI (UCSF-PDGM)**
dataset [2]. It is a public dataset, shared through
[The Cancer Imaging Archive](https://doi.org/10.7937/tcia.bdgf-8v37). It contains brain MRI of adult patients
with diffuse glioma, taken before surgery on a 3 T scanner. For each patient it gives several MRI sequences
(including ASL), a tumor segmentation and the IDH mutation status from tumor tissue tests.

This project uses 495 patients from the dataset: 103 IDH-mutant and 392 IDH-wildtype. The patients are split into
training, validation and test sets (297 / 99 / 99), with the same mutant/wildtype ratio in each set.

## Method

- **Model.** A ResNet-18 pretrained on ImageNet. T2w, FLAIR and ASL are its three input channels. It makes a
  prediction for each axial slice, and the slice scores are averaged into one prediction per patient.
- **Soft mask.** The tumor keeps its full intensity and the rest of the brain is dimmed by a factor alpha. The
  model still sees the whole brain but pays more attention to the tumor.

![Soft mask](figures/softmask_alpha.png)

## Results

All numbers are on the test set (99 patients: 21 mutant, 78 wildtype). The best model uses the soft mask with
alpha = 0.5.

| AUC | Sensitivity | Specificity | Precision | F1 | Accuracy |
|---|---|---|---|---|---|
| 0.987 | 0.952 | 0.936 | 0.800 | 0.870 | 0.939 |

**ASL helps.** Every combination of sequences that includes ASL does better than every combination without it:

| Sequences | Test AUC |
|---|---|
| FLAIR | 0.918 |
| T2w | 0.939 |
| T2w + FLAIR | 0.939 |
| ASL | 0.966 |
| FLAIR + ASL | 0.967 |
| T2w + ASL | 0.971 |
| T2w + FLAIR + ASL | 0.987 |

**The soft mask helps a little.** It raises the test AUC from 0.971 (no mask) to 0.987 (alpha = 0.5).

<p align="center"><img src="figures/validation_auc.png" width="55%" alt="Validation AUC"></p>

*Validation AUC during training.*

<p align="center"><img src="figures/gradcam.png" width="55%" alt="Grad-CAM"></p>

*Grad-CAM: the model looks at the tumor and the area around it.*

These results come from a single data split, so they should be seen as preliminary.

The full report is in [report/EE491_final_report.pdf](report/EE491_final_report.pdf).

## Next steps

The project continues in EE492. The code will be shared here, together with the extended version of the project,
after EE492.

## References

1. D. N. Louis et al., "The 2021 WHO Classification of Tumors of the Central Nervous System," *Neuro-Oncology*, 2021.
2. E. Calabrese et al., "The University of California San Francisco Preoperative Diffuse Glioma MRI Dataset," *Radiology: Artificial Intelligence*, 2022.
3. K. He, X. Zhang, S. Ren, J. Sun, "Deep Residual Learning for Image Recognition," *CVPR*, 2016.

## Author

Ömer Yasin Çur, Boğaziçi University, Electrical and Electronics Engineering.
