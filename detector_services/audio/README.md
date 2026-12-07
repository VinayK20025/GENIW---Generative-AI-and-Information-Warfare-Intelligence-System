# Audio detector service

## Candidate upstream project

AASIST: https://github.com/clovaai/aasist

AASIST is a speech anti-spoofing model family. Do not assume it detects every kind of synthetic music, environmental audio, or arbitrary audio editing.

## Planned pipeline

1. Preserve original audio.
2. Record codec, sample rate, channels and duration.
3. Create a model-compatible derivative only when required.
4. Record resampling/channel conversion details and derivative hash.
5. Run the selected checkpoint and preserve raw output.
6. Return unsupported/inconclusive for inputs outside validated conditions.

The AASIST runtime and its pinned dependencies must be isolated from the Django environment.
