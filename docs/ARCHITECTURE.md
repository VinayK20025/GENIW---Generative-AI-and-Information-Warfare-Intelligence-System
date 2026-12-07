# GENIW multimodal detector architecture

## 1. Design

GENIW uses modality-specific detector services behind a common contract:

- Image service: synthetic-image and image-manipulation screening.
- Video service: frame/clip analysis and video-level findings.
- Audio service: synthetic-speech/audio anti-spoof screening.
- Cross-modal service: audiovisual alignment and consistency observations.

The Django application orchestrates jobs and stores each detector output independently. It does not merge raw scores into one threat score.

## 2. Data flow

```text
Evidence intake
  -> preserve original and calculate SHA-256
  -> create documented derivative(s), if needed
  -> dispatch modality-specific detector(s)
  -> validate each response against detector-result.schema.json
  -> store raw output, model/checkpoint details and limitations
  -> contextual corroboration and human review
  -> six-dimensional incident assessment
  -> evidence-linked report
```

## 3. Multiple-detector handling

When multiple detectors are enabled for one artefact:
- Execute them as separate analysis runs.
- Store each raw response and exact model/configuration version.
- Display disagreement explicitly.
- Do not average incomparable scores.
- Do not interpret absence of a detection as proof of authenticity.
- Do not convert an uncalibrated score to a probability.
- If conditions are unsupported or results conflict, permit an inconclusive assessment.

Ensemble methods (voting, averaging, stacking) may be evaluated only where score semantics, calibration, common held-out data, and validation are documented. Keep per-model outputs available even when an ensemble is tested.

## 4. Cross-modal analysis

For audiovisual files, extract audio and frames as separately identified derivative evidence. Record timestamp alignment, sampling and resampling. A mismatch may be caused by dubbing, translation, editing, platform re-encoding or ordinary production. Require contextual review and alternative explanations.

## 5. Research and governance boundaries

A detector result informs the AI-involvement dimension. It does not by itself establish:
- that the underlying claim is false;
- malicious intent;
- coordinated dissemination;
- actor identity or attribution;
- actual audience exposure; or
- measurable impact.

The six dimensions remain independent. Missing evidence is unknown or not assessed, not a negative finding. Human review is required for uncertain, contradictory, out-of-scope or consequential cases.

## 6. Licence and model governance

Record separately for source code, model weights, training/evaluation datasets and dependencies:
- licence and permitted use;
- upstream URL and commit/tag;
- checkpoint filename and SHA-256;
- download/source date;
- installation environment;
- known limitations and benchmark conditions.

Do not commit weights or third-party datasets into this repository.
