# Flux Platform and Backend Specification v0.1

Windows is first; Linux/macOS follow. Public API contains no native backend types. Platform implementations live under `internal/platform/*`; renderer under `internal/render`.

## Windows direction

Win32 windows/message loop, D3D11 candidate renderer, native DPI/theme/backdrop, clipboard/IME, accessibility bridge. Material backend changes require documented decision updates.

## Native boundary

Prefer Go framework logic. Isolate cgo/native calls under internal, never expose pointers/handles as ordinary public state, batch hot calls, preserve pure-Go headless tests, use build tags.

## Platform window

Must provide create/show/close, logical/physical size, scale, frame request, input, focus/activation, cursor, visibility, system theme, backdrop fallback, clipboard/IME.

```go
type renderer interface { Resize(Size) error; Draw(*scene.Scene) error; Close() error }
```

Renderer consumes Scene only, never component types.

## D3D11 proof

Swap chain/presentation, quads, rounded rectangles, borders, clips, control shadows, glyph atlas, image atlas. Custom paths/shaders later.

## Dependency policy

Text shaping/font and layout dependencies are not permanently approved until prototypes compare correctness, portability, integration, and maintenance. Agents cannot add permanent dependencies without documented decisions.

## Backdrops, dialogs, accessibility

Mica/MicaAlt are semantic requests with solid fallback. File pickers are platform operations; exact async API deferred. Platform accessibility consumes Flux semantic tree.

## Headless backend

Mandatory, no desktop/GPU required. Supports deterministic size/DPI, input injection, frame execution, Scene capture, and software golden rendering. See `TESTING.md`.

## Prototype gates

Window lifecycle, DPI, resize, input, scheduling, D3D presentation/device-loss design, clipboard, IME round trip, theme notifications, Mica fallback.
