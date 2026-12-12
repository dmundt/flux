# Flux Design Specification v0.1

## Definition

Flux is a GPU-accelerated desktop UI framework for Go, architecturally inspired by Zed GPUI, native desktop frameworks, and the Windows 11 Fluent visual language.

Flux is not a mechanical Rust translation, React clone, virtual DOM framework, HTML/CSS renderer, WinUI wrapper, or retained widget-object hierarchy.

## Goals

1. Idiomatic Go API.
2. Low-latency interaction.
3. GPU rendering.
4. Reconstructed transient element trees.
5. Persistent application/entity state.
6. High-quality text and IME.
7. Keyboard-first interaction and accessibility.
8. Cross-platform architecture.
9. Fluent initial visual language.
10. Testable renderer-independent core.

## Frame model

```text
persistent state -> View.Render -> transient Element tree
-> request layout -> compute layout -> prepaint
-> hitboxes/focus/dispatch/accessibility -> paint
-> renderer-independent Scene -> GPU -> present
```

Application state survives frames. Most Elements do not. No virtual DOM diff.

## Core

```go
type View interface { Render(*Context) Element }
```

Context schedules invalidation, focus, dispatch, and overlays. `Element` is transient/type-erased. `Entity[T]` stores persistent typed state through generational handles.

## Layout

Initial model: row/column, fixed/available/flexible sizing, min/max constraints, margin/padding/gap, start/center/end/stretch/space-between. No full CSS promise. Grid later.

## Frame arena

```text
begin frame -> allocate -> layout -> prepaint -> paint -> submit Scene -> reset
```

Persistent objects never retain reset-arena references.

## Scene

Renderer-independent primitives: Quad, Border, Shadow, Clip, GlyphRun, Image, Path. Controls never call GPU APIs directly.

## Renderer

```go
type renderer interface {
    Resize(Size) error
    Draw(*scene.Scene) error
    Close() error
}
```

Windows first; D3D11 candidate. Backend does not affect public control APIs.

## Text

```text
UTF-8 -> segmentation -> fallback -> shaping -> glyph runs
-> line layout -> glyph atlas -> Scene -> GPU
```

Text, font discovery/fallback, IME, clipboard, selection, caret, and accessibility text ranges are independent subsystems.

## Interaction and focus

Framework owns hover, pressed, focus, and disabled interaction state. Prepaint registers hitboxes. Keys preserve stable identity. Required: pointer/keyboard focus, Tab traversal, focus scopes, popup/menu focus, dialog trapping/restoration, focus visuals.

## Theme

Semantic resources: colors, typography, spacing, radii, strokes, elevation, control states. Initial target: Mica, layered cards, Acrylic-like transient surfaces, rounded controls, light/dark/high-contrast behavior, Fluent state visuals.

## Platform

Internal responsibilities: windows/event loop, scheduling, displays/DPI, keyboard/pointer/cursor, clipboard/IME, themes/backdrops, accessibility, file dialogs. Windows first; Wayland, X11, macOS later.

## Accessibility

Default controls expose role, name, description, state, value, actions, bounds, focus, and selection as applicable. GPU rendering must not remove semantics.

## Testing

- unit tests for entities, geometry, layout, dispatch, selection, encoding, placement
- deterministic Scene tests
- golden images across themes/states/DPI
- headless production-like frame lifecycle

## Performance

Low allocations, frame-local allocation, batching, glyph/image caches, list virtualization, efficient hit testing, minimal FFI chatter. Benchmark before optimizing.

## Errors

Expected failures return `error`. Panics only for programmer/internal invariant failures. Native errors are never silently ignored.
