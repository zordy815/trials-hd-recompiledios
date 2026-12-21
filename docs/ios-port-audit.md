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
- The project includes `cmake/sdk_patches.cmake`. It applies sorted `patches/rexglue-sdk/*.patch` files to the SDK submodule. The patch directory is an active SDK adaptation mechanism. The first touch-event patch is present, but remains un-applied and uncompiled until checked against a local SDK checkout.
- `generated/rexglue.cmake` adds the SDK from `REXSDK_DIR`, links `rex::runtime`, and invokes `rexglue_configure_target`.
- The exact SDK gitlink in this branch is `c94f5ebdcb3c9d1a460ca48e04f9758448f8d518`, which is ReXGlue v0.10.0 (release commit dated 2026-08-21). The audit below is pinned to that exact source revision.
- `CMakePresets.json` has Linux, macOS, and Emscripten presets; no iOS preset.

## App-level build findings

Inspection of the current root `CMakeLists.txt` adds these concrete constraints:

- The native app target is created with `add_executable` (with the Windows GUI-subsystem exception), not an iOS `.app` bundle target. There is no `MACOSX_BUNDLE`, iOS bundle identifier, Info.plist, asset catalog, or Xcode signing configuration in this file.
- `TRIALSHD_WEBGPU` defaults to ON. If Dawn is not found, configuration invokes `tools/build_dawn.sh`, which is a desktop-oriented dependency build and is not an iOS dependency strategy.
- The native plugin list starts with `xenos`; WebGPU is appended when enabled. The iOS build must make an explicit, validated renderer/dependency choice rather than inheriting desktop defaults.
- The non-Windows runtime staging target copies shared runtime and GPU plugin libraries next to the executable. iOS packaging instead needs the correct frameworks/static linkage and bundle resource placement; this staging logic cannot simply be reused.
- The current source list includes desktop-oriented helpers such as the virtual-pad harness and installer dialog. They should be conditionally excluded only after their actual iOS replacements and required runtime paths are identified.

## Pinned ReXGlue v0.10.0 findings

The following files were read at SDK commit `c94f5ebdcb3c9d1a460ca48e04f9758448f8d518`:

- SDK root `CMakeLists.txt`: Apple targets are assigned `mac-amd64` or `mac-arm64`; the platform list has Windows, Linux, and macOS only. The Apple deployment target is configured as macOS 13.3. iOS therefore needs a distinct platform classification and deployment target before a CMake preset can work.
- `include/rex/platform.h`: platform macros include MAC, WIN32, Android, and Linux, but no iOS. It must distinguish iOS before the macOS case and define a stable `REX_PLATFORM_IOS` macro.
- `src/ui/window_sdl.cpp`: surface selection is Windows, macOS, or GNU/Linux/X11. The iOS UIKit/Metal surface is not implemented by this file. Treating iOS as macOS would select the macOS CoreFoundation/SDL-metal surface path; treating it as non-Mac would fall into X11 headers.
- `include/rex/ui/surface.h`: the generic surface types include Android native window, Wayland, XCB, Win32 HWND, and CAMetalLayer. CAMetalLayer is documented as macOS-only; there is no UIKit view/layer lifecycle owner in the current surface abstraction.
- `src/ui/windowed_app_context_sdl.cpp`: the SDL context owns a conventional SDL event loop and initializes the video subsystem itself. Its event dispatcher handles window, keyboard, text, mouse, and drop events, but not SDL finger events.
- `src/input/sdl/sdl_input_driver.cpp`: the SDL event watch explicitly filters out events at or beyond `SDL_EVENT_FINGER_DOWN`. There is no touch-to-gamepad input path in this SDK revision.
- `src/ui/vulkan/vulkan_instance.cpp`: the Vulkan instance requests `VK_EXT_metal_surface` when the Metal platform macro is enabled, but its Apple loader setup uses macOS-specific runtime path discovery and dylib candidates. That is not yet an iOS loader or app-bundle integration.
- SDK `.gitmodules`: the dependency graph includes SDL3, Vulkan-Headers, Vulkan-Loader, MoltenVK, Vulkan Memory Allocator, glslang, SPIRV-Tools, FFmpeg, and other libraries. Each pinned dependency needs an iOS build/link audit; SDL3's iOS support alone does not make the SDK target iOS-compatible.

These findings replace earlier generic upstream observations that referenced a newer SDL UI source path. The exact v0.10.0 files above are the relevant source for this project.

## Graphics

- `TrialsHdApp::OnPreSetup` defaults the native renderer to the `xenos` GPU plugin.
- The Apple-specific block sets MoltenVK environment variables. This is not proof of an iOS-ready surface or renderer path.
- The SDK has a Vulkan/Metal surface path, but its current loader and surface ownership are macOS-specific. A UIKit-backed CAMetalLayer implementation and correct iOS Vulkan loader packaging are still required.
- The project also has an optional Dawn/WebGPU plugin, but its native build path and presentation setup are not currently configured as an iOS target.
- Do not switch renderers or strip graphics features merely to get a compile.

