# Paper — InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation

- **Paper:** http://arxiv.org/abs/2612.05040v1
- **PDF:** https://arxiv.org/pdf/2612.05040v1
- **Discovered on:** 2026-12-05
- **Code status:** candidates_found
- **Code URL:** https://github.com/memoryunreal/awesome-whole-body-control

## Summary

Generating human-object-scene interactions (HOSI) requires coordinating scene-scale navigation and object transport with fine-grained hand-object contact. Existing human-object interaction (HOI) datasets capture detailed human-object motions without scene geometry, whereas human-scene interaction (HSI) datasets lack articulated object manipulation, leaving paired supervision for both capabilities scarce. We present \textbf{InterWeave}, a data and generation framework for full-body HOSI synthesis with articulated hands in indoor scenes. InterWeave voxelizes HOI swept volumes on a metric grid shared with indoor scenes to enable geometry-aware scene grounding and continuous collision verification, yielding 24 hours of motion (13,910 sequences) across 54 scenes. Building on this data, InterWeave decomposes generation across scene and contact scales. A global-to-local diffusion model first generates scene-compatible human and object trajectories together with body articulation from dynamic voxel observations. Given this coarse rollout, an object-centric refiner preserves the established scene-level motion and jointly denoises only contact-related articulation and a dense hand--surface relation field, using persistent surface anchors to suppress contact drift over time. Experiments show that InterWeave consistently outperforms prior methods on HOSI generation and transfers well to unseen scenes.
