# Flux Design Specification v0.1

## Definition

Flux is a GPU-accelerated desktop UI framework for Go.

Architectural references:

- Zed GPUI
- native desktop UI frameworks
- Windows 11 Fluent visual language

Flux is not a mechanical Rust translation, React clone, virtual DOM framework, HTML/CSS renderer, WinUI wrapper, or retained widget-object hierarchy.

## Goals

1. Idiomatic Go API.
2. Low-latency interaction.
3. GPU rendering.
4. Reconstructed transient element trees.
5. Persistent application and entity state.
6. High-quality text and IME support.
7. Keyboard-first interaction and accessibility.
8. Cross-platform architecture.
9. Fluent appearance as the initial visual language.
10. Testable renderer-independent core.

## Frame model

```text
persistent application state
        -> View.Render
        -> transient Element tree
        -> request layout
        -> compute layout
        -> prepaint
        -> hitboxes/focus/dispatch/accessibility
        -> paint
        -> renderer-independent Scene
        -> GPU renderer
        -> present
```

Application state survives frames. Most elements do not. No virtual DOM diff is required.

## Core abstractions

```go
type View interface {
    Render(*Context) Element
}
```

`Context` schedules invalidation, focus, UI-thread dispatch, and window-managed overlays. `Element` is a transient frame value whose concrete implementation remains framework-controlled initially. `Entity[T]` stores persistent typed state through generational handles and rejects stale references.

## Layout

Initial supported model:

- row and column
- fixed and available sizing
- min/max constraints
- margin, padding, gap
- start, center, end, stretch, space-between

Flux does not target full CSS compatibility. Grid follows later.

## Frame arena

Transient frame data may use arena allocation:

```text
begin frame -> allocate elements -> layout -> prepaint -> paint -> submit scene -> reset arena
```

Persistent objects must never retain references into a reset frame arena.

## Scene

The Scene is renderer-independent. Initial primitives:

- Quad
- Border
- Shadow
- Clip
- GlyphRun
- Image
- Path

Controls never call D3D11, Vulkan, Metal, or wgpu directly.

## Renderer

Internal renderer contract:

```go
type renderer interface {
    Resize(Size) error
    Draw(*scene.Scene) error
    Close() error
}
```

Windows is the first platform. The initial renderer may use D3D11. Backend selection must not affect public control APIs.

## Text

Pipeline:

```text
UTF-8 -> segmentation -> font selection/fallback -> shaping -> glyph runs -> line layout -> glyph atlas -> Scene -> GPU
```

Text, font discovery, fallback, IME, clipboard, selection, caret, and accessibility text ranges are independent subsystems.

## Interaction

Framework-managed ephemeral states:

- hovered
- pressed
- focused
- disabled

Hit testing uses bounds registered during prepaint. Stable `Key` values preserve identity where required. Semantic commands are separated from raw keyboard events.

## Focus

Required behavior:

- pointer and keyboard focus
- tab navigation
- focus scopes
- popup/menu focus
- dialog focus trapping
- focus restoration
- focus visuals

## Theme

Theme resources are semantic, not renderer-specific:

- colors
- typography
- spacing
- radii
- strokes
- elevation
- control states

Initial visual target:

- Mica window backdrop
- layered cards/surfaces
- Acrylic-like transient surfaces
- rounded controls
- light/dark modes
- Fluent focus, hover, pressed, and disabled states

## Platform

Internal platform responsibilities:

- native windows and event loop
- frame scheduling
- displays and DPI
- keyboard, pointer, cursor
- clipboard and IME
- theme and backdrop integration
- accessibility
- file dialogs

Initial platform: Windows. Later: Wayland, X11, macOS.

## Accessibility

Accessibility is part of component architecture. Default controls expose roles, names, descriptions, states, values, actions, bounds, focus, and selection as applicable.

## Testing

1. Unit tests for entities, geometry, layout, dispatch, selection, encoding, and placement.
2. Scene tests for deterministic renderer-independent commands.
3. Golden-image tests for themes, states, and DPI.
4. Headless mode must exercise the production frame lifecycle wherever possible.

## Performance

- low frame allocations
- frame-local allocation
- batched scene commands
- cached glyphs/images
- virtualized large lists
- efficient hit testing
- minimal native-boundary chatter
- benchmark before optimization

## Error policy

Expected failures return `error`. Panics are reserved for programmer errors and violated internal invariants. Native errors must not be silently ignored.
