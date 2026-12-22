---
title: "Imaging Through Scattering Media with Text-Guided Diffusion"
excerpt: "Reconstructing objects hidden behind a diffuser from speckle, using a text-guided latent diffusion model as a semantic prior. First-author paper, ICML 2026 AI for Physics Workshop."
collection: portfolio
---

**Mooo Lab, KAIST** · Advisor: Prof. Mooseok Jang · Mar 2024 – Present

**Problem.** A scattering medium turns the image of an object into seemingly featureless speckle. I asked whether a text description could supply enough prior knowledge to recover the object.

**What I did**

* Initiated and led the project, adapting a text-guided latent diffusion model to reconstruct objects behind scattering media.
* Built the speckle-correlation imaging setup with spatially incoherent light, a spatial light modulator, and ground-glass diffusers.
* Ran the comparison and ablation studies.

**Result.** Reconstructed sparse objects within the optical memory effect, with over 50% lower LPIPS (perceptual error) than baselines. I am now extending the method to denser objects and beyond the memory effect.

**Paper:** [Text-Guided Diffusion Model for Adaptive Reconstruction through Scattering Media](https://openreview.net/forum?id=VNdLLU6SkE), ICML 2026 AI for Physics Workshop.

**Tools:** PyTorch, diffusion models, vision-language models, spatial light modulators, optical alignment
