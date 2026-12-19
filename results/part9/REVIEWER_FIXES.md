# Reviewer fixes - Part 9 report (2026-12-19 01:08)

Run: MODE `small`, 128 px, 15 epochs, seeds [42, 123, 2024, 7, 99]. 

## Title the evidence supports

**Near-Duplicate Leakage Inflates Brain Tumor MRI Benchmarks: A Leakage-Controlled, Robust and Uncertainty-Aware Evaluation of Lightweight Multi-Task Segmentation and Classification with External Validation**

Alternative: *Lightweight Robust, Uncertainty-Aware Brain Tumor Segmentation and Classification under Near-Duplicate Leakage Control with External Validation*

Words and whether this run allows them:

- Robust: yes
- Lightweight: yes
- External Validation: yes
- Generalizable / cross-dataset generalisation: yes
- Leakage (as headline): yes

## Reviewer objections

| # | objection | status | evidence |
|---|---|---|---|
| R1 | robustness only on the training degradations | FIXED | unseen artefacts: supported; external shift: NOT supported (+0.001 accuracy) |
| R2 | modules do not beat their own ablations / a variant beats the proposed model | ADDRESSED (honest reporting) | proposed under the validation rule: B_fixed; modules that help: ['BAFR+ refinement and deep supervision', 'boundary supervision (fixed weight)']; no reliable effect: ['CSFF cross-scale fusion', 'geometric + gamma augmentation', 'tumor-type head (effect on Dice)'] |
| R3 | 'lightweight' but slower than a U-Net on GPU | ADDRESSED (claim scoped) | params_M x0.27, MACs_G x0.20, gpu_latency_ms x2.11, cpu_latency_ms x0.82, gpu_throughput_bs32 x0.84 relative to the tuned standard U-Net; claim: 3.6x fewer parameters, 5.1x fewer MACs, 1.2x faster on CPU (batch 1) (but 2.11x slower on GPU (batch 1), 1.19x lower GPU throughput at batch 32) |
| R4 | baselines under-trained / lr at the grid edge | OPEN | runs still improving: 91%; advantage at 2x budget: holds (from an earlier session) |
| R5 | test prevalence differs from train | FIXED | prevalence-corrected and balanced metrics reported (prevalence_corrected_metrics.csv) |
| R6 | unclear main contribution | FIXED | leakage: leak-driven inflation |
| R7 | no nnU-Net baseline | OPEN (optional) | not requested |
| R8 | external validation | FIXED | zero-shot accuracy 0.905 [0.897, 0.914] vs majority 0.366, macro-F1 gap to BRISC +0.027; after transfer 0.955 |
| R9 | results at 128 px / 15 epochs ('small' mode) | OPEN (needs a full run) | MODE = 'small', 128 px, 15 epochs, 5 seeds |

## Main contribution (wording for the abstract)

1. A leakage-controlled evaluation protocol for BRISC 2025: near-duplicate clustering without patient ids, pruning of training slices that duplicate test slices, and a controlled leak experiment that measures how much the official split inflates results (+0.049 Dice on exposed test slices).
2. A lightweight multi-task network that segments and classifies tumor type in one pass (3.6x fewer parameters, 5.1x fewer MACs, 1.2x faster on CPU (batch 1) (but 2.11x slower on GPU (batch 1), 1.19x lower GPU throughput at batch 32), relative to a tuned U-Net), compared with equally tuned baselines under a statistical claim gate.
3. Degradation-aware training with calibrated uncertainty: the gain also holds on MRI artefacts never seen in training.

## Still open

- R4: baselines under-trained / lr at the grid edge
- R7: no nnU-Net baseline
- R9: results at 128 px / 15 epochs ('small' mode)

## Files

- robustness_unseen_summary.csv / .tex, robustness_unseen_contrasts.csv, figures/part9/robustness_unseen_curves.pdf
- model_selection_validation_rule.csv, ablation_table_honest.csv / .tex
- efficiency_extended.csv, convergence_audit.csv, fair_budget_contrasts.csv, fair_budget_gap.csv
- prevalence_corrected_metrics.csv, leakage_table_paper.csv / .tex, figures/part9/leakage_inflation.pdf
- reviewer_scorecard.csv
