# GENIW — Generative AI and Information Warfare Intelligence System

A research prototype for evidence-led assessment of AI-enabled information incidents. The system keeps image, video, and audio detector outputs separate, records provenance and model conditions, and passes technical findings to human-reviewed incident assessment.

> **Research boundary:** detector outputs are technical indicators, not proof of factual truth, malicious intent, coordination, attribution, reach, or impact. This repository is a research prototype, not an operational national-security platform.

## Repository status

This repository starts with the documented project scaffold. Detector adapters are integration points; the upstream models, checkpoints, and runtimes must be installed and validated separately before they can be described as operational.

## Planned architecture

```text
GENIW/
├── backend/                  # Django application and API
├── detector_services/
│   ├── common/               # Shared contracts, validation and health checks
│   ├── image/                # Image detector adapters
│   ├── video/                # Video detector adapters
│   ├── audio/                # Audio detector adapters
│   └── cross_modal/          # Audio/video consistency analysis
├── schemas/                  # Versioned machine-readable contracts
├── configs/                  # Example environment and detector configuration
├── docs/                     # Architecture, licences and evaluation guidance
├── scripts/                  # Local development helpers
├── tests/                    # Contract and integration tests
├── .github/workflows/        # CI checks
├── .env.example
├── .gitignore
└── requirements.txt
```

## Initial open-source integrations

| Modality | Candidate | Upstream repository | Intended role |
|---|---|---|---|
| Image | SynthScope | https://github.com/SMSD75/SynthScope | Research collection for AI-generated image/video detection |
| Image / face video | DeepfakeBench | https://github.com/SCLBD/DeepfakeBench | Multiple benchmark detectors; evaluate selected methods |
| Video | DeepfakeBench | https://github.com/SCLBD/DeepfakeBench | Frame/video deepfake analysis |
| Audio | AASIST | https://github.com/clovaai/aasist | Synthetic-speech / audio anti-spoofing |
| Cross-modal AV research | DeepfakeBench-MM | https://github.com/SCLBD/DeepfakeBench-MM | Research reference for audiovisual fusion and evaluation |

### Licensing and checkpoint caution

Upstream source-code licences do not automatically cover downloaded weights or datasets. In particular, DeepfakeBench is distributed under a non-commercial licence (CC BY-NC 4.0). Review and record the licence for each repository, checkpoint, dependency, and dataset before use. Do not copy model weights into this repository.

## Development status

- [x] Initial repository structure and architecture documentation
- [x] Shared detector-result contract
- [x] Example configuration and environment file
- [x] Detector adapter scaffolds
- [ ] Django application and database migrations
- [ ] Install and validate selected upstream detector environments
- [ ] Add actual inference adapters and model checkpoints
- [ ] Evidence intake, original-file preservation, SHA-256 and provenance
- [ ] Six-dimensional incident assessment and human review
- [ ] Comparative evaluation on documented, held-out cases

See [docs/IMPLEMENTATION_STATUS.md](docs/IMPLEMENTATION_STATUS.md) before treating any component as operational.
