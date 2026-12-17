# Paper — HOI2ROI: Toward Reliable Indoor Humanoid Loco-Manipulation from Generated Human-Object Interaction

- **Paper:** http://arxiv.org/abs/2612.26246v1
- **PDF:** https://arxiv.org/pdf/2612.26246v1
- **Discovered on:** 2026-12-17
- **Code status:** candidates_found
- **Code URL:** https://github.com/YanjieZe/awesome-humanoid-robot-learning

## Summary

Teaching humanoids human-like whole-body interactions in everyday rooms is bottlenecked by data: robot teleoperation is costly to scale, and motion capture covers few objects and scenes. Two recent advances could lift this bottleneck. Generative human-object interaction (HOI) models synthesize diverse rearrangement motions in 3D scenes, and foundation trackers such as SONIC imitate unseen human motions on real humanoids. Together, they would turn any HOI generator into a zero-shot skill planner. Yet chaining them fails: generated motions contain penetrations and floating objects, and the tracker drifts in pace and position, so the robot closes its hands next to the box and bumps into furniture. Rather than retraining the generator for each robot, we keep it frozen and make the execution robust. Our method, HOI2ROI, builds on SONIC with two simple components. Online latent steering shifts SONIC's tokens along a calibrated basis to keep pace with the plan and avoid obstacles, without any training. Instead of engineering rewards, flaw-aware augmentation fine-tunes SONIC on references corrupted the way generators fail, so it recovers the intended interaction rather than copying the flaws; a gate uses this fine-tuned SONIC for interaction and the original one for walking. To evaluate this setting, we introduce HOI2ROI-Bench, 346 tasks from three HOI generators in rooms reconstructed from real scans. Trained only on OMOMO pick-and-place, HOI2ROI raises the pickup success rate from 0% to 88.7% in single rooms and 87.1% in multi-room houses, generalizes to unseen generators and rooms, and reaches 88.3% on a real Unitree G1. To our knowledge, this is the first work to pose, solve, and benchmark the direct execution of off-the-shelf generated HOI, on a real humanoid in real indoor scenes.
