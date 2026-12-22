---
title: "Multi-Animal Zebrafish Pose Tracking"
excerpt: "2D and 3D pose tracking of freely moving zebrafish larvae, with temporal filtering to handle occlusion and identity swaps."
collection: portfolio
---

**Computational Optics Lab, Duke University** · Advisor: Prof. Roarke Horstmeyer · Jul 2026 – Present

**Problem.** When several larvae swim freely, they overlap and occlude each other, which makes it hard to keep track of which fish is which.

**What I did**

* Built DeepLabCut pipelines for 2D (8 fish) and multi-view 3D (3 fish) recordings, covering labeling, training, and evaluation.
* Diagnosed the main failure modes: identity swaps, body-part grouping errors, and merged instances.
* Implemented Kalman-filter-based temporal smoothing and identity tracking.

**Result.** More robust tracking with fewer identity swaps.

**Tools:** Python, DeepLabCut, Kalman filtering
