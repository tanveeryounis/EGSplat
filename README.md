# EGSplat

**Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting**

Tanveer Younis and Zhanglin Cheng

[Project page](https://tanveeryounis.github.io/EGSplat/) · [Preprint](https://arxiv.org/abs/2612.05541)

## Overview

EGSplat addresses geometric instability in sparse-view Gaussian Splatting. It estimates primitive-level multiview support using scaffold-consistent observations, angular parallax, and baseline-to-depth normalization. This evidence regulates geometric refinement, topology adaptation, and opacity refinement to limit unsupported geometry while preserving flexibility in well-observed regions.

## Repository contents

This repository contains the academic project website, including synchronized RGB and depth video comparisons, frontend source code, and website tests. The reconstruction implementation is not included in this repository.

## Website development

Requires Node.js 22.13.0 or newer.

```sh
npm ci
npm run dev
```

Run `npm test` for the production build and rendered HTML smoke test, or `npm run lint` for linting.

## Citation

```bibtex
@article{younis2026egsplat,
  title={EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting},
  author={Younis, Tanveer and Cheng, Zhanglin},
  journal={arXiv preprint arXiv:2612.05541},
  year={2026}
}
```

## Source material and acknowledgments

- Paper content and figures are extracted from `resources/paper_v2.pdf`.
- The comparison interaction and synchronization behavior are adapted from the MIT-licensed `video-compare` package; its source and license are retained in `vendor/video-compare/`.
- Paper-specific RGB and depth result videos are stored in `public/videos/` and used by the synchronized comparison panels.
