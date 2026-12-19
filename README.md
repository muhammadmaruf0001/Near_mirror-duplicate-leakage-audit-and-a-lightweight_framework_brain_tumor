# Towards Trustworthy Brain Tumor MRI Benchmarks: Mirrored Near-Duplicate Leakage and a Leakage-Audited Lightweight Multi-Task Network

**Md Mahmudul Islam Maruf, Md Junaid, Hajera Sultana, Md Naimul Islam Rafi, Akash Hasnat**

Code, split manifests and per-slice results for the paper *"Towards Trustworthy Brain Tumor MRI Benchmarks: Mirrored Near-Duplicate Leakage and a Leakage-Audited Lightweight Multi-Task Network for Segmentation and Classification"* (manuscript under review).

📄 **Paper:** [manuscript (PDF)](paper/manuscript.pdf) · [supplementary material (PDF)](paper/supplementary_material.pdf)

![Study overview](figures/fig1_overview.png)

## In one paragraph

Public brain tumor MRI collections are merged from overlapping sources, so a test slice often has a near-identical twin in training, frequently **mirrored or rotated**. On BRISC 2025, **703 of 1,000 official test slices (70.3%)** have such a twin, while a plain cosine audit finds only 45.5%. Retraining the same network with and without the leaked slices shows that leakage raises Dice by **4.9 points** and accuracy by **6.4 points** on exposed slices, and still by 2.2 and 4.0 points when training-set size and class counts are held equal. On the near-duplicate-controlled split, **LBN-F** (LightBoundaryNet-F, 2.15 M parameters, 0.59 GMACs), which segments the tumor and classifies its type in one pass, leads five tuned baselines and matched YOLO11 models in every seed, at both 128 × 128 and 256 × 256 pixels, and reaches 0.905 zero-shot accuracy on the duplicate-free part of a second public collection.

## Key results

| | Result |
|---|---|
| Test slices with a direct or mirrored training near-duplicate | **70.3%** (plain cosine: 45.5%) |
| Leakage effect on exposed slices, official split − controlled split | Dice **+4.9** [3.9, 6.0], accuracy **+6.4** [4.8, 8.1] |
| Same, at equal training-set size and class counts | Dice **+2.2** [1.5, 2.9], accuracy **+4.0** [2.7, 5.4] |
| LBN-F, controlled BRISC test, 128 px, 5 seeds | Dice **0.788 ± 0.004**, accuracy **0.924 ± 0.003**, ECE 0.026 |
| Lead over baselines (every seed, claim gate passed) | Dice +0.038 to +0.115, accuracy +7.5 to +24.0 points |
| LBN-F at 256 px (seeds 42, 123, 2024) | Dice **0.810**, accuracy **0.930**; lead over MobileNetV2-U-Net 0.073 Dice |
| BDNeuro-MRI images duplicating BRISC | **40.0%** (2,374 of 5,941) |
| Zero-shot accuracy on the clean BDNeuro-MRI remainder (4,277 images) | **0.905** vs 0.793 for the best baseline |
| Efficiency vs a standard U-Net | 3.6× fewer parameters, 5.1× fewer MACs, 1.2× faster on CPU |

### Results on the controlled split at 128 px and 256 px

**128 × 128 px** (all models, five seeds, cluster-averaged Dice on tumor-bearing test slices; accuracy on all 1,000 test slices)

| Model | Params | Dice | Tumor-type accuracy |
|---|---|---|---|
| **LBN-F (ours)** | 2.15 M | **0.788** | **0.924** |
| LBN-F-R (ours, degradation-aware) | 2.15 M | 0.776 | 0.927 |
| MobileNetV2-U-Net | 3.17 M | 0.750 | 0.849 |
| Attention U-Net | 7.92 M | 0.698 | 0.684 |
| U-Net (standard) | 7.83 M | 0.695 | 0.690 |
| U-Net (parameter-matched) | 2.50 M | 0.688 | 0.777 |
| TransUNet-style | 2.35 M | 0.673 | 0.757 |
| YOLO11n-seg (scratch, matched) | 2.84 M | 0.655 | 0.876* |

\* Tumor-type accuracy of the matched three-class YOLO11n-seg variant (2.84 M parameters), which predicts the tumor type with its masks.

**256 × 256 px** (LBN-F and the strongest baseline, seeds 42, 123 and 2024)

| Model | Params | Dice (128 → 256 px) | Tumor-type accuracy (128 → 256 px) |
|---|---|---|---|
| **LBN-F (ours)** | 2.15 M | 0.785 → **0.810** | 0.926 → **0.930** |
| MobileNetV2-U-Net | 3.17 M | 0.748 → 0.737 | 0.828 → 0.858 |

