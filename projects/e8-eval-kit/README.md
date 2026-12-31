# E8 evaluation kit experiments

The [setup record](../../docs/alif_e8_appkit_resources.md) describes tested demos, build settings, programming steps, and remaining limitations.

## Saved files

- `upstream.json` records the exact upstream commits and checkout locations.
- `patches/ml-evaluation-kit.patch` preserves quieter microphone logging, camera diagnostics, and the joystick remapping.
- `patches/cmsis-alif.patch` preserves camera power diagnostics in the nested CMSIS dependency.
- `patches/appkit-template.patch` preserves the AppKit target and macOS VS Code configuration changes.
- `config/` contains the four application packaging JSON files, copied from the Security Toolkit.

The keyword spotting, image classification and combined configurations match the JSON examples in the [Alif setup guide](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit/blob/4b8b3d4496152ed87092dbfabdc21afe704b0ee0/ML_Embedded_Evaluation_Kit.md#L472-L570). The inference runner uses the image classification settings with a different application name and binary. The device settings are unchanged. See the [third-party notices](../../THIRD_PARTY_NOTICES.md) for source and license details.

These are snapshots taken on December 31, 2026. Editing the local checkouts or toolkit configurations does not update these copies automatically. The generated `.cmsis/tools-environment.yml` is machine-specific and is not included.

## Restoring the source changes

Clone the repositories listed in `upstream.json` into the recorded locations and check out their recorded commits. Initialize the evaluation kit's dependencies using its guide, then verify the nested `dependencies/cmsis-alif` checkout matches its recorded commit.

From the root of this exploration repository, apply each patch to a clean checkout:

```bash
git -C alif_appkit-template apply ../projects/e8-eval-kit/patches/appkit-template.patch
git -C alif_ml-embedded-evaluation-kit apply ../projects/e8-eval-kit/patches/ml-evaluation-kit.patch
git -C alif_ml-embedded-evaluation-kit/dependencies/cmsis-alif apply ../../../projects/e8-eval-kit/patches/cmsis-alif.patch
```

Do not apply these again to the current checkouts. They already contain the changes. To refresh a patch after making further tracked edits, run `git diff --binary --ignore-submodules=all HEAD` inside its checkout and save the output to the matching patch file. New untracked source files need deliberate inclusion and are not captured by that command.

Copy the chosen configuration from `config/` into the Security Toolkit's `build/config/` when preparing a package. It also requires the toolkit's `app-device-config.json`, the correct device selection, and freshly built binaries at the paths described in the setup record. This repository does not include toolkit executables, signing material, models, or firmware binaries.

These files preserve the source edits and packaging settings. They are not a fully automated or byte-for-byte reproducible build. Follow the upstream installation guide and the recorded build settings. Upstream code retains its original license terms.
