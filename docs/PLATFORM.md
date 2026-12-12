# Flux Platform and Backend Specification v0.1

Windows is first production platform; Linux/macOS follow.

Public APIs expose no native backend types. Platform code under `internal/platform/{windows,darwin,wayland,x11}`; renderer under `internal/render`.

## Windows direction

Win32 windows/message loop, D3D11 first renderer candidate, native DPI/theme/backdrop, clipboard/IME, accessibility bridge. Changes require decision update.

## Native boundary

Prefer Go framework logic. Isolate native calls under internal, never expose native pointers as component state, batch hot calls, preserve pure-Go headless tests, use build tags.

## Window abstraction

Create/show/close, size, DPI, frame request, input, focus/activation, cursor, visibility, theme changes, backdrop fallback, clipboard/IME.

```go
type renderer interface { Resize(Size) error; Draw(*scene.Scene) error; Close() error }
```

Renderer knows Scene, not controls.

## D3D11 proof

Swap chain, quads, rounded rectangles, borders, clips, shadows, glyph atlas, image atlas. Paths/custom shaders later.

## Dependencies

Text shaping/font dependency and layout dependency are not frozen. Permanent dependencies require documented decisions and must preserve public API/headless model.

## Backdrop/file dialogs/accessibility

Mica/MicaAlt are semantic requests with solid fallback. File pickers are native platform operations; async public API deferred. Accessibility consumes Flux semantic tree.

## Headless

Mandatory without desktop APIs/GPU: deterministic size/DPI, input injection, frame execution, Scene capture, golden rendering.

## Prototype gates

Window lifecycle, DPI, resize, input, scheduling, D3D presentation, device-loss design, clipboard, IME, theme notifications, Mica fallback.
