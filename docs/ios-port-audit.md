# Native iOS Port — Milestone 1 Source Audit

Branch: `ios-port`

This document records source-level findings from the current project. It is an audit, not a claim that an iOS build or runtime test has succeeded.

## Entry point and application shell

- `src/main.cpp` registers `TrialsHdApp::Create` through `REX_DEFINE_APP`.
- `src/trials_hd_app.h` implements `TrialsHdApp : rex::ReXApp`.
- The application currently uses `rex::ui::WindowedAppContext` and `rex::ui::WindowedApp`; the SDK's window/context implementation therefore needs an iOS-compatible host path, not just an alternate executable suffix.
- `src/exit_button.cpp` implements desktop-specific menu actions and calls `std::exit(0)` from the app's deferred quit path. These need lifecycle-aware behavior on iOS.

## Build and SDK integration

- Root `CMakeLists.txt` calls `project(trials_hd LANGUAGES CXX OBJC OBJCXX)` for all Apple builds, but the target is still created with `add_executable`; there is no iOS bundle configuration.
- The project includes `cmake/sdk_patches.cmake`. It applies sorted `patches/rexglue-sdk/*.patch` files to the SDK submodule. No patch file was present at the expected paths during this audit, so the patch directory is currently only an integration mechanism, not a verified implementation.
- `generated/rexglue.cmake` adds the SDK from `REXSDK_DIR`, links `rex::runtime`, and invokes `rexglue_configure_target`.
- `thirdparty/rexglue-sdk` is a Git submodule. Its contents were not returned by the repository file endpoint, so SDK internals must be inspected in a checkout or via the upstream SDK repository before writing SDK patches.
- `CMakePresets.json` has Linux, macOS, and Emscripten presets; no iOS preset.

## App-level build findings

Inspection of the current root `CMakeLists.txt` adds these concrete constraints:

- The native app target is created with `add_executable` (with the Windows GUI-subsystem exception), not an iOS `.app` bundle target. There is no `MACOSX_BUNDLE`, iOS bundle identifier, Info.plist, asset catalog, or Xcode signing configuration in this file.
- `TRIALSHD_WEBGPU` defaults to ON. If Dawn is not found, configuration invokes `tools/build_dawn.sh`, which is a desktop-oriented dependency build and is not an iOS dependency strategy.
- The native plugin list starts with `xenos`; WebGPU is appended when enabled. The iOS build must make an explicit, validated renderer/dependency choice rather than inheriting desktop defaults.
- The non-Windows runtime staging target copies shared runtime and GPU plugin libraries next to the executable. iOS packaging instead needs the correct frameworks/static linkage and bundle resource placement; this staging logic cannot simply be reused.
- The current source list includes desktop-oriented helpers such as the virtual-pad harness and installer dialog. They should be conditionally excluded only after their actual iOS replacements and required runtime paths are identified.

## Graphics

- `TrialsHdApp::OnPreSetup` defaults the native renderer to the `xenos` GPU plugin.
- The Apple-specific block sets MoltenVK environment variables. This is not proof of an iOS-ready surface or renderer path.
- The project also has an optional Dawn/WebGPU plugin, but its native build path and presentation setup are not currently configured as an iOS target.
- Required next inspection: SDK window/surface creation, Vulkan instance/device extensions, MoltenVK iOS support, and renderer resource behavior across UIKit background/foreground transitions. Do not switch backends or remove renderer features just to get a compile.

## Input and touch

- `src/keyboard_controls.cpp` maps throttle, brake, and lean to keyboard bindings.
- `src/virtual_pad.cpp` attaches an SDL virtual joystick from an environment variable and reads scripted commands; it is a test harness, not a touch UI.
- A production touch overlay should feed the existing game input abstraction and preserve simultaneous independent touches. Its layout/configuration and cancellation behavior remain unimplemented.

## Audio

- `src/fallback_audio.cpp` first attempts `SDLAudioSystem::CreateDriver` and falls back to a paced silent driver if device creation fails.
- There is no explicit iOS audio-session policy in this application file. Verify SDL3's iOS audio integration and interruption/resume behavior before adding a parallel backend.

## Storage and game data

- `TrialsHdApp::OnConfigurePaths` searches executable-relative and current-working-directory `assets` folders.
- It derives user data and cache roots from the config path / executable folder and attempts legacy desktop-home migration.
- `src/installer/game_installer.cpp` uses standard filesystem operations to scan and extract STFS packages.
- iOS needs explicit sandbox roots (Application Support for internal data/settings, Caches for regenerable data, and Documents only for intentionally user-visible content), created before use. The existing save format and installer should be retained where possible.

## First implementation sequence

1. Inspect the exact SDK submodule revision and relevant SDK sources: platform detection, app/window context, SDL initialization, filesystem roots, GPU surface/presentation, audio driver, and lifecycle event dispatch.
2. Establish an iOS toolchain/Xcode configuration and confirm which dependencies can be built for iOS before creating a bundle target.
3. Implement platform and lifecycle changes in isolated SDK patch files; keep desktop behavior unchanged.
4. Add iOS sandbox path policy and touch overlay, then connect them to the existing runtime/input abstractions.
5. Build on a macOS/Xcode runner and record actual compiler output. Device testing, signing, and IPA generation are separate verification gates.

## Verification status

- Repository source audit: completed for the files listed above.
- iOS CMake configure/build: not run.
- iOS app bundle: not produced.
- iPhone/iPad runtime, rendering, audio, touch, persistence, and lifecycle tests: not run.
- Signed IPA: not produced.

## SDK source findings (upstream ReXGlue)

The upstream SDK source was inspected separately from the app repository:

- `include/rex/platform.h` includes `TargetConditionals.h` but checks `TARGET_OS_MAC` first and defines only MAC, WIN32, Android, and Linux flags. There is no iOS platform flag; iOS needs to be distinguished before the macOS branch.
- SDK root `CMakeLists.txt` sets the Apple deployment target to macOS 13.3, classifies every `APPLE` target as `mac-amd64` or `mac-arm64`, and explicitly rejects other platforms. An iOS preset alone cannot pass this platform setup.
- `src/ui/sdl3/sdl3_ui_driver.cpp` creates an SDL window and has a `REX_PLATFORM_MAC`-guarded Metal view path. Its event dispatcher currently routes keyboard, text, mouse, window and drop events; it does not dispatch SDL finger/touch events into the ReXGlue input abstraction. A production touch overlay will need an explicit input path.
- The UI driver has desktop window operations such as resizing, monitor selection, fullscreen modes, cursor and clipboard handling. iOS should use a constrained native window policy rather than pretending those desktop operations are supported.
- The SDK's existing Metal view code is a macOS path. It does not establish a ready-made iOS presentation implementation.

These findings are based on the inspected upstream files `CMakeLists.txt`, `include/rex/platform.h`, and `src/ui/sdl3/sdl3_ui_driver.cpp`. The project submodule revision still needs to be confirmed against the exact checked-out source before generating a patch.
