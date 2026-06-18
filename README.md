# TurbRestoreNet

### Infrared Turbulence Restoration via Diffeomorphic Stationary Velocity Fields

[Paper]() | [Project Page]()

> **Note:** Code and pre-trained models will be released upon paper acceptance. Stay tuned!

---

## Overview

**TurbRestoreNet** is a physics-informed framework for infrared atmospheric turbulence image restoration. Instead of relying on implicit end-to-end regression, our method explicitly decouples the degradation into three stages:

1. **Radiometric Deblurring** -- Restormer-based encoder suppresses thermal noise and turbulence-induced blur
2. **Diffeomorphic Geometric Correction** -- Physics-Guided Geometric Transform Layer (PGTL) estimates a Stationary Velocity Field (SVF) in the Lie algebra and integrates it via scaling-and-squaring to produce topology-preserving displacement fields
3. **Residual Refinement** -- Multi-scale feature warping and residual decoder recover fine-grained textures

The SVF formulation mathematically guarantees that the estimated deformation is continuous, invertible, and strictly fold-free.

<p align="center">
  <img src="assets/architecture.png" width="90%">
</p>

## TurbIR-1.7K Dataset

We construct **TurbIR-1.7K**, a large-scale physics-informed infrared turbulence benchmark containing 1,698 scenes with paired degradation data. The simulation pipeline features:

- SVF-based diffeomorphic geometric warping
- Thermal-aware turbulence strength modulation
- Spatially variant blur and signal-adaptive noise

The dataset will be made available upon publication.

## Main Results

### Quantitative Comparison

| Method | Frames | FPS | PSNR (Syn) | SSIM (Syn) | PSNR (Real) | SSIM (Real) |
|--------|--------|-----|------------|------------|-------------|-------------|
| **Ours** | 5 | 19.5 | **34.71** | **0.9450** | **37.98** | **0.9700** |
| DATUM | 5 | 9.3 | 34.43 | 0.9382 | 37.12 | 0.9626 |
| Restormer | 1 | 34.7 | 34.37 | 0.9395 | 37.21 | 0.9651 |
| TMT | 5 | 0.8 | 33.56 | 0.9296 | 36.41 | 0.9600 |
| MambaTM | 5 | 47.5 | 33.04 | 0.9237 | 35.16 | 0.9467 |

- **Synthetic**: Evaluated on TurbIR-1.7K test set (171 scenes)
- **Real**: Zero-shot transfer to FLIR-IVSR benchmark (no fine-tuning)

### Topology Preservation

Across 4,446 test samples (218M pixels): **zero** fold-over pixels detected, 100% topology-preservation rate.

## Getting Started

```
# Coming soon
```

## Citation

If you find this work useful, please consider citing:

```bibtex
@article{he2026turbrestorenet,
  title={Infrared Turbulence Restoration via Diffeomorphic Stationary Velocity Fields},
  author={He, Jianjun and Zhang, Xiao and Zhang, Guorong and Sun, Tao},
  journal={IEEE Transactions on Geoscience and Remote Sensing},
  year={2026}
}
```

## Acknowledgement

This work was supported by the National Natural Science Foundation of China.

## License

This project is released under the [MIT License](LICENSE).
