# Alif Ensemble Exploration

Hands-on experiments and learning notes for edge AI on the Alif Ensemble E8 AI/ML AppKit, developed on macOS Apple Silicon.

Current work explores Alif’s ML Embedded Evaluation Kit examples to understand how trained models run on the board, how sensor data becomes model input, and how the CPU cores and neural processing units (NPUs) share the work. The examples have been built and tested on the E8 AppKit:

- **Keyword spotting:** captures microphone audio and identifies spoken keywords. This introduces audio preprocessing and continuous inference on the low-power Cortex-M55 HE core.
- **Image classification:** captures camera frames, displays a live preview, and predicts object labels using the Cortex-M55 HP core and Ethos-U85 NPU. Getting this working included selecting the camera driver, rotating the display, and adjusting the joystick control.
- **Voice-controlled image classification:** runs the audio and camera applications on separate cores. Recognizing “go” or “stop” sends a message between the cores to start or stop image classification.
- **Generic Inference Runner:** loads a supplied model and runs it once with generated input, without a microphone or camera pipeline. This checks model loading and execution and reports NPU activity. It does not test prediction accuracy because the input is not meaningful test data.

The current learning focus is tracing the image-classification pipeline from boot and camera capture through preprocessing, inference, and displayed results. These experiments establish working demonstrations, not formal accuracy or performance benchmarks.

- [Setup, resources, and tested results](docs/alif_e8_appkit_resources.md)
- [Interactive image-classification walkthrough](docs/e8-image-classification-walkthrough.html): download the HTML file and open it in a browser. Includes read-only source snapshots from December 30, 2026.
- [E8 evaluation kit configurations and source changes](projects/e8-eval-kit/README.md)

This repository will hold multiple Alif projects under `projects/`. Vendor repositories, downloaded tools, models, and build outputs stay local. Project-specific changes are saved as patches against recorded upstream commits.

## Third-party material

The patches and walkthrough include material from Alif Semiconductor and Arm. See [third-party notices and licenses](THIRD_PARTY_NOTICES.md) for the applicable terms. The standalone walkthrough also includes the license texts for its source snapshots.
