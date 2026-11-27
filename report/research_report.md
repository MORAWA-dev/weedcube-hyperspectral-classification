# Spectral and spatial contributions to hyperspectral crop and weed classification
**Author:** Ibrahim Kabore | 27 November 2026 | Independent educational research (AI-assisted implementation).

## Research context
Billy Graham Ram’s 2024 NDSU dissertation, *A Comprehensive Approach for Weed Classification Using Proximal Hyperspectral Imaging and Open-Source Tools*, motivates this secondary analysis. Its abstract describes spectral classification of soybean and Palmer amaranth, resource-aware hyperspectral deep learning and the public WeedCube dataset. Chapter 5 describes the seven-species dataset; this project independently tests classical spectra, reduced-band models and spatial-spectral CNNs on those images. It is not a reproduction of every dissertation experiment or an official dataset release.

## Dataset and methods
Independent educational research using the USDA hyperspectral dataset (https://doi.org/10.15482/USDA.ADC/25306255). 160 source images, 224 bands, seven species, 32,000 patches of 15 x 15 pixels. Image-level split: 125 development images and 35 reserved images, five per species. Vegetation masks used full-spectrum information; reduced-band results are conditional on this preprocessing. The classical pipeline uses mean spectra, chemometric preprocessing and fold-local feature selection. Derivative RF was the prespecified primary classical model. CNNs use source-image-separated folds, probability averaging across patches and minimum validation image log loss for checkpoint selection; the retrospective CNN evaluation uses five-fold ensembles. Seed 42 for CNN development.

## Data audit
| species         | split       |   images |   patches |   occupancy |
|:----------------|:------------|---------:|----------:|------------:|
| canola          | development |       15 |      3000 |      0.8922 |
| canola          | holdout     |        5 |      1000 |      0.8927 |
| kochia          | development |       15 |      3000 |      0.7255 |
| kochia          | holdout     |        5 |      1000 |      0.7490 |
| ragweed         | development |       15 |      3000 |      0.7193 |
| ragweed         | holdout     |        5 |      1000 |      0.7151 |
| redroot_pigweed | development |       35 |      7000 |      0.8826 |
| redroot_pigweed | holdout     |        5 |      1000 |      0.9032 |
| soybean         | development |       15 |      3000 |      0.9519 |
| soybean         | holdout     |        5 |      1000 |      0.9464 |
| sugarbeet       | development |       15 |      3000 |      0.8670 |
| sugarbeet       | holdout     |        5 |      1000 |      0.8636 |
| waterhemp       | development |       15 |      3000 |      0.8586 |
| waterhemp       | holdout     |        5 |      1000 |      0.8664 |

## Classical retrospective holdout
| model                |   macro_f1 |   accuracy |   balanced_accuracy |
|:---------------------|-----------:|-----------:|--------------------:|
| raw_RF               |     0.9383 |     0.9429 |              0.9429 |
| derivative_RF        |     0.9711 |     0.9714 |              0.9714 |
| SNV_SVM              |     1.0000 |     1.0000 |              1.0000 |
| PCA_5_SVM            |     0.9711 |     0.9714 |              0.9714 |
| spaced_ANOVA_30_SVM  |     0.8540 |     0.8571 |              0.8571 |
| RFE_15_RF            |     0.8232 |     0.8286 |              0.8286 |
| mRMR_proxy_5_SVM     |     0.8506 |     0.8571 |              0.8571 |
| random_5_SVM_seed42  |     0.8181 |     0.8286 |              0.8286 |
| random_5_SVM_seed43  |     0.8866 |     0.8857 |              0.8857 |
| random_5_SVM_seed44  |     0.8325 |     0.8286 |              0.8286 |
| random_15_SVM_seed42 |     0.8221 |     0.8286 |              0.8286 |
| random_15_SVM_seed43 |     0.8866 |     0.8857 |              0.8857 |
| random_15_SVM_seed44 |     0.8540 |     0.8571 |              0.8571 |
| random_30_SVM_seed42 |     0.8221 |     0.8286 |              0.8286 |
| random_30_SVM_seed43 |     0.8866 |     0.8857 |              0.8857 |
| random_30_SVM_seed44 |     0.8540 |     0.8571 |              0.8571 |

## CNN development (five folds)
| mode        |   image_f1_mean |   patch_f1_mean |   patch_f1_std |   image_loss_mean |
|:------------|----------------:|----------------:|---------------:|------------------:|
| 1D          |          1.0000 |          0.8146 |         0.0108 |            0.3714 |
| 2D          |          1.0000 |          0.8475 |         0.0186 |            0.2535 |
| 3D          |          1.0000 |          0.9331 |         0.0125 |            0.1032 |
| 3D_SHUFFLED |          1.0000 |          0.9307 |         0.0171 |            0.1134 |
| 5S          |          0.8343 |          0.4597 |         0.0252 |            1.1520 |

## CNN retrospective holdout
| model   |   macro_f1 |   accuracy |   balanced_accuracy |
|:--------|-----------:|-----------:|--------------------:|
| 1D      |     0.9711 |     0.9714 |              0.9714 |
| 2D      |     1.0000 |     1.0000 |              1.0000 |
| 3D      |     1.0000 |     1.0000 |              1.0000 |

## Paired ablation
|   fold |   3D_minus_shuffled_patch_f1 |   shuffled_minus_3D_image_loss |   2D_minus_5S_image_f1 |   2D_minus_5S_patch_f1 |
|-------:|-----------------------------:|-------------------------------:|-----------------------:|-----------------------:|
| 0.0000 |                       0.0174 |                         0.0323 |                 0.1347 |                 0.3718 |
| 1.0000 |                       0.0104 |                         0.0310 |                 0.2170 |                 0.3664 |
| 2.0000 |                      -0.0079 |                        -0.0075 |                 0.1442 |                 0.4123 |
| 3.0000 |                      -0.0001 |                         0.0099 |                 0.2457 |                 0.4194 |
| 4.0000 |                      -0.0080 |                        -0.0144 |                 0.0871 |                 0.3690 |

Mean original-minus-shuffled patch F1: 0.235 percentage points. The effect is small and inconsistent across folds; this does not establish equivalence. Mean five-band 2D-minus-MLP patch F1: 38.78 percentage points. This comparison changes architecture and pixel count, so it does not isolate spatial organization. Classical SNV SVM and the 2D/3D CNN ensembles achieve the same image-level holdout F1 in these saved results. Band-selection results should be compared against random controls; five PCA components are not five physical bands.

## Limitations
Greenhouse imagery, no field validation. Biological plant/session independence and exact wavelength calibration are unverified. Image-level separation does not guarantee biological independence. The 35-image holdout was inspected during classical experiments before CNN development; CNN results are retrospective, not fresh external confirmation. The development folds also select checkpoints. Fold SD is descriptive, not independent-seed uncertainty. Patches overlap and inherit image labels, so patch scores are not pixel segmentation accuracy or independent sample counts. Mask coverage is not mask accuracy. No calibration or operational performance claim. Shuffled CNN and five-band MLP were evaluated only in development. Classical single fitted models and CNN ensembles differ in training procedure. Implementation is AI-assisted.

## Reproducibility
See the exported CSVs and figures. Raw cubes and checkpoints are not included in the report package. No model training is performed by notebook 07.

## References
- Ram, B. G. (2024). *A Comprehensive Approach for Weed Classification Using Proximal Hyperspectral Imaging and Open-Source Tools*. PhD dissertation, North Dakota State University.
- Ram, B. G., Mettler, J., Howatt, K., Ostlie, M., & Sun, X. (2024). WeedCube: Proximal hyperspectral image dataset of crops and weeds for machine learning applications. *Data in Brief*, 56, 110837. https://doi.org/10.1016/j.dib.2024.110837
- Dataset: https://doi.org/10.15482/USDA.ADC/25306255.v1

## Figures

### 1D Confusion

![1D_confusion](figures/1D_confusion.png)

### 2D Confusion

![2D_confusion](figures/2D_confusion.png)

### 3D Confusion

![3D_confusion](figures/3D_confusion.png)

### Classical Cv

![classical_cv](figures/classical_cv.png)

### Cnn Image Loss

![cnn_image_loss](figures/cnn_image_loss.png)

### Cnn Patch F1

![cnn_patch_f1](figures/cnn_patch_f1.png)

### Combined Holdout

![combined_holdout](figures/combined_holdout.png)

### Development Spectra

![development_spectra](figures/development_spectra.png)

### Five Band Ablation

![five_band_ablation](figures/five_band_ablation.png)

### Mask Coverage

![mask_coverage](figures/mask_coverage.png)

### Permutation Null

![permutation_null](figures/permutation_null.png)

### Spatial Ablation

![spatial_ablation](figures/spatial_ablation.png)

## Archive provenance
Reconstructed from the executed notebook 07 in Google Drive, not a rerun of training. CSVs are extracted from displayed tables (rounded precision). PNGs are the original embedded notebook figures, not the higher-resolution PDF/PNG exports. Truncated tables are not reconstructed: advanced_band_cv, band_stability, final_selected_bands, grouped_importance, permutations. Original per-class reports and raw prediction CSVs were unavailable in the connected results folder. The original 48-file archive is not represented as recovered.
