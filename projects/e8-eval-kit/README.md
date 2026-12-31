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

Do not apply these again to the current checkouts. They already contain the changes. See the update instructions below when saving further edits.

Copy the chosen configuration from `config/` into the Security Toolkit's `build/config/` when preparing a package. It also requires the toolkit's `app-device-config.json`, the correct device selection, and freshly built binaries at the paths described in the setup record. This repository does not include toolkit executables, signing material, models, or firmware binaries.

These files preserve the source edits and packaging settings. They are not a fully automated or byte-for-byte reproducible build. Follow the upstream installation guide and the recorded build settings. Upstream code retains its original license terms.

## Updating patches after editing Alif code

The parent repository tracks saved patches, not the contents of the ignored vendor checkouts. Regenerate the relevant patch after editing source code, then review, commit, and push it.

### 1. Check the baseline and new files

Start from the exploration repository root:

```bash
cd ~/Developer/mnist_alif

git -C alif_ml-embedded-evaluation-kit status --short
git -C alif_ml-embedded-evaluation-kit rev-parse HEAD
```

Use the corresponding checkout path when working on the template or nested CMSIS dependency. Compare its `HEAD` with the commit recorded in `upstream.json`. These instructions assume they still match. If you pulled upstream changes, switched commits, or committed inside a vendor checkout, reconcile the baseline and patch together before proceeding. Simply regenerating against a new `HEAD` can omit previously saved changes.

New source files marked `??` are not included in a normal diff. For each new file you intend to preserve, use intent-to-add before generating the patch. For example, replacing the example path with your actual file:

```bash
git -C alif_ml-embedded-evaluation-kit add -N path/to/new_file.cc
```

This lets the diff include the new file without committing it. Use the nested CMSIS checkout for files belonging to that dependency. Do not include generated files, credentials, or downloaded resources.

### 2. Regenerate the relevant patches

Run only the commands for checkouts you changed, from the exploration repository root:

```bash
# ML application and board-interface changes
git -C alif_ml-embedded-evaluation-kit diff --binary --ignore-submodules=all HEAD \
  > projects/e8-eval-kit/patches/ml-evaluation-kit.patch

# Driver changes in the nested CMSIS dependency
git -C alif_ml-embedded-evaluation-kit/dependencies/cmsis-alif diff --binary --ignore-submodules=all HEAD \
  > projects/e8-eval-kit/patches/cmsis-alif.patch

# VS Code / CMSIS starter-template changes
git -C alif_appkit-template diff --binary --ignore-submodules=all HEAD \
  > projects/e8-eval-kit/patches/appkit-template.patch
```

Each command replaces the saved patch with all current tracked changes relative to that checkout's `HEAD`, including earlier edits. It does not change the source files. The main ML patch deliberately excludes submodules, so CMSIS driver changes require their own patch.

Check that each command succeeds. Shell redirection replaces the destination even if Git fails. If a patch unexpectedly becomes empty or loses changes, stop and inspect the baseline and checkout status before committing.

### 3. Copy changed programming configurations

Configurations are separate snapshots. For example, after editing the combined demo configuration in the toolkit:

```bash
cp app-release-exec-macos/build/config/kws_IC_demo.json \
  projects/e8-eval-kit/config/kws_IC_demo.json
```

Use the matching filename for the other demos. Copy only the intended configuration, not toolkit binaries or signing material.

### 4. Review, commit, and push

```bash
git status --short
git diff --stat
git diff -- projects/e8-eval-kit/patches/ projects/e8-eval-kit/config/

git add projects/e8-eval-kit/patches/ projects/e8-eval-kit/config/
git diff --cached --stat
git commit -m "Update E8 source patches and configurations"
git push
```

Review the staged files before committing. Saving a patch does not demonstrate that the firmware builds or works on the board. Run the checks appropriate to the source changes and retain any relevant limitations in the setup record.

When working through Codex, ask: “Refresh the relevant patches and configurations, verify that the patches reproduce my current edits against the recorded upstream commits, and show me the changes.” Request a commit and push when ready to publish them.
