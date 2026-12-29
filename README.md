# PLACE_LiDAR_RINet

**PAI-SG Phase 11 `RINet` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| RINet | `representation.feature_embedding` | supervised (place identity) | from_scratch, S budget | pass | 0.935 | 5 / 5 |

## Method

Polar sector features, circular 1D convolutions and attention pooling (geometry only, no semantic labels). Common loss for all models: symmetric InfoNCE. Reference: 32-bin height histogram; minimum = reference + 0.05 (above 0.90: half of the remaining error).

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Li et al., RINet: Efficient 3D LiDAR-based place recognition using rotation invariant neural network, RA-L 2022

## Results

Data: KITTI Object, training frames 0-2999, SYNTHETIC revisits: database = 600 test frames, queries = the same places seen by another random subset of the LiDAR points after a random full yaw, up to 2 m shift and 3 cm noise.

Value: recall@1.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pc_rinet` | 0.935 | 0.870 | 0.920 | 0.146 -> 0.021 | pass |
| 778 | `pc_rinet_s778` | 0.945 | 0.870 | 0.920 | 0.138 -> 0.020 | pass |
| 779 | `pc_rinet_s779` | 0.942 | 0.870 | 0.920 | 0.140 -> 0.022 | pass |
| 780 | `pc_rinet_s780` | 0.935 | 0.870 | 0.920 | 0.144 -> 0.021 | pass |
| 781 | `pc_rinet_s781` | 0.935 | 0.870 | 0.920 | 0.135 -> 0.020 | pass |

All 5 finished seeds: mean 0.938, range 0.935 - 0.945 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| database | 600 |
| params | 426369 |
| recall5 | 0.9983 |
| simple_reference_recall1 | 0.87 |
| train_min | 1.4 |
| peak_vram_gb | 0.06 |

</details>

There is no second drive through the same place in these data, so this is not a localisation benchmark. Consecutive frames of one drive can be near duplicates in the database; a recall below 1 does not always mean a wrong place.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pc_rinet_model.pth` (1.7 MB), SHA-256 `19d7b0e8976abbc9fecb179fc0ef6920fafd68fd217612229d5ebbbf636678a2`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_place.py --model rinet --name pc_rinet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
