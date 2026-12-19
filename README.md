# Towards Trustworthy Brain Tumor MRI Benchmarks: Mirrored Near-Duplicate Leakage and a Leakage-Audited Lightweight Multi-Task Network

**Md Mahmudul Islam Maruf, Md Junaid, Hajera Sultana, Md Naimul Islam Rafi, Akash Hasnat**

Code, split manifests and per-slice results for the paper *"Towards Trustworthy Brain Tumor MRI Benchmarks: Mirrored Near-Duplicate Leakage and a Leakage-Audited Lightweight Multi-Task Network for Segmentation and Classification"* (manuscript under review).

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

### Segmentation on the controlled split (128 px, five seeds, cluster-averaged)

| Model | Params | Dice | Tumor-type accuracy |
|---|---|---|---|
| **LBN-F (ours)** | 2.15 M | **0.788** | **0.924** |
| LBN-F-R (ours, degradation-aware) | — | 0.776 | 0.927 |
| MobileNetV2-U-Net | 3.17 M | 0.750 | 0.849 |
| Attention U-Net | — | 0.698 | 0.684 |
| U-Net (standard) | 7.83 M | 0.695 | 0.690 |
| U-Net (parameter-matched) | 2.50 M | 0.688 | 0.777 |
| TransUNet-style | — | 0.673 | 0.757 |
| YOLO11n-seg (scratch, matched) | — | 0.655 | — |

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
docs/        how to run the notebooks
```

## Data

Images are not redistributed; download them from the original sources:

- **BRISC 2025** — Fateh et al., *Scientific Data* 13, 361 (2026), [doi:10.1038/s41597-026-06753-y](https://doi.org/10.1038/s41597-026-06753-y)
- **BDNeuro-MRI** — Hira et al., Mendeley Data v9 (2026), [doi:10.17632/zwr4ntf94j.9](https://doi.org/10.17632/zwr4ntf94j.9) (file `Brain_Tumor_MRI_Dataset_Final.zip`)

`manifests/split_manifest.csv` reproduces the exact near-duplicate-controlled split (train / validation / test = 2,811 / 496 / 1,000) without rerunning the audit.

## Reproducing the results

The pipeline runs on a free Google Colab T4 GPU in parts of under three hours each; every part resumes after a disconnect. See [docs/RUN_ORDER.md](docs/RUN_ORDER.md).

| Order | Notebook | What it does |
|---|---|---|
| 1 | `Part1` | data loading, near-duplicate audit (direct + mirrored/rotated), controlled split, model definitions |
| 2 | `Part2a`, `Part2b` | training: LBN-F, ablations, baselines (five seeds) |
| 3 | `Part3` | test evaluation, classification, statistics and claim gate |
| 4 | `Part4` | robustness, uncertainty, calibration, explainability |
| 5–6 | `Part5`, `Part6` | YOLO11 segmentation and classification baselines |
| 7–8 | `Part7`, `Part8` | BDNeuro-MRI duplicate audit, zero-shot test and transfer |
| 9 | `Part9a`–`Part9d` | stress tests: twice the budget, leak experiment, null gate, permutation tests, 256 px |
| 10 | `Part10a`, `Part10b` | nnU-Net 2D baseline (resumable across sessions); U-Net at 256 px |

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
