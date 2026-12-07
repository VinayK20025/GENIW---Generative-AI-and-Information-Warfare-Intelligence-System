# Detector services

Each modality runs as an independently versioned service/environment. The Django application calls the services through a common request/response contract.

## Service boundaries

- Image: still-image synthetic/manipulation screening.
- Video: frame sampling and video-level deepfake screening.
- Audio: speech/audio anti-spoof screening.
- Cross-modal: compare extracted audio and video signals where both modalities exist.

Do not install every upstream research repository into the Django environment. Keep model dependencies isolated; store checkpoint provenance, version, checksum, licence and inference configuration.

## Required behaviour

1. Preserve original bytes in the evidence store before preprocessing.
2. Generate derivatives (frames, crops, resampled audio) as new evidence objects.
3. Record preprocessing steps and derivative hashes.
4. Return raw model scores with their direction and label mapping.
5. Return `inconclusive`, `unsupported`, or `failed` when appropriate.
6. Never treat a missing detector result as evidence of authenticity.
7. Do not combine model scores into an incident threat score.
