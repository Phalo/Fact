# FaCT: Dense Cardiac Motion Recovery from Sparse Phases via Factorized Conditional Trajectory Completion

<p align="center">
  <img src="https://img.shields.io/badge/AAAI-2027-blue.svg" alt="AAAI 2027"/>
  <img src="https://img.shields.io/badge/Status-Code%20Coming%20Soon-orange.svg" alt="Code Coming Soon"/>
</p>

<p align="center">
  <strong>Junzhang Huang</strong>, <strong>Yaolei Qi</strong>, <strong>Yuan Zhang</strong>, <strong>Ying Cao</strong>, <strong>Guanyu Yang<sup>*</sup></strong><br/>
  Key Laboratory of New Generation Artificial Intelligence Technology and Its Interdisciplinary Applications,<br/>
  Southeast University, Nanjing, China<br/>
  <sup>*</sup>Corresponding author: <code>yang.list@seu.edu.cn</code>
</p>

> **Code Release Notice:** This paper has been accepted to **AAAI 2027**. The full implementation, training/evaluation scripts, and pretrained weights will be publicly released in this repository **after the AAAI 2027 conference**.

---

## Overview

Recovering continuous motion from sparse temporal observations is severely ill-posed because the intermediate motion cannot be determined from the observations alone. In cardiac cine MRI, clinical annotation and functional analysis typically reduce continuous myocardial deformation to two discrete key frames—end-diastole (ED) and end-systole (ES)—leaving the intervening motion unresolved.

We propose **FaCT** (**Fa**ctorized **C**onditional **T**rajectory completion), which formulates sparse-to-dense cardiac motion recovery as boundary-conditioned trajectory completion:
- **Spatial Factorization:** Registers the two endpoint phases (ED and ES) to derive a time-invariant spatial skeleton consisting of a per-voxel normalized direction field and magnitude field.
- **Conditional Continuous-Time Modeling:** Conditioned on this spatial skeleton and endpoint images, a ConvGRU-ODE encoder–decoder recovers a continuous-time scalar temporal factor whose integral produces an explicit dense deformation field at any intermediate phase.
- **Drift-Free Rollout & Label Propagation:** Because every intermediate deformation is integrated directly from the reference phase rather than composed step-by-step, FaCT avoids composition drift under long-range rollout and improves full-sequence label propagation and image reconstruction across ACDC, M&Ms, STACOM 2011, and a private clinical cohort.

<p align="center">
  <img src="method_overview.png" width="100%" alt="Overview of FaCT"/>
</p>

---

## Release Schedule

- [x] Project repository initialized
- [ ] Training and inference code (to be released after AAAI 2027)
- [ ] Pretrained checkpoints and evaluation scripts (to be released after AAAI 2027)

---

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@inproceedings{huang2027fact,
  title     = {FaCT: Dense Cardiac Motion Recovery from Sparse Phases via Factorized Conditional Trajectory Completion},
  author    = {Huang, Junzhang and Qi, Yaolei and Zhang, Yuan and Cao, Ying and Yang, Guanyu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

---

## Acknowledgments

This research was supported by the National Natural Science Foundation of China (82441021, T2541064), Jiangsu Province Cutting-edge Technology R&D Program (BF2025628). We thank the Big Data Computing Center of Southeast University for providing the facility support.
