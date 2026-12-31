# Alif Ensemble Exploration

Hands-on experiments and learning notes for edge AI on the Alif Ensemble E8 AI/ML AppKit, developed on macOS Apple Silicon.

Current work covers microphone keyword spotting, camera image classification, voice-controlled image classification across two cores, and the Generic Inference Runner. The focus is understanding the hardware, inference pipeline, and embedded development workflow.

- [Setup, resources, and tested results](docs/alif_e8_appkit_resources.md)
- [Interactive image-classification walkthrough](docs/e8-image-classification-walkthrough.html): download the HTML file and open it in a browser. Includes read-only source snapshots from December 30, 2026.
- [E8 evaluation kit configurations and source changes](projects/e8-eval-kit/README.md)

This repository will hold multiple Alif projects under `projects/`. Vendor repositories, downloaded tools, models, and build outputs stay local. Project-specific changes are saved as patches against recorded upstream commits.

## Third-party material

The patches and walkthrough include material from Alif Semiconductor and Arm. See [third-party notices and licenses](THIRD_PARTY_NOTICES.md) for the applicable terms. The standalone walkthrough also includes the license texts for its source snapshots.
