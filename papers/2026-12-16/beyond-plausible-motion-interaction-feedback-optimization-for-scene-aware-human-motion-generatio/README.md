# Paper — Beyond Plausible Motion: Interaction-Feedback Optimization for Scene-Aware Human Motion Generation

- **Paper:** http://arxiv.org/abs/2612.23561v1
- **PDF:** https://arxiv.org/pdf/2612.23561v1
- **Discovered on:** 2026-12-16
- **Code status:** not_confirmed
- **Code URL:** not confirmed

## Summary

Human-scene interaction (HSI) synthesis aims to generate natural human motion that accomplishes intended actions while respecting scene geometry. However, motions that resemble reference trajectories may still miss target surfaces, intersect surrounding objects, or accumulate errors during long-term generation. We propose SceneIFO, a scene-aware continuous motion generation framework that learns from the interaction outcomes of its own trajectories. SceneIFO combines a masked autoregressive motion prior with conditional diffusion and residual scene control to relate general motion dynamics to local geometry and interaction goals. At its core, Interaction-feedback Optimization (IFO) evaluates complete rollouts using complementary feedback on task completion, target contact, penetration, and temporal consistency. Group-relative advantages guide continuous denoising updates, while reference-policy regularization and supervised replay constrain drift from the learned motion prior. Feedback optimization is confined to training, retaining the learned sampling procedure at inference. We evaluate navigation, sitting, lying, and long-term multi-action generation across synthetic and reconstructed scenes, examining interaction quality, motion semantics, diversity, and efficiency. More visualizations are available on our project page: https://anonymous.4open.science/r/SceneIFO-CVPR2027/
