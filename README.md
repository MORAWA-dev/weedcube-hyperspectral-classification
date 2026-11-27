# WeedCube hyperspectral classification

Independent educational secondary analysis by Ibrahim Kabore (AI-assisted implementation), inspired by Billy Graham Ram's 2024 dissertation and the WeedCube dataset described in Data in Brief (https://doi.org/10.1016/j.dib.2024.110837).

160 greenhouse images; 224 bands; seven species; 32,000 overlapping 15 × 15 patches; image-level split of 125 development and 35 reserved images. Five development folds.

| Model | Development image macro F1 | Development patch macro F1 | Retrospective reserved image macro F1 |
|---|---:|---:|---:|
| Derivative RF | 1.0000 | n/a | 0.9711 |
| SNV SVM | 0.9902 | n/a | 1.0000 |
| 1D CNN | 1.0000 | 0.8146 | 0.9711 |
| Five-band 2D CNN | 1.0000 | 0.8475 | 1.0000 |
| 3D CNN | 1.0000 | 0.9331 | 1.0000 |
| Shuffled 3D CNN | 1.0000 | 0.9307 | n/a |
| Five-band MLP | 0.8343 | 0.4597 | n/a |

Original 3D vs shuffled: +0.235 percentage points patch F1, inconsistent across folds. Five-band 2D vs MLP: +38.78 points, confounded by architecture and pixel count. Supervised band selection did not consistently outperform random controls.

## Reproduction
Run notebooks in numbered order in Colab with the original USDA dataset (https://doi.org/10.15482/USDA.ADC/25306255.v1), under `WeedCube_Project` on mounted Drive. Execute 02C for full extraction; 04/04B/04C before CNNs; 06A extracts patches, 06B through 06E train, 06F retrospectively evaluates saved checkpoints, and 07 generates a report. CPU suffices for reporting; CUDA is needed for CNN training. The dependencies are indicative, not a locked environment. Read `report/research_report.md` for full results, figures, caveats and provenance.

## Limitations
The reserved set had already been inspected during classical development. CNN evaluation is retrospective; no external field validation. Plant/session independence and wavelength calibration are unverified. Overlapping patches inherit image labels, so patch scores are not segmentation accuracy. Full-spectrum masks precede reduced-band experiments; fold variability is descriptive. No raw cubes, large processed arrays or checkpoints are distributed. Consult source dataset terms before redistribution.
