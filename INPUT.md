# Flux Input, Focus, and Action Specification v0.1

## Layers

```text
platform event
    -> normalized input event
    -> hit testing / focus
    -> key binding
    -> semantic action
    -> dispatch tree
    -> control/application callback
```

## Pointer

```go
type PointerButton uint8

type PointerEvent struct {
    Position  Point
    Button    PointerButton
    Modifiers Modifiers
}
```

Raw pointer handlers belong to low-level interaction APIs, not semantic Button callbacks.

## Keyboard

```go
type KeyEvent struct {
    Key       KeyCode
    Modifiers Modifiers
    Repeat    bool
}

type Modifiers struct {
    Shift bool
    Ctrl  bool
    Alt   bool
    Meta  bool
}
```

Platform key events must normalize physical/platform details while preserving enough information for text input and shortcut dispatch.

## Key bindings

```go
type KeyBinding string
```

The string form such as `"Ctrl+S"` is acceptable for v0 configuration and display. Parsing is centralized and validated. Internal normalized representation must not repeatedly parse strings during hot-path dispatch.

## Semantic actions

Keyboard shortcuts resolve to semantic actions before application handling where applicable.

Examples:

```text
Copy
Paste
Cut
SelectAll
Undo
Redo
Submit
Cancel
Activate
```

Application-specific actions may be registered later. Do not expose a global stringly typed action bus during Phase 1.

## Hit testing

Prepaint registers hitboxes in paint/z order with clipping information.

Rules:

- topmost eligible hitbox wins pointer targeting;
- clipped regions are not hittable;
- disabled controls do not activate;
- pointer capture is supported for drag interactions such as Slider;
- popup overlays hit test before underlying normal content.

## Click semantics

A semantic click activates when:

1. pointer-down begins on the enabled control;
2. control records pressed state/capture as appropriate;
3. pointer-up occurs while activation criteria remain satisfied.

Keyboard activation follows accessibility/desktop conventions for the control.

## Focus

Focus belongs to a Window.

```go
func (cx *Context) Focus(Key)
func (cx *Context) Blur()
```

A focusable element may expose `Key`. Flux tracks focus identity independently from transient Element addresses.

## Focus traversal

- Tab advances in document/focus order.
- Shift+Tab reverses.
- Disabled/hidden/non-focusable controls are skipped.
- Overlays create focus scopes.
- Dialogs trap focus until dismissed.
- Closing overlays restores the prior valid focus target when possible.

## Hover and pressed state

These are Window-managed ephemeral states keyed to the current interaction tree. They are not application model fields.

## Dispatch tree

Prepaint constructs a hierarchical dispatch tree mirroring relevant interaction relationships. Events/actions travel through the active path. Exact capture/bubble public hooks are deferred until a concrete need exists.

## IME boundary

Text composition is routed to the focused text input subsystem, not through ordinary shortcut callbacks. Key dispatch must not consume events required by active IME composition.

## Menus

Menus support:

- Up/Down navigation
- Left/Right submenu navigation where appropriate
- Enter/Space activation as appropriate
- Escape dismissal/back navigation
- shortcut display through `KeyBinding`
- focus restoration after dismissal

Mnemonic/Alt-letter behavior is deferred until Windows menu behavior is implemented and tested.

## Required tests

- hitbox z-order
- clipping
- disabled activation prevention
- press/release click semantics
- pointer capture
- Tab/Shift+Tab order
- focus restoration
- dialog focus trap
- popup priority
- key binding parser
- IME events bypass normal shortcut activation where required
