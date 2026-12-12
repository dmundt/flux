# Flux Design Specification v0.1

## Definition

Flux is a GPU-accelerated desktop UI framework for Go, inspired by Zed GPUI, native desktop UI frameworks, and Windows 11 Fluent design.

Flux is not a mechanical Rust translation, React clone, virtual DOM framework, HTML/CSS renderer, WinUI wrapper, or retained widget hierarchy.

## Goals

1. Idiomatic Go API.
2. Low-latency interaction.
3. GPU rendering.
4. Reconstructed transient element trees.
5. Persistent application/entity state.
6. High-quality text/IME.
7. Keyboard-first interaction/accessibility.
8. Cross-platform architecture.
9. Fluent initial visual language.
10. Testable renderer-independent core.

## Frame model

```text
persistent state -> View.Render -> transient Elements -> layout -> prepaint -> interaction/accessibility -> paint -> Scene -> GPU -> present
```

Application state survives frames. Most elements do not. No virtual DOM diff.

## Layout

Row/column first; fixed/available sizing, constraints, margin/padding/gap, alignment/justification. No full CSS compatibility promise. Grid later.

## Frame arena

```text
begin -> allocate -> layout -> prepaint -> paint -> submit Scene -> reset
```

Persistent objects never retain references into reset frame storage.

## Scene

Renderer-independent primitives: Quad, Border, Shadow, Clip, GlyphRun, Image, Path. Controls never call GPU backend APIs.

## Renderer

```go
type renderer interface { Resize(Size) error; Draw(*scene.Scene) error; Close() error }
```

Windows first; D3D11 candidate. Backend does not affect public controls.

## Text

```text
UTF-8 -> segmentation -> fallback -> shaping -> glyph runs -> line layout -> atlas -> Scene -> GPU
```

## Interaction/focus

Framework-managed hover, pressed, focused, disabled. Hit testing uses prepaint bounds. Focus supports pointer, keyboard, traversal, scopes, dialogs, popups, restoration, and focus visuals.

## Theme

Semantic colors, typography, spacing, radius, stroke, elevation, control states. Initial visual target: Mica base, layered surfaces, Acrylic-like transient surfaces, rounded controls, light/dark, focus/hover/pressed/disabled.

## Platform

Internal platform owns windows/event loop, frames, displays/DPI, input/cursor, clipboard/IME, themes/backdrops, accessibility, file dialogs. Windows first; Wayland, X11, macOS later.

## Accessibility

Default controls expose roles, names, descriptions, states, values, actions, bounds, focus, and selection.

## Testing

Unit tests, deterministic Scene tests, PNG golden tests, and headless production-frame execution. See TESTING.md.

## Performance

Low allocations, frame-local allocation, batching, caching, virtualization, efficient hit testing, minimal native-boundary chatter. Benchmark before optimizing.

## Errors

Expected failures return error. Panic is for programmer/internal invariants. Native errors are not silently ignored.
