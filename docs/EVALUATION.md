# Detector evaluation protocol

Evaluate each modality separately and report its test conditions.

## Required measures
- Precision, recall, F1, false-positive rate and false-negative rate where defensible ground truth exists.
- ROC-AUC or PR-AUC where suitable for the task and class balance.
- Calibration metrics only where probability calibration is actually performed.
- Runtime, memory/resource use and unsupported-input rate.
- Performance by dataset, modality, language where applicable, compression/editing condition and generator family.

## Dataset and split discipline
- Document source, licence, selection and labels.
- Separate development/tuning data from held-out evaluation.
- Avoid subject/video leakage across splits.
- Preserve indeterminate and disputed ground-truth samples as such.
- Use at least two independent reviewers for incident/case ground truth where feasible; document adjudication.
- Do not combine or rank published metrics from incompatible datasets and protocols.

## Baselines
Compare detection-only, conventional manual verification and the integrated evidence-assessment workflow on equivalent evidence packages. Do not penalise a detector-only baseline for tasks it was not designed to perform.

## Required reporting
Record model version, checkpoint hash, preprocessing, input conditions, threshold, score semantics, limitations, confidence intervals and failures. No results are pre-filled in this repository.
