# Cross-modal audio/video consistency

This module is a corroboration layer, not a universal deepfake detector.

Potential checks:
- Audio/video duration and timestamp alignment.
- Speech-to-visible-mouth synchronisation when a validated method is available.
- Transcript/caption consistency as a contextual signal.
- Conflicting modality outputs and missing-modality handling.

A mismatch may arise from dubbing, translation, editing, platform processing, variable frame rate, or benign production workflows. Store observations and alternative explanations; do not infer deception or intent.
