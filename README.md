# EGSplat

**Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting**

Tanveer Younis and Zhanglin Cheng

[Project page](https://tanveeryounis.github.io/EGSplat/) · [Preprint](https://arxiv.org/abs/2612.05541)

## Overview

EGSplat addresses geometric instability in sparse-view Gaussian Splatting. It estimates primitive-level multiview support using scaffold-consistent observations, angular parallax, and baseline-to-depth normalization. This evidence regulates geometric refinement, topology adaptation, and opacity refinement to limit unsupported geometry while preserving flexibility in well-observed regions.

## Citation

```bibtex
@article{younis2026egsplat,
  title={EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting},
  author={Younis, Tanveer and Cheng, Zhanglin},
  journal={arXiv preprint arXiv:2612.05541},
  year={2026}
}
```

## Acknowledgments

The synchronized video comparisons are adapted from the MIT-licensed `video-compare` package. Its license is retained in `vendor/video-compare/`.