At 256 px LBN-F's Dice lead over the strongest baseline widened from 0.038 to 0.073 (95% CI 0.063–0.083, every seed).

## Figures

| | |
|---|---|
| ![Workflow](figures/fig2_workflow.png) | ![Architecture](figures/fig2b_architecture.png) |
| Study workflow | LBN-F architecture |
| ![Leakage](figures/fig3_leakage.png) | ![Clean results](figures/fig4_clean_results.png) |
| Near-duplicate leakage and its effect | Results on the controlled split |
| ![Resolution](figures/fig7_resolution.png) | ![Second collection](figures/fig5_second_collection.png) |
| Results at both input resolutions | Duplicate-audited second collection |
| ![Trust](figures/fig6_trust.png) | ![Qualitative](figures/fig5_qualitative.png) |
| Robustness, calibration and selective prediction | Qualitative segmentation |

## Repository layout

```
notebooks/   Google Colab pipeline (run in the order below)
results/     every result table behind the paper (per-seed, per-slice, gate contrasts, leakage, robustness, XAI)
manifests/   split_manifest.csv (controlled BRISC split with near-duplicate clusters), xcls_manifest.csv (BDNeuro-MRI audit)
figures/     paper figures
paper/       manuscript and supplementary material (PDF, under review)
docs/        how to run the notebooks
```