## Input and touch

- `src/keyboard_controls.cpp` maps throttle, brake, and lean to keyboard bindings.
- `src/virtual_pad.cpp` attaches an SDL virtual joystick from an environment variable and reads scripted commands; it is a test harness, not a touch UI.
- The SDK SDL input driver ignores finger events. A production touch overlay needs a deliberate UI/event path and should feed the existing input abstraction while preserving independent simultaneous touches, cancellation, and adjustable layout.

## Audio

- `src/fallback_audio.cpp` first attempts `SDLAudioSystem::CreateDriver` and falls back to a paced silent driver if device creation fails.
- There is no explicit iOS audio-session policy in this application file. Verify SDL3's iOS audio integration and interruption/resume behavior before adding a parallel backend.

## Storage and game data

- `TrialsHdApp::OnConfigurePaths` searches executable-relative and current-working-directory `assets` folders.
- It derives user data and cache roots from the config path / executable folder and attempts legacy desktop-home migration.
- `src/installer/game_installer.cpp` uses standard filesystem operations to scan and extract STFS packages.
- iOS needs explicit sandbox roots (Application Support for internal data/settings, Caches for regenerable data, and Documents only for intentionally user-visible content), created before use. The existing save format and installer should be retained where possible.

## First implementation sequence

1. Keep the exact SDK v0.10.0 pin fixed while auditing its dependency and platform surface.
2. Build an iOS platform layer: platform detection, UIKit/SDL window ownership, CAMetalLayer surface lifecycle, and an iOS-safe Vulkan loader strategy.
3. Add an iOS Xcode app bundle and dependency targets only after the SDK and renderer can compile for device arm64 and simulator arm64.
4. Add lifecycle-safe pause/resume, sandbox paths, audio interruption handling, and the touch overlay.
5. Build on a macOS/Xcode runner and record actual compiler output. Device testing, signing, and IPA generation are separate verification gates.

## Verification status

- Repository source audit: completed for the files listed above.
- Exact ReXGlue gitlink SHA: confirmed.
- iOS CMake configure/build: not run.
- iOS app bundle: not produced.
- iPhone/iPad runtime, rendering, audio, touch, persistence, and lifecycle tests: not run.
- Signed IPA: not produced.

## First SDK implementation patch

An SDK touch-event patch is maintained at `patches/rexglue-sdk/0001-sdl-touch-events.patch`, targeting the exact v0.10.0 source paths and blob IDs:

- Adds SDL finger down/up/motion/canceled events to the SDL windowed context dispatch.
- Maps each SDL touch-device/finger pair to a stable UI pointer ID, preserving simultaneous active fingers.
- Converts normalized SDL coordinates to physical window pixels and forwards the existing `TouchEvent` type through `Window::OnTouchEvent`.
- Uses the existing `WindowInputListener::OnTouchEvent` / `ImGuiDrawer::OnTouchEvent` path rather than inventing a parallel UI event API.

The SDL3 submodule revision pinned by ReXGlue v0.10.0 defines all four finger event constants and the `SDL_TouchFingerEvent` fields used by the patch.

**Status:** patch file committed to the project branch, but it has not yet been applied to a local SDK checkout or verified with `git apply --check`, a compiler, or a running app. It is input plumbing only; the game's visible touch-control overlay, multitouch gamepad mapping, configurable layout, and iOS window/surface integration are still not implemented.


## Follow-up: initial SDL multitouch event plumbing

Updated `patches/rexglue-sdk/0001-sdl-touch-events.patch` against the pinned ReXGlue v0.10.0 source files. It routes SDL finger down, motion, up, and canceled events from the SDL app context into the existing `Window::OnTouchEvent` listener path, and maps SDL's (touch device, finger) identity to stable active pointer IDs so simultaneous fingers remain distinct. It also emits cancellation for every active pointer on window focus loss and before window destruction.

The patch uses the SDK's existing `TouchEvent` abstraction and scales normalized SDL coordinates to physical window pixels. It does not yet implement Trials HD's on-screen throttle, brake, or lean controls, nor a configurable touch layout.

Verification: patch file is committed. Its target files, `TouchEvent` API, SDL finger event path, `WindowDestructionReceiver`, and the pinned SDL3 `SDL_GetWindowSizeInPixels` signature were inspected at the exact dependency revisions. The patch has not been applied by `git apply`, compiled, or runtime-tested; it must be build-verified before being treated as working code.


## Phase 1 follow-up: platform adaptation matrix

The pinned SDK source was re-opened at `c94f5ebdcb3c9d1a460ca48e04f9758448f8d518` to cross-check the iOS boundary.

