# How to run the notebooks (Google Colab, T4 GPU)

## Once, before Part 1

1. In Google Drive create `MyDrive/BrainTumor_Research_mirrorfree/datasets/`.
2. Put the two dataset ZIPs there:
   - the BRISC 2025 ZIP (it contains `segmentation_task/`),
   - `Brain_Tumor_MRI_Dataset_Final.zip` (BDNeuro-MRI).
3. Optional smoke test (about 20 minutes): in Part 1 set `MODE = 'smoke'`, run all parts once, then delete the
   `BrainTumor_Research_mirrorfree` outputs (keep `datasets/`) and set `MODE = 'small'` (the setting of the paper:
   128 × 128 pixels, 15 epochs, seeds 42, 123, 2024, 7, 99).

## Every part

Runtime → Change runtime type → **T4 GPU**, then Runtime → **Run all**. Each part mounts Drive, restores the state of
the previous parts and stops cleanly before three hours. If a session ends early, open the same part again and Run all:
finished runs are skipped and unfinished ones continue.

| Order | Notebook | Typical T4 time |
|---|---|---|
| 1 | Part1_of_8_colab_Setup_data_audit_split_models | < 1 h |
| 2 | Part2a_of_10_colab_Proposed_and_ablations | ≤ 3 h (may take two sessions) |
| 3 | Part2b_of_10_colab_Baselines_and_finish | ≤ 3 h (may take two sessions) |
| 4 | Part3 … Part8 | < 1 h to 2 h each |
| 5 | Part9a_of_10_colab_fair_budget | ≤ 3 h |
| 6 | Part9b / Part9c (nnU-Net, first sessions) | ≤ 3 h each |
| 7 | Part9d_of_10_colab_resolution_256_and_finish | ≤ 3 h |
| 8 | Part10b_of_10_colab_unet_256 | about 1–1.5 h |
| 9 | Part10a_of_10_colab_nnunet_finish | ≤ 3 h per session; repeat until it prints "PART 10a COMPLETE" |

Part 10a continues nnU-Net from the most advanced checkpoint on Drive, copies the checkpoint to Drive after every
epoch and flushes Drive before pausing. When it pauses, wait for "checkpoint on Drive verified" before closing the tab.

## Outputs

All results are written to `MyDrive/BrainTumor_Research_mirrorfree/brain_tumor_project/results/`. The files in this
repository's `results/` folder are the outputs of the run reported in the paper.
