---
title: "Physics-Aware Holographic Reconstruction"
excerpt: "Style transfer constrained by imaging physics for phase retrieval in holography. Published in APL Machine Learning, 2026."
collection: portfolio
---

**Mooo Lab, KAIST** · Advisor: Prof. Mooseok Jang

**Problem.** Holographic imaging has to recover an object from intensity measurements that do not record phase. This project adapts a style transfer network to that task and builds the physics of the system into the model.

**What I did**

* Designed experiments to map how each parameter influences reconstruction quality.
* Proposed a Bayesian optimization strategy for hyperparameter tuning and automated it with scripts.
* Ran holographic imaging experiments that combined CNNs with physical constraints.

**Result.** PSNR improved from 16 to 24 and MAE fell from 0.153 to 0.068, with faster experiment turnaround.

**Paper:** [Physics-Aware Style Transfer for Adaptive Holographic Reconstruction](https://doi.org/10.1063/5.0312133), *APL Machine Learning* 4(2), 026106 (2026). Second author.

**Tools:** PyTorch, CNNs, Bayesian optimization, holography