| Area | Existing SDL3 reuse | iOS-specific work still required |
|---|---|---|
| Window creation | Keep `SDL_CreateWindow`, SDL window IDs, sizing, and event queue. | iOS window flags/size policy, UIKit-owned lifecycle, orientation and safe-area behavior; remove desktop-only monitor/fullscreen assumptions. |
| Native surface | SDL creates the native iOS window/view. | Add an iOS surface path and ensure the Vulkan/Metal surface is created from the iOS SDL window's Metal layer. The current source selects only Win32, macOS, or X11/Wayland. |
| Graphics/presentation | Preserve the existing presenter and Vulkan renderer if the backend supports the iOS surface and loader. | Add iOS platform classification, MoltenVK/iOS loader linkage and bundle packaging; confirm swapchain/present behavior across background/foreground. The current Apple loader setup is not evidence of iOS support. |
| Keyboard/controller | SDL3 keyboard and gamepad APIs remain available where hardware exists. | Treat hardware keyboard/controller as optional; do not make them prerequisites for play. |
| Mouse | Keep SDL mouse events for supported iPad/pointing-device use. | Disable desktop cursor capture/warping and desktop-only mouse assumptions on iPhone. |
| Touch | SDL3 already defines finger down/up/motion/canceled events and normalized coordinates. | Route those events into ReXGlue's existing `TouchEvent` listener abstraction; track multiple pointers and cancel on interruption. The current `SDLInputDriver` is a controller driver, not a touch-to-gamepad adapter. |
| Filesystem | Keep `std::filesystem` for ordinary file operations. | Resolve all roots inside the iOS app sandbox; use Application Support for saves/config, Caches for regenerable data, and a deliberate user-import path for game packages. No executable-relative or current-working-directory assumptions. |
| Lifecycle | Keep SDL's event loop and window focus notifications. | Handle SDL app background/foreground events, suspend/resume guest/audio/GPU safely, and recreate or refresh presentation resources as required. Current dispatcher has no explicit app-background/foreground handling. |

Additional source-level checks:
- `include/rex/platform.h` tests `TARGET_OS_MAC` before any iOS distinction, so iOS would currently be classified as `REX_PLATFORM_MAC`; add a more-specific iOS test before the macOS branch.
- `src/ui/window_sdl.cpp` includes Cocoa/CoreFoundation and SDL Metal APIs for `REX_PLATFORM_MAC`, and includes X11 headers in its final `else`. An iOS macro must select a dedicated branch before either desktop path.
- `include/rex/ui/surface.h` names its CAMetalLayer surface as macOS-only. The iOS surface type/ownership contract must be made explicit rather than silently treating iOS as macOS.
- The pinned SDL3 `SDL_EventFilter` documentation says the return value of an event-watch callback is ignored. The SDK's controller event watch therefore does not drop finger events from the SDL queue; the missing path is the window-context dispatcher and UI listener forwarding, not an event-watch filter bug.
- The pinned SDL3 `SDL_TouchFingerEvent` contains `touchID`, `fingerID`, normalized `x/y`, and `windowID`; the four finger event constants used by the patch exist in the pinned headers.
- The SDK's `Window` already exposes `AddInputListener` / `RemoveInputListener` and has a protected `OnTouchEvent` dispatcher. The adaptation reuses this path; it does not create a parallel input API.

## Phase 2 implementation status

The updated SDK patch now:
1. Declares an SDL touch handler and maps each `(touchID, fingerID)` pair to a stable 32-bit pointer ID.
2. Routes finger down, motion, up, and canceled events from `SDLWindowedAppContext::ProcessEvent` to `WindowSDL`.
3. Scales normalized finger coordinates using the SDL window's physical pixel dimensions before constructing the existing `TouchEvent`.
4. Sends cancellation events for all tracked pointers when focus is lost and before the native SDL window is destroyed.
5. Preserves existing keyboard, mouse, and controller paths; no changes were made to the SDL controller driver's event handling.

**Phase 2 verification gate:** the patch is committed, and its exact target files plus SDL/ReXGlue API signatures have been inspected. No local SDK checkout is available in this workflow, so `git apply --check`, C++ compilation, and runtime multitouch/interruption tests have not been performed. Do not treat the patch as build-verified yet.


## Patch revision note

The SDL touch patch was rewritten as small, zero-context insertion hunks after reviewing the exact pinned source line locations. This avoids ambiguous context around window teardown and keeps the public `HandleTouchEvent` entry point accessible to `SDLWindowedAppContext`, while `CancelActiveTouches` remains private.

The current patch revision forwards four SDL finger event types, allocates distinct pointer IDs per active device/finger pair, translates normalized coordinates to drawable pixels, and sends cancellation for all tracked touches on focus loss and normal window close. Existing keyboard, mouse, and controller paths are left unchanged.

The patch file's unified-diff insertion counts were checked programmatically. This is a format/count sanity check only, **not** equivalent to `git apply --check`. A local checkout of the exact pinned submodule is still required to verify applicability, compile the SDK, and test real multitouch behavior.
