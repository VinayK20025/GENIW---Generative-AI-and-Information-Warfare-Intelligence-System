# Video detector service

## Candidate upstream project

DeepfakeBench: https://github.com/SCLBD/DeepfakeBench

## Planned pipeline

1. Validate media type, codec, duration and resolution.
2. Preserve original video unchanged.
3. Extract frames using a documented sampling policy; store derivative hashes.
4. Run selected frame/clip model(s).
5. Preserve per-frame/clip scores and aggregate only using a documented model-specific rule.
6. Return coverage and unsupported reasons if decoding or sampling fails.

Record FPS, sampled timestamps, frame dimensions, codec, preprocessing and exact model version. A face-centric detector should not be described as a general detector for every kind of synthetic video.
