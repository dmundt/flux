# Flux Design Specification v0.1

## Definition

Flux is a GPU-accelerated desktop UI framework for Go, inspired by Zed GPUI, native desktop UI frameworks, and Windows 11 Fluent design. It is not a mechanical Rust translation, React clone, virtual DOM framework, HTML/CSS renderer, WinUI wrapper, or retained widget hierarchy.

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
persistent state -> View.Render -> transient Elements -> layout -> prepaint -> hit/focus/accessibility -> paint -> Scene -> renderer -> present
```

No virtual DOM diff is required.

## Layout and frame arena

Initial layout supports row/column, fixed/available sizing, constraints, margin/padding/gap, alignment, and justification. Full CSS is not a goal. Transient frame allocations may use an arena reset after scene submission; persistent objects never retain arena references.

## Scene and renderer

Scene is renderer-independent and contains Quad, Border, Shadow, Clip, GlyphRun, Image, and Path primitives. Controls never call GPU APIs directly.

```go
type renderer interface { Resize(Size) error; Draw(*scene.Scene) error; Close() error }
```

Windows is first; D3D11 is the initial candidate.

## Text

```text
UTF-8 -> segmentation -> font fallback -> shaping -> glyph runs -> line layout -> atlas -> Scene -> GPU
```

## Interaction and focus

Window-managed ephemeral states: hovered, pressed, focused, disabled. Prepaint registers hitboxes. Keys preserve stable identity. Focus supports pointer, keyboard, traversal, scopes, menus, dialogs, restoration, and visuals.

## Theme

Semantic resources cover colors, typography, spacing, radii, strokes, elevation, and control states. Initial visual target includes Mica, layered surfaces, Acrylic-like transient surfaces, rounded controls, light/dark modes, and Fluent interaction states.

## Platform

Internal platform layer owns windows/event loop, frame scheduling, DPI, input, cursor, clipboard, IME, theme/backdrop, accessibility, and file dialogs. Windows first; Wayland, X11, and macOS later.

## Accessibility

Default controls expose roles, names, descriptions, states, values, actions, bounds, focus, and selection.

## Testing

Unit tests, deterministic Scene tests, and PNG golden tests are required. Headless mode must exercise production layout/prepaint/Scene logic. See `TESTING.md`.

## Performance and errors

Design for low allocations, frame-local allocation, batching, caching, virtualization, efficient hit testing, and minimal native-boundary chatter. Expected failures return error; panics are reserved for programmer/internal invariants.
