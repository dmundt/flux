# Flux Platform and Backend Specification v0.1

## Initial target

Windows is the first production platform. Linux and macOS follow after core behavior is stable.

## Boundary rule

Public Flux controls and application views contain no Win32, D3D, Vulkan, Metal, Wayland, X11, Cocoa, or cgo-specific types.

Platform code resides under:

```text
internal/platform/windows
internal/platform/darwin
internal/platform/wayland
internal/platform/x11
```

Renderer code resides under `internal/render`.

## Windows implementation direction

Initial Windows target:

- Win32 top-level windows and message loop
- D3D11 as first renderer candidate
- native DPI/theme/backdrop integration
- native clipboard and IME integration
- accessibility bridge to Windows accessibility APIs

This direction may change during v0 if a backend prototype demonstrates a materially simpler or more reliable implementation, but such a change requires updating `DECISIONS.md` and this file.

## Foreign-function policy

Prefer Go implementations for framework logic. Native interop is allowed where it provides platform/GPU/text capabilities.

Rules:

- isolate cgo/native calls under `internal`;
- never expose C pointers/native handles as normal public component state;
- batch hot-path native calls where practical;
- maintain pure-Go headless implementations for core tests;
- build tags separate platform implementations.

## Windowing

The platform window abstraction must provide:

- create/show/close
- logical and physical size
- DPI/scale factor
- invalidation/frame request
- pointer/keyboard events
- focus/activation
- cursor
- visibility/minimize state as needed
- system theme change
- backdrop request/fallback
- clipboard/IME bridge

## Renderer abstraction

```go
type renderer interface {
    Resize(Size) error
    Draw(*scene.Scene) error
    Close() error
}
```

Renderer receives resolved Scene commands only. It does not know Button, Checkbox, Menu, or other component types.

## D3D11 initial backend

The first Windows renderer should prove:

- swap chain/presentation
- solid quads
- rounded rectangles
- borders
- clips
- shadows sufficient for initial controls
- glyph atlas
- image atlas

Custom paths/shaders follow after foundation.

## Text dependencies

Choice of shaping/font libraries is deliberately not frozen until a prototype compares platform-native and cross-platform approaches against:

- shaping correctness
- fallback quality
- bidi support
- Windows IME/edit integration
- Linux/macOS portability
- maintenance burden

AI agents must not add a permanent external text dependency without a documented decision.

## Layout dependency policy

Likewise, no permanent Taffy/Yoga/native layout dependency is currently approved. Phase 5 must either implement the specified Row/Column model or document and approve a dependency that preserves the public API and headless testing model.

## Mica/backdrop

`BackdropMica` and `BackdropMicaAlt` are semantic requests. Windows uses native supported behavior where available. Unsupported/disabled cases resolve to theme-defined solid fallback without application intervention.

## File dialogs

File pickers are platform operations, not GPU-rendered Flux dialogs. Exact public async API is deferred until the event-loop integration exists. Do not freeze a blocking file-dialog API prematurely.

## Accessibility

Platform accessibility bridges consume Flux's semantic accessibility tree. Controls do not implement platform accessibility directly.

## Headless backend

Headless platform/renderer behavior is mandatory for tests and must not require desktop APIs or GPU hardware.

It supports:

- deterministic logical window size/DPI
- input injection
- frame execution
- Scene capture
- golden rendering when software rasterization exists

## Build tags

Use standard Go platform build constraints (`windows`, `darwin`, `linux`) and narrower backend tags only when required. Platform-independent public package files must compile wherever the supported core can compile.

## Required prototype gates

Before declaring the Windows backend foundation stable:

- create/show/close window
- DPI-change test
- continuous resize without deadlock
- pointer and keyboard input
- frame scheduling/invalidation
- D3D scene presentation
- device-loss/error path design
- clipboard
- basic IME round trip
- light/dark theme notification
- Mica fallback
