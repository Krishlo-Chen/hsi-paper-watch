# Paper — GASPACHO: Gaussian Splatting for Controllable Humans and Objects

- **Paper:** http://arxiv.org/abs/2503.09342v3
- **PDF:** https://arxiv.org/pdf/2503.09342v3
- **Discovered on:** 2026-12-08
- **Code status:** candidates_found
- **Code URL:** https://github.com/luohongk/Embodied-AI-Daily

## Summary

We present GASPACHO, a method for generating photorealistic, controllable renderings of human-object interactions reconstructed from multi-view RGB video. Unlike prior work that reconstructs only the human and treats objects as background, GASPACHO simultaneously recovers animatable templates for both the human and the interacting object as distinct sets of Gaussians, thereby allowing for controllable renderings of novel human-object interactions in different poses from novel-camera viewpoints. We introduce a novel formulation that learns object Gaussian properties as canonical 2D maps anchored to the object surface rather than directly in 3D, yielding sharper, fine-grained object details for dynamic object reconstruction. We introduce a composition and occlusion-guided loss that supervises the human and the object only where each is visible. We further propose a contact constraint in Gaussian space that regularizes human-object relations and encourages plausible contact during animation. Across three benchmarks, BEHAVE, NeuralDome, and DNA-Rendering, GASPACHO achieves high-quality reconstructions under heavy occlusion and supports controllable synthesis of novel human-object interactions. We also demonstrate that our method allows for composition of humans and objects in 3D scenes and for the first time showcase that neural rendering can be used for the controllable generation of photorealistic humans interacting with dynamic objects in diverse scenes. Our project page is available at https://miraymen.github.io/gaspacho/.
