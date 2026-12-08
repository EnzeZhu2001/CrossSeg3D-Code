<h1>
  <img src="assets/mark.svg" width="36" height="36" alt="CrossSeg3D logo">
  CrossSeg3D: Segment 3D Instances Online across Embodiments via Nonlinear Spatiotemporal State Estimation
</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2612.10305">
    <img src="https://img.shields.io/badge/arXiv-2612.10305-B31B1B.svg" alt="arXiv: 2612.10305">
  </a>
  <a href="https://enzezhu2001.github.io/CrossSeg3D/">
    <img src="https://img.shields.io/badge/Project%20Page-CrossSeg3D-FFC72C.svg" alt="Project Page">
  </a>
</p>

<p align="center"><strong>AAAI 2027</strong></p>

Official code repository for **CrossSeg3D**, accepted by the AAAI Conference on Artificial Intelligence (AAAI 2027).

## Authors

Enze Zhu<sup>1,2,3,*</sup>, Kan Wei<sup>1,2,3,*</sup>, Yongkang Zou<sup>1,2,3,*</sup>, Xuyang Li<sup>1,2,3</sup>, Luxiao Xu<sup>1,2,3</sup>, Yunfeng Wan<sup>1,2,3</sup>, Kaibo Yang<sup>1,2,3</sup>, Zhan Chen<sup>1,2</sup>, Xiaoxuan Liu<sup>1,2,†</sup>, and Lei Wang<sup>1,2</sup>

<sup>1</sup> Aerospace Information Research Institute, Chinese Academy of Sciences  
<sup>2</sup> Key Laboratory of Target Cognition and Application Technology (TCAT)  
<sup>3</sup> School of Electronic, Electrical and Communication Engineering, University of Chinese Academy of Sciences  

<sup>*</sup> Equal contribution. <sup>†</sup> Corresponding author.

## Overview

CrossSeg3D is a unified framework for online 3D instance segmentation across aerial, ground-level, and indoor scenarios. It formulates instance evolution as nonlinear spatiotemporal state estimation, addressing spatial scale variation and motion-induced temporal misalignment through a **Spatial Measurement Calibrator (SMC)** and a **Temporal State Predictor (TSP)**.

For more details, please see our [paper](https://arxiv.org/abs/2612.10305), [PDF](https://arxiv.org/pdf/2612.10305), and [project page](https://enzezhu2001.github.io/CrossSeg3D/).

## Release Status & TODO

We are currently organizing the code and resources for public release. The following materials will be released progressively, with download links and usage instructions added as they become available.

- [ ] **Preprocessed datasets** — Release preprocessed data and data preparation instructions.
- [ ] **Core code** — Release the CrossSeg3D implementation, including training and evaluation scripts.
- [ ] **Model weights** — Release pretrained checkpoints and corresponding configurations.
- [ ] **Visualization tools** — Release tools for visualizing 3D scenes and instance segmentation results.

Thank you for your interest and patience. Stay tuned for updates!

## Citation

If you find our work useful, please consider citing:

```bibtex
@inproceedings{zhu2027crossseg3d,
  title     = {{CrossSeg3D}: Segment {3D} Instances Online across Embodiments
               via Nonlinear Spatiotemporal State Estimation},
  author    = {Zhu, Enze and Wei, Kan and Zou, Yongkang and Li, Xuyang
               and Xu, Luxiao and Wan, Yunfeng and Yang, Kaibo and Chen, Zhan
               and Liu, Xiaoxuan and Wang, Lei},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027},
  url       = {https://arxiv.org/abs/2612.10305}
}
```
