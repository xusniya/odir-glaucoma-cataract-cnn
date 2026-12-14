# Lightweight CNNs for Eye-Level Glaucoma and Cataract Detection on ODIR

Code accompanying the manuscript:

> X. Turdiqulova and O. Baxodirova, "Lightweight Convolutional Neural Networks for Eye-Level Glaucoma and Cataract Detection in Fundus Photographs: A Leakage-Controlled Comparison on the ODIR Dataset," submitted to *Babylonian Journal of Artificial Intelligence*, 2026.

![Pipeline](figures/fig1_pipeline.png)

## Summary

Four ImageNet-pretrained CNNs (EfficientNet-B0, ResNet50, DenseNet121, MobileNetV3-Large) are compared for **eye-level, multi-label** detection of glaucoma and cataract on the OIA-ODIR dataset under a leakage-controlled protocol:

- duplicate audit (pixel correlation r ≥ 0.99 inside the fundus disc; 11 duplicate images and 1 non-fundus image removed);
- patient-level train/validation split (no patient in both subsets);
- 3 random seeds per architecture, identical training recipe;
- 95% confidence intervals by patient-clustered bootstrap (2000 resamples) and paired bootstrap tests;
- leakage experiment (random eye-level split), subgroup analyses and Grad-CAM.

Main result (on-site test, final MobileNetV3-Large model):

| Label | AUC (95% CI) | Sensitivity | Specificity |
|---|---|---|---|
| Glaucoma | 0.938 (0.909–0.963) | 0.904 | 0.798 |
| Cataract | 0.987 (0.978–0.994) | 0.853 | 0.975 |

No pairwise AUC difference between the four architectures was statistically significant (all p > 0.08). Full numbers are in `results/summary_results.json`.

## Repository structure

```
notebooks/
  01_data_preparation.ipynb       # download OIA-ODIR, derive eye-level labels from keywords
  02_training_and_evaluation.ipynb # exclusions, patient-level split, training (4 CNNs x 3 seeds),
                                   # evaluation, bootstrap CIs, leakage experiment, Grad-CAM
results/summary_results.json       # all reported metrics
results/odir_duplicates_final.csv  # 11 duplicate image pairs (r >= 0.99) found by the audit
figures/                           # figures used in the manuscript
```

Notebook comments and markdown cells are written in Uzbek; code and variable names are in English. `01_data_preparation.ipynb` also contains sections for a separate fracture-detection project (FracAtlas); those sections can be skipped.

## How to reproduce

1. Open the notebooks in Google Colab (T4 GPU is sufficient) or locally with `pip install -r requirements.txt`.
2. Run `01_data_preparation.ipynb` to download OIA-ODIR and build `odir_eye_level_labels.csv`.
3. Copy the duplicate list `results/odir_duplicates_final.csv` (11 image pairs flagged by the audit) into the same results folder.
4. Run `02_training_and_evaluation.ipynb` from top to bottom. Training resumes automatically if the Colab session is interrupted.

## Data

OIA-ODIR is publicly available at <https://github.com/nkicsl/OIA-ODIR>. The repository does not redistribute the dataset; only a few example thumbnails appear inside the Grad-CAM figure.

## License

Code: MIT License. The dataset is subject to its own license terms.

## Contact

Xusniya Turdiqulova — xusniyaturdiqulova@gmail.com — ORCID [0009-0007-6129-9148](https://orcid.org/0009-0007-6129-9148)
Muhammad al-Khwarizmi Tashkent University of Information Technologies, Tashkent, Uzbekistan