Quick links: [Datasets](#datasets) · [Notebooks](#notebooks) · [Results](results/) · [Figures](figures/)

## Datasets

The images are not redistributed here. Download them from the original sources and place the ZIP files in
`MyDrive/BrainTumor_Research_mirrorfree/datasets/` (see [docs/RUN_ORDER.md](docs/RUN_ORDER.md)).

| Dataset | Role in this study | Download | Reference |
|---|---|---|---|
| **BRISC 2025** (6,000 T1-CE slices, masks + 4 classes) | training, validation and test (controlled split) | [Kaggle](https://www.kaggle.com/datasets/briscdataset/brisc2025/) · [Zenodo](https://zenodo.org/records/17524350) · [Mendeley Data](https://data.mendeley.com/datasets/c7dj4pwhcv) | Fateh et al., *Scientific Data* 13, 361 (2026), [doi:10.1038/s41597-026-06753-y](https://doi.org/10.1038/s41597-026-06753-y) |
| **BDNeuro-MRI** (5,941 images, 4 classes) | duplicate-audited zero-shot test and transfer | [Mendeley Data v9](https://data.mendeley.com/datasets/zwr4ntf94j/9) (file `Brain_Tumor_MRI_Dataset_Final.zip`) | Hira et al. (2026), [doi:10.17632/zwr4ntf94j.9](https://doi.org/10.17632/zwr4ntf94j.9) |

[`manifests/split_manifest.csv`](manifests/split_manifest.csv) reproduces the exact near-duplicate-controlled split
(train / validation / test = 2,811 / 496 / 1,000, with cluster ids) and
[`manifests/xcls_manifest.csv`](manifests/xcls_manifest.csv) the BDNeuro-MRI duplicate audit.

## Notebooks

The pipeline runs on a free Google Colab T4 GPU in parts of under three hours each; every part resumes after a
disconnect. Run them in this order (details: [docs/RUN_ORDER.md](docs/RUN_ORDER.md)).

| Part | Notebook | What it does | Colab |
|---|---|---|---|
| 1 | [Part1_of_8_colab_Setup_data_audit_split_models.ipynb](notebooks/Part1_of_8_colab_Setup_data_audit_split_models.ipynb) | Data loading, near-duplicate audit (direct + mirrored/rotated), controlled split, model definitions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part1_of_8_colab_Setup_data_audit_split_models.ipynb) |
| 2a | [Part2a_of_10_colab_Proposed_and_ablations.ipynb](notebooks/Part2a_of_10_colab_Proposed_and_ablations.ipynb) | Training: LBN-F, LBN-F-R and ablations (five seeds) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part2a_of_10_colab_Proposed_and_ablations.ipynb) |
| 2b | [Part2b_of_10_colab_Baselines_and_finish.ipynb](notebooks/Part2b_of_10_colab_Baselines_and_finish.ipynb) | Training: five baselines (five seeds) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part2b_of_10_colab_Baselines_and_finish.ipynb) |
| 3 | [Part3_of_8_colab_Test_evaluation_classification_statistic.ipynb](notebooks/Part3_of_8_colab_Test_evaluation_classification_statistic.ipynb) | Test evaluation, classification metrics, statistics and claim gate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part3_of_8_colab_Test_evaluation_classification_statistic.ipynb) |
| 4 | [Part4_of_8_colab_Robustness_uncertainty_calibration_XAI_e.ipynb](notebooks/Part4_of_8_colab_Robustness_uncertainty_calibration_XAI_e.ipynb) | Robustness, uncertainty, calibration, explainability | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part4_of_8_colab_Robustness_uncertainty_calibration_XAI_e.ipynb) |
| 5 | [Part5_of_8_colab_YOLO_segmentation_baselines_and_comparis.ipynb](notebooks/Part5_of_8_colab_YOLO_segmentation_baselines_and_comparis.ipynb) | YOLO11 segmentation baselines | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part5_of_8_colab_YOLO_segmentation_baselines_and_comparis.ipynb) |
| 6 | [Part6_of_8_colab_Tumor_type_YOLO_baselines_and_optional_e.ipynb](notebooks/Part6_of_8_colab_Tumor_type_YOLO_baselines_and_optional_e.ipynb) | YOLO11 tumor-type baselines | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part6_of_8_colab_Tumor_type_YOLO_baselines_and_optional_e.ipynb) |
| 7 | [Part7_of_8_colab_External_validation_on_BDNeuro_MRI_remed_FIXED3.ipynb](notebooks/Part7_of_8_colab_External_validation_on_BDNeuro_MRI_remed_FIXED3.ipynb) | BDNeuro-MRI duplicate audit and zero-shot test | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part7_of_8_colab_External_validation_on_BDNeuro_MRI_remed_FIXED3.ipynb) |
| 8 | [Part8_of_8_colab_Transfer_YOLO_on_the_external_set_export_FIXED3.ipynb](notebooks/Part8_of_8_colab_Transfer_YOLO_on_the_external_set_export_FIXED3.ipynb) | Transfer on BDNeuro-MRI and export | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part8_of_8_colab_Transfer_YOLO_on_the_external_set_export_FIXED3.ipynb) |
| 9a | [Part9a_of_10_colab_fair_budget.ipynb](notebooks/Part9a_of_10_colab_fair_budget.ipynb) | Twice the training budget | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part9a_of_10_colab_fair_budget.ipynb) |
| 9b | [Part9b_of_10_colab_nnunet.ipynb](notebooks/Part9b_of_10_colab_nnunet.ipynb) | nnU-Net 2D baseline (first session) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part9b_of_10_colab_nnunet.ipynb) |
| 9c | [Part9c_of_10_colab_nnunet_continue.ipynb](notebooks/Part9c_of_10_colab_nnunet_continue.ipynb) | nnU-Net (continued) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part9c_of_10_colab_nnunet_continue.ipynb) |
| 9d | [Part9d_of_10_colab_resolution_256_and_finish.ipynb](notebooks/Part9d_of_10_colab_resolution_256_and_finish.ipynb) | 256 x 256 px check and completeness check | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part9d_of_10_colab_resolution_256_and_finish.ipynb) |
| 10a | [Part10a_of_10_colab_nnunet_finish.ipynb](notebooks/Part10a_of_10_colab_nnunet_finish.ipynb) | nnU-Net 2D, resumable until finished | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part10a_of_10_colab_nnunet_finish.ipynb) |
| 10b | [Part10b_of_10_colab_unet_256.ipynb](notebooks/Part10b_of_10_colab_unet_256.ipynb) | U-Net at 256 x 256 px (three seeds) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammadmaruf0001/Near_mirror-duplicate-leakage-audit-and-a-lightweight_framework_brain_tumor/blob/main/notebooks/Part10b_of_10_colab_unet_256.ipynb) |

## Citation

```bibtex
@article{maruf2026nearduplicate,
  title   = {Towards Trustworthy Brain Tumor MRI Benchmarks: Mirrored Near-Duplicate Leakage and a Leakage-Audited Lightweight Multi-Task Network for Segmentation and Classification},
  author  = {Maruf, Md Mahmudul Islam and Junaid, Md and Sultana, Hajera and Rafi, Md Naimul Islam and Hasnat, Akash},
  note    = {Manuscript under review},
  year    = {2026}
}
```

## Contributors

- Md Mahmudul Islam Maruf — [@muhammadmaruf0001](https://github.com/muhammadmaruf0001)
- Md Junaid — [@mdjunaid156996-dev](https://github.com/mdjunaid156996-dev)

## License

Code: MIT (see [LICENSE](LICENSE)). Result tables, manifests and figures: CC BY 4.0. The datasets keep their own licences.
