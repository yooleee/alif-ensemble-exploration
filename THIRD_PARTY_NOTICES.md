# Third-party notices

The E8 experiments use Alif examples and drivers. The patches and walkthrough preserve upstream material under its original terms. The [revision manifest](projects/e8-eval-kit/upstream.json) pins all three checkouts.

## Alif Semiconductor

The Alif agreement permits redistribution subject to its conditions, including retention of notices and restrictions on use and execution to Alif hardware. The following copies preserve the wording shipped with each checkout.

| Upstream material | Included here | Terms |
| --- | --- | --- |
| [VS Code template](https://github.com/alifsemi/alif_vscode-template/blob/ebbf1513edaeffad912407543fe09da3c7ec9700/License.txt) | AppKit target and macOS editor configuration patch | [Template agreement](LICENSES/Alif-Template-License.txt) |
| [ML Embedded Evaluation Kit](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit/blob/4b8b3d4496152ed87092dbfabdc21afe704b0ee0/License.txt) | Microphone, camera and joystick patch, packaging examples, guide and source snapshots | [Alif agreement](LICENSES/Alif-Software-License.txt) |
| [CMSIS device pack](https://github.com/alifsemi/alif_ensemble-cmsis-dfp/blob/11c3cdfbd3983815181ec4c39359c01ab916b816/License.txt) | Camera power diagnostics patch and startup code snapshot | [Alif agreement](LICENSES/Alif-Software-License.txt) |

The walkthrough includes the locally modified board utilities and a generated CMake cache with shortened paths. Its source reader retains the copyright headers. The [classification labels](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit/blob/4b8b3d4496152ed87092dbfabdc21afe704b0ee0/resources/img_class/labels/labels_mobilenet_v2_1.IMAGENET1K_V2.txt) remain upstream.

## Arm

Arm code marked Apache-2.0 is covered by the [Apache License 2.0](LICENSES/Apache-2.0.txt). Some files contain both Arm and Alif notices. Each applies to the corresponding contributions. The standalone walkthrough includes both license texts for its embedded sources.

## Packaging examples

The [E8 experiment notes](projects/e8-eval-kit/README.md#saved-files) identify the three configurations matching Alif’s guide and the inference runner adaptation. The Security Toolkit itself is distributed separately by Alif.
