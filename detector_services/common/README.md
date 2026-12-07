# Common detector contracts

All modality services must validate requests and return the shared schema in `schemas/detector-result.schema.json`.

A score is model-specific. Record the score name, range, positive-class meaning, threshold and calibration status. Do not label an uncalibrated score as a probability.
