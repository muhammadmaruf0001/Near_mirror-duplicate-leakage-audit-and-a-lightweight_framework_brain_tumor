# Supervisor review (round 2): re-analyses

Run: MODE 'small', seeds [42, 123, 2024, 7, 99].

Status: A done, B done, C done, D done, E done, F done, G done, H done, I done

**A. Threshold sensitivity.** Exposure of the test split to the official training pool: 79.2% at 0.9, 45.5% at 0.95, 12.4% at 0.98; to the controlled pool: 43.9% at 0.9, 0.1% at 0.95, 0.0% at 0.98. Median highest similarity after pruning 0.887.

**B. Other detectors.** Against the controlled pool, 431 of 1000 test slices (43.1%) are flagged by at least one of the four detectors (dihedral cosine: 23, pHash: 425, SSIM: 0). These are residual *detectable* duplicates; the paper must say that pruning removes detectable near-duplicates, not all same-patient slices.

**C. Example pairs.** `figures/part9/r2C_pair_gallery.png` shows test-training pairs per similarity band; `review2/C_pairs_for_manual_labelling.csv` lists 30 pairs per band. Fill the column `same_scan_manual` (yes / no) by eye to estimate the precision of the 0.95 threshold.

**D. BDNeuro-MRI thresholds.** Duplicate rate from 40.0% to 61.1% across the seven settings; zero-shot accuracy of B_fixed on the resulting clean test split 0.907-0.908. The ranking of the models is the same at every setting (the proposed model stays first).

**E. Cluster-level tests.** 8 of 10 classification contrasts remain supported when the p-value comes from a cluster-level sign-flip permutation test; not supported: B_fixed - M_cls_gap, G_robust - B_fixed. (The McNemar p in the paper is the median of the per-seed exact tests; this test accounts for near-duplicate clusters.)

**F. Failed seeds.** AttnUNet@lr0.0004 seed 2024 (accuracy 0.629); AttnUNet@lr0.0004 seed 7 (accuracy 0.477); TransUNet_lite@lr0.0004 seed 99 (accuracy 0.676); MobileUNet@lr0.001 seed 2024 (accuracy 0.754) flagged as failed. Without them the advantage of the proposed model is +15.3 points [+10.5, +19.9] vs AttnUNet@lr0.0004; +14.8 points [+9.6, +20.2] vs TransUNet_lite@lr0.0004; +5.0 points [+2.1, +8.3] vs MobileUNet@lr0.001.

**G. Size-matched leak control.** With the same number of training slices and the same class counts, replacing 739 clean slices by 739 leaked ones (739 of the 1693 leaked slices, 44% of every class, because a class with fewer (or no) clean slices than leaked ones limits the swap) changes Dice by +0.022 [+0.014, +0.029] and accuracy by +0.040 on the exposed slices, and by -0.001 / +0.011 on the unexposed ones. This is the part of the inflation that cannot be explained by training-set size.

**H. Gate null check.** The same model trained with 3 new seeds [31415, 27182, 16180] was compared with itself on seeds [42, 123, 2024]: no contrast passed the gate (as it must). Seed-set difference: Dice -0.0032, accuracy +0.0040.

**I. Lesion size.** [0, 0.5)%: Dice 0.638, missed 11.4%; [0.5, 1.5)%: Dice 0.791, missed 4.2%; [1.5, 3.0)%: Dice 0.823, missed 4.9%; [3.0, 100)%: Dice 0.827, missed 3.0% (B_fixed; strongest baseline MobileUNet@lr0.001 in the CSV).
