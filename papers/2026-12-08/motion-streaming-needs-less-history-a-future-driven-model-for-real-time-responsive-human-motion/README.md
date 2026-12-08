# Paper — Motion Streaming Needs Less History: A Future-Driven Model for Real-Time Responsive Human Motion and Interaction Generation

- **Paper:** http://arxiv.org/abs/2612.08816v1
- **PDF:** https://arxiv.org/pdf/2612.08816v1
- **Discovered on:** 2026-12-08
- **Code status:** candidates_found
- **Code URL:** https://github.com/Shadow-Dream/FMS

## Summary

Motion streaming enables arbitrary-length synthesis by repeatedly extending motion history or refining future predictions. Despite this flexibility, existing methods often struggle to balance responsiveness and generation quality. Longer generation windows delay responses to changing conditions, whereas shorter windows can destabilize streaming, leading to jerky motion and stagnation. We identify overreliance on motion history as the root cause of this instability. Our key insight is that streaming needs less history but more future. To this end, we propose FMS (Future-driven Motion Streaming), which explicitly models history and future guidance strengths, and modulates them through diffusion noise levels. Based on this design, we develop a future-driven test-time optimization strategy to optimize unexecuted future predictions for precise control. We further represent motion in absolute coordinates to enhance spatial interaction modeling. Together, these designs support high-fidelity, controllable motion across diverse interaction tasks. FMS reduces FID by 36.0% and sparse-keyframe control error by 73.0%, while remaining real-time responsive to changing conditions. FMS also reduces position error by 80.5% in human-scene interaction and improves text alignment by 10.4% in human-human interaction, respectively.
