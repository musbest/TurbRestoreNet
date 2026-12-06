# TurbRestoreNet

### Physics-Guided Infrared Turbulence Restoration with Diffeomorphic Stationary Velocity Field Modeling

**Jianjun He, Xiao Zhang, Guorong Zhang, Bin Luo, and Tao Sun**

> **Status:** Under review at *IEEE Transactions on Geoscience and Remote Sensing* (Manuscript ID: TGRS-2026-07748).  
> Upon acceptance, we will publicly release the source code, the **TurbIR-1.7K** dataset and predefined splits, model weights (evaluated checkpoints), training configurations, environment requirements, and evaluation scripts / baseline adapters in this repository.

---

## Overview

**TurbRestoreNet** is a physics-guided decoupling framework for multi-frame infrared atmospheric turbulence restoration:

1. **Radiometric Restoration (S1)** — A Restormer-based multi-frame encoder suppresses spatially varying blur and sensor-dependent noise while retaining geometric cues.
2. **SVF-Based Diffeomorphic Geometric Correction (S2 / PGTL)** — The Physics-Guided Geometric Transform Layer estimates a Stationary Velocity Field (SVF) and integrates its negation via scaling-and-squaring to align multiscale features.
3. **Residual Refinement (S3)** — A multiscale decoder compensates for interpolation and remaining reconstruction errors.

## TurbIR-1.7K Dataset

**TurbIR-1.7K** contains **1,698** clean infrared sequences (30 frames per sequence at $192 \times 256$) with paired physics-guided degradations (1,358 training / 169 validation / 171 test sequences), combining path-dominated stochastic deformation statistics, dimensionless thermal-proxy scene modulation, SVF-based diffeomorphic warping, spatially variant blur, scintillation, and signal-dependent sensor noise.

## Main Benchmark Results

Restoration performance on **TurbIR-1.7K** (171 scenes, 4,446 targets) and scene-disjoint **Real62** from FLIR-IVSR (62 scenes, 372 targets, evaluated without real-data fine-tuning):

| Method | Frames | Syn PSNR (dB) | Syn SSIM | Syn LPIPS | Real62 PSNR (dB) | Real62 SSIM | Real62 LPIPS |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Restormer | 5 | 34.38 | 0.9397 | 0.1665 | 36.99 | 0.9642 | 0.0785 |
| DATUM | 5 | 34.45 | 0.9384 | 0.1707 | 36.84 | 0.9619 | 0.0773 |
| TMT | 5 | 33.58 | 0.9299 | 0.1997 | 36.17 | 0.9594 | 0.0896 |
| MambaTM | 5 | 33.05 | 0.9240 | 0.2361 | 34.90 | 0.9457 | 0.1758 |
| DparNet | 15 | 32.94 | 0.9202 | **0.1523** | 34.51 | 0.9436 | 0.1070 |
| TurbNet | 1 | 32.60 | 0.9121 | 0.2203 | 35.21 | 0.9437 | 0.1192 |
| HATIR | 6 | 31.11 | 0.8871 | 0.2269 | 35.25 | 0.9469 | 0.0684 |
| **TurbRestoreNet (Ours)** | 5 | **34.71** | **0.9428** | 0.1544 | **37.75** | **0.9694** | **0.0505** |

## Planned Release Checklist

- [ ] Training and inference code for TurbRestoreNet and the path-dominated, scene-conditioned simulator
- [ ] Predefined train / validation / test splits and download instructions for **TurbIR-1.7K**
- [ ] Model checkpoints for the reported results
- [ ] Evaluation scripts and baseline adapters (including Real62 and downstream detection evaluation)

## Acknowledgement

This work was supported by the National Key Research and Development Program of China under Grant 2020YFF0304902.

## License

This project is released under the [MIT License](LICENSE).
