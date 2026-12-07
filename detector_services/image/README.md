# Image detector service

## Candidate upstream projects

- SynthScope: https://github.com/SMSD75/SynthScope
- DeepfakeBench / Effort and other selected image detectors: https://github.com/SCLBD/DeepfakeBench

## Planned adapter

Implement a thin wrapper around one selected pretrained model. Keep the upstream checkout and its dependencies in a separate Python environment. Record model repository, commit/tag, checkpoint SHA-256, licence, preprocessing, threshold and test conditions.

Do not claim coverage of all generated images, all manipulation types, or all generators. AI-generated content is not necessarily a deepfake or deceptive.
