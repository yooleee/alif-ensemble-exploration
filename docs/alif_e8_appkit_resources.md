# Alif E8 AI/ML AppKit resources and setup record

Prepared: December 29, 2026. Updated: December 30, 2026.

This record continues the **Linux Setup Recommendation** conversation and subsequent local development. Hardware outcomes are based on user-run tests and supplied logs. Configuration and artifact checks were performed against the local workspace. These are distinct from an independently operated hardware test.

## Official resources to bookmark

| Resource | Description and use |
| --- | --- |
| [Ensemble E8 AI/ML AppKit support page](https://alifsemi.com/support/kits/ensemble-e8appkit/) | Start here for the AK-E8-AIML hardware guide, schematics, software links, and board-specific resources. |
| [Alif Semiconductor GitHub organization](https://github.com/alifsemi) | Official repositories for drivers, device packs, examples, and development tools. |
| [Ensemble VS Code project template](https://github.com/alifsemi/alif_vscode-template) | CMSIS-Pack-based starter project for basic firmware development and Blinky. The retained local project is named `alif_appkit-template`. |
| [VS Code Getting Started Guide](https://github.com/alifsemi/alif_vscode-template/blob/main/doc/getting_started.md) | Tool installation, project configuration, building, and debugging. Some instructions use Windows paths. Adapt these to macOS and retain the AppKit-specific target. |
| [Alif ML Embedded Evaluation Kit repository](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit) | Alif's ML example applications and inference development resources. The local checkout is now used for the verified demos below. |
| [Full ML Embedded Evaluation Kit guide](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit/blob/main/ML_Embedded_Evaluation_Kit.md) | Host setup, dependencies, builds, and application execution. It includes a Mac Setup section and Apple Silicon support. Some hardware sections describe older AppKits, so use the E8 hardware guide for physical connections and verify each example's board support. |
| [Alif Security Toolkit downloads](https://alifsemi.com/support/software-tools/view-all/) | Official SETOOLS packages, release notes, and related documentation. Select the macOS package. The AppKit support page also provides these links. |
| [Full Alif Security Toolkit User Guide, AUGD0005](https://alifsemi.com/download/AUGD0005) | Detailed command reference for programming, device configuration, maintenance, and provisioning. Use the guide version corresponding to the installed toolkit. The support page currently lists v1.112.0. |
| [SEGGER J-Link / J-Trace downloads](https://www.segger.com/downloads/jlink/) | Official J-Link software package, including J-Link Commander and the GDB server. Installing this package does not establish that the onboard probe firmware was checked. |
| [Arm tutorial: Run image classification with ExecuTorch on Alif E8 and Ethos-U85](https://learn.arm.com/learning-paths/embedded-and-microcontrollers/alif-image-classification/) | Original tutorial reference for the image-classification workflow. Its hardware target is the Ensemble E8 DevKit, **DK-E8**, not this AppKit. |
| [Arm tutorial: board setup chapter](https://learn.arm.com/learning-paths/embedded-and-microcontrollers/alif-image-classification/board-setup/) | Useful background for tool installation and Blinky. Its `E8-HP` target and red-LED expectation are DevKit-specific. Do not copy those settings into the working AppKit project without checking compatibility. |

Official landing pages and guides were checked when preparing this document. The macOS package download could not be retrieved through the browsing tool. The Quick Start direct link presented an access challenge. Both remain linked from Alif's official support page.

## Local document references

These identify the local reference editions used in the earlier setup. Keep those copies because official download URLs may later serve newer editions.

| Document | Edition to retain | Official download |
| --- | --- | --- |
| Ensemble E8 AI/ML AppKit (AK-E8-AIML) User Guide | **AUGD0028, v1.1, October 2026** | [Hardware guide](https://alifsemi.com/download/AUGD0028) |
| Alif Security Toolkit Quick Start Guide | **AQSG0002, v3.2, August 2025** | [Quick Start Guide](https://alifsemi.com/download/AQSG0002) |

The current online hardware guide matches the edition above. The Quick Start edition and date are retained from the supplied local-reference details. These PDFs are references, not attachments bundled with this Markdown file.

Use AUGD0028 for E8 AppKit connections, UART selection, and board-specific setup. Its pages 7–8 describe the J-Link firmware check and AppKit build targets. Although its ML environment section points toward Linux, the linked ML repository guide also documents Apple Silicon macOS. The selected examples have now been built and tested using native Apple Silicon macOS.

## Current verified setup, as recorded in the conversation

| Item | Recorded state |
| --- | --- |
| Host | **macOS on Apple Silicon** |
| Board | Ensemble E8 AI/ML AppKit, AK-E8-AIML |
| Device configuration | **BS0 A1** |
| Secure Enclave firmware | **SES 1.112.0**, reported to match the installed Security Toolkit |
| Template baseline target | **AppKit-E8-HE**, used for the earlier Blinky test |
| Latest reported application on board | Generic Inference Runner, standalone on M55-HP. Completed one inference successfully. |
| Compiler | **GCC 13.3.1** |
| Build and programming | Successful compilation, linking, and programming were recorded |
| Standalone execution | Blinky baseline passed. KWS, image classification, the combined demo, and Generic Inference Runner subsequently passed their functional checks. |
| J-Link software and firmware check | **Completed by the user.** Commander and DLL V10.16 connected successfully to J-Link OB-E1-AlifSemi, firmware compiled July 8, 2025 at 10:16:25. No update prompt or warning was reported. No firmware update was performed. |
| J-Link target connection | **Completed by the user.** `AE822FA0E5597BS0_M55_HE`, SWD, 4000 kHz. Core found at AP[4], Cortex-M55 r1p0 identified, and 32 KB instruction and data caches reported. |

The reconnect test supports persistent application storage and automatic startup. J-Link Commander now also confirms access to the M55-HE core. Camera, display, microphones, and NPU execution have since been exercised by the demos below. Breakpoints, stepping, and a full VS Code debugging session remain unverified.

### J-Link evidence and interpretation

The user's probe log reports `Connecting to J-Link ...O.K.`, hardware V1.00, and `VTref=1.800V`. The subsequent target log ends with `Cortex-M55 identified.` No connection error appears in the supplied output. This satisfies the Commander check described on pages 7–8 of [AUGD0028](https://alifsemi.com/download/AUGD0028). It does not independently prove the installed probe firmware is the newest available release.

| Diagnostic line | Assessment |
| --- | --- |
| `AP map detection skipped. User specified AP map and usage.` | Consistent with a configured access-port map. SEGGER documents explicit AP selection for multicore devices. The following `AP[4]: Core found` confirms successful access in this session. |
| CoreSight entries labeled `???` | Component identifiers were read, but these entries have no friendly label in the output. An explicit explanation of these exact entries was not found in the reviewed guides. They did not prevent core identification. This is not verification of all trace components. |
| `PACBTI extension: not implemented` | Reports an absent optional architecture feature, not a connection failure. Arm documents PACBTI as optional for Armv8.1-M. No setup change is indicated by this line alone. |
| `Secure debug: enabled` | Reports secure debug access as enabled. It is not an error or proof that all security configuration has been audited. No security settings were changed for this review. |

References: [SEGGER J-Link User Guide](https://kb.segger.com/J-Link_Software_and_Documentation_Pack), [AP configuration reference](https://kb.segger.com/J-Link_Command_Strings#CORESIGHT_SetIndexAHBAPToUse), [connection troubleshooting](https://kb.segger.com/J-Link_Troubleshooting), and [Arm PACBTI overview](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-1-m-pointer-authentication-and-branch-target-identification-extension).

The reviewed troubleshooting guidance addresses failed connections, missing target reference voltage, and interface problems. The supplied logs show a nonzero reference voltage and successful SWD core identification. No corrective action is indicated by this connection test. The AppKit guide does not provide a line-by-line decoder for the Commander output.

## Local workspace and reproducibility

Project root: `~/Developer/mnist_alif/`.

- `app-release-exec-macos/`: Security Toolkit, application binaries, and packaging configurations.
- `alif_appkit-template/`: retained template project and Blinky baseline.
- `alif_ml-embedded-evaluation-kit/`: ML source, dependencies, models, and separate build directories.
- `docs/`: this record, guides, and `220-00320-C_E8-AppKit_sd_052626 (1).pdf` schematics.

ML repository HEAD inspected on December 30: `4b8b3d4496152ed87092dbfabdc21afe704b0ee0`. Local source modifications exist, so this commit alone does not reproduce the current binaries. Host checks established GNU Make 4.4.1, GCC 13.3.1, and libsndfile 1.2.2_1. Required model resources for the tested TFLM and ExecuTorch applications were prepared successfully. Make and the Arm compiler tools were made available in new terminal sessions.

## Verified ML applications

| Application | Build and runtime configuration | Observed result |
| --- | --- | --- |
| KWS | `build_alif_kws`, AppKit-e8, RTSS-HE, GCC, TFLM, U55 H128, UART2, PDM microphones, display disabled | Recognized spoken keywords. Nonzero microphone samples and NPU activity. Example inference time about 2.64 ms, excluding audio capture and preprocessing. |
| Image classification | `build_alif_img_class`, AppKit-e8, RTSS-HP, GCC, ExecuTorch, U85, UART4, OV5675, display enabled, `ROTATE_DISPLAY=180` | Live preview, upright interface, classification output, and NPU execution verified. Laptop/monitor scene produced relevant labels. This is an image classifier, not a VLM, and was not a formal accuracy evaluation. |
| Combined KWS + image classification | Existing KWS binary on HE and latest image-classification binary on HP | User confirmed spoken “go” starts and “stop” stops classification, with little perceived delay. UART2 showed keyword recognition and the stop-command sending path. Command latency was not instrumented. |
| Generic Inference Runner | `build_hp_infrun`, AppKit-e8, RTSS-HP, GCC, TFLM, U55 H256, Shared_Sram, UART4, `RTSS-HP-infrun`, display disabled | User log ends with `Inference completed.` and `program terminating...`. Single-run termination is expected. |

### Camera and display findings

The initial MT9M114 build failed during sensor initialization. Switching `ALIF_CAMERA_MODULE` to `OV5675` resolved startup and enabled the live preview. The working driver selection is verified operationally. A separate sensor-ID register read was not performed.

The ML kit's general camera default is MT9M114 even with AppKit-e8 selected. The [Alif viewfinder README](https://github.com/alifsemi/alif_M55-viewfinder#readme) identifies OV5675 as the E8 AppKit default. Hardware guide AUGD0028 describes the camera connectors but does not name the sensor. Schematic page 9 shows two MIPI-CSI data lanes and a clock pair. Page 1 records OV5675 in revision B, while revision C says “Changed camera used” without naming the replacement there.

`ROTATE_DISPLAY=180` rotates LCD output, including text and preview. It does not rotate the model's input tensor. The user confirmed upright display and functioning classification afterward.

### Local source modifications

- `source/hal/source/components/audio_alif/source/alif/mic_listener.c`: repetitive PDM audio-detection diagnostic suppressed. KWS was rebuilt and tested afterward.
- `source/hal/source/components/camera/source/alif/source/camera.c`: labeled `[CAMERA_INIT]` failure messages added.
- `dependencies/cmsis-alif/Alif_CMSIS/Source/Driver_CPI.c`: `[CAMERA_POWER]` diagnostics added for driver state, sensor initialization, MIPI startup, and ISP startup. This is a local dependency modification.
- `source/hal/source/platform/alif/cmsis-pack/Boards/utils/board_utils.c`: user remapped single-shot button 1 from joystick contact D to A consistently across setup and reading. Center still toggles continuous mode. Image classification was rebuilt and packaged with this change. Explicit confirmation of the physical direction test was not supplied before the combined demo test.

Joystick contact letters are not compass directions. SW2 is JS1400BFQ. Its opposing contacts are A/D and B/C. D was observed to move toward the camera in the user's camera-at-top orientation. Display rotation does not remap the joystick. The shared source change was not rebuilt into the retained, previously tested KWS binary.

Camera diagnostics remain in the source. No cleanup has been performed. Recent image-classification builds succeeded with an RWX LOAD-segment linker warning, which has not been resolved or independently assessed.

### Generic Inference Runner interpretation

Selected model: `resources_downloaded/inference_runner/dnn_s_quantized_vela_H256_Shared_Sram.tflite`, 86,816 bytes. It takes fp32 input `[1, 250]` and produces fp32 output `[1, 12]`. The reported operators are QUANTIZE, ethos-u, and DEQUANTIZE.

This build fills the input buffer with pseudorandom bytes and runs once. For fp32 tensors these are arbitrary bit patterns, potentially including extreme values or NaNs. There is no representative sensor input or comparison with known-correct output. Success verifies runtime loading and execution, not prediction accuracy or numerical correctness.

Observed NPU counters: 49,748 active, 11,884 idle, 61,632 total cycles. The 400 MHz startup value is the processor clock, not a verified NPU clock for converting those counters to time. Reported tensor-arena usage was 1,840 bytes and is not a total application-memory measurement.

## Programming and serial-console reference

All paths below are relative to `app-release-exec-macos/`.

| Configuration in `build/config/` | Binary files in `build/images/` | Boot targets and MRAM addresses |
| --- | --- | --- |
| `kws_demo.json` | `mlek_alif_kws.bin` | HE at `0x80480000` |
| `img_class_demo.json` | `mlek_alif_img_class.bin` | HP at `0x80008000` |
| `kws_IC_demo.json` | Both files above | HP and HE at their respective addresses |
| `inference_runner_demo.json` | `mlek_inference_runner.bin` | HP at `0x80008000` |

Copy a fresh build's `bin/sectors/<use_case>/mram.bin` to the corresponding toolkit filename. Do not reuse an older renamed binary from the build directory. JSON selects filenames and cores, not camera settings or automatically the latest build.

Generate the chosen package with `./app-gen-toc -f build/config/<configuration>.json`. This replaces the default `build/AppTocPackage.bin`. Close the serial console, connect through PRG USB with SW4 on SEUART, then program with `./app-write-mram -p -d`.

For runtime logs, disconnect before switching SW4, choose UART2 for KWS or UART4 for image classification/runner, and reconnect. Open the console before pressing SW1 RESET to capture startup. SW4 selects the observable serial output, not which core runs.

Picocom corrected the staircase line formatting seen with screen:

```bash
picocom -b 115200 --imap lfcrlf <actual-/dev/cu.usbmodem-port>
```

Exit with Ctrl+A, then Ctrl+X. The port can change after reconnection. A blank or static LCD is not a failure criterion for the display-disabled runner.

Before the combined test, toolkit binaries matched the corresponding local build outputs byte for byte: KWS 613,856 bytes, image classification 4,603,552 bytes. Their configured MRAM byte ranges did not overlap. This was not a full independent RAM-layout audit. The runner binary checked before programming was 781,072 bytes.

To restore the combined demo, regenerate using `kws_IC_demo.json` and program that package. There is no need to delete the runner files. This restores a boot configuration and overwrites the HP application region, rather than running the runner alongside the combined demo.

## Remaining guide topics and learning direction

The basic setup and three supplied application types have been exercised. The guide's later sections are optional capabilities, not remaining mandatory setup:

1. Model storage in external OSPI flash for models too large for MRAM.
2. Higher external flash/PSRAM clock speeds, requiring calibration. Calibration can overwrite external memory.
3. Energy measurement using an INA228 and additional hardware.
4. Custom-model deployment with TFLM or ExecuTorch, including preprocessing and postprocessing.
5. Memory allocation and linker configuration for different model sizes and core combinations.
6. Other examples: object/face detection, visual wake words, noise reduction, and speech recognition. Verify the selected example's framework, model, accelerator, and memory requirements before building. The guide's general tested-use-case list does not prove every E8 configuration works.

Recommended learning sequence, not yet executed:

- Trace one working application from input capture through preprocessing, tensors, NPU execution, and output interpretation. Understand MRAM versus SRAM, model weights versus working buffers, and the separation between HE and HP.
- Try `alif_object_detection` with the supplied face-detection model. This provides a concrete comparison between whole-image classification and locating faces. Confirm the exact supplied model and configuration before proceeding.
- Alternatively, use `alif_vww` to study a simpler person-present/person-absent decision. Trying every optional demo is unnecessary.
- Move to a small custom model with representative inputs and a trusted host baseline. For an MNIST project, establish preprocessing, quantization, output comparison, memory use, and latency before adding a camera interface.
- Defer external-memory tuning, energy instrumentation, and larger speech models until a learning question or resource requirement makes them useful.

Unverified areas include systematic accuracy testing, host-versus-board numerical agreement, measured voice-command latency, power/energy, external-memory calibration, full interactive debugging, and the remaining optional applications. No additional hardware changes or installations are required merely to call the current setup complete.
