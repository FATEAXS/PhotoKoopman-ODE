# PhotoKoopman-ODE

**PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting**

- **Paper (arXiv):** https://arxiv.org/abs/2612.08790
- **Project Page (Interactive Visual Comparisons):** https://fateaxs.github.io/PhotoKoopman-ODE/
- **Code:** https://github.com/FATEAXS/PhotoKoopman-ODE

## Overview

We study causal 3D dynamic future forecasting ($t < 0.8 \to t \ge 0.8$) strictly from historical video observations. PhotoKoopman-ODE combines a photometrically calibrated, eigenvalue-bounded $2\times 2$ Real-Schur Koopman global branch with a sparse 256-node local neural ODE and a past-only spatial gate, achieving state-of-the-art accuracy across 22 synthetic and real-world scenes with real-time 400+ FPS online inference.
