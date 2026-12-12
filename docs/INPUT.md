# Flux Input, Focus, and Action Specification v0.1

```text
platform event -> normalized event -> hit/focus -> key binding -> semantic action -> dispatch tree -> callback
```

## Events

```go
type PointerButton uint8
type PointerEvent struct { Position Point; Button PointerButton; Modifiers Modifiers }
type KeyEvent struct { Key KeyCode; Modifiers Modifiers; Repeat bool }
type Modifiers struct { Shift, Ctrl, Alt, Meta bool }
type KeyBinding string
```

Raw pointer handlers belong to low-level interaction, not semantic Button callbacks. Key-binding strings are parsed once into an internal normalized form.

## Actions and hit testing

Standard semantic actions include Copy, Paste, Cut, SelectAll, Undo, Redo, Submit, Cancel, and Activate. Do not expose a global stringly typed action bus in Phase 1.

Prepaint registers clipped hitboxes in z order. Topmost eligible hitbox wins. Disabled controls do not activate. Pointer capture supports drag interactions. Overlays hit before underlying content.

A click begins on enabled pointer-down and activates on qualifying pointer-up. Keyboard activation follows desktop/accessibility conventions.

## Focus

Focus belongs to a Window. Tab/Shift+Tab traverses eligible controls. Overlays create scopes; dialogs trap focus; closing overlays restores prior valid focus. Hover/pressed are Window-managed ephemeral keyed states.

## Dispatch and IME

Prepaint constructs a hierarchical dispatch tree. Exact public capture/bubble hooks are deferred. IME composition routes to focused text input and must not be consumed as ordinary shortcuts.

## Menus

Support arrow navigation, Enter/Space activation, Escape dismissal/back navigation, shortcut display, and focus restoration. Mnemonics are deferred.

## Required tests

Hit z-order/clipping, disabled activation, click semantics, pointer capture, focus traversal/restoration/trap, popup priority, key parser, and IME bypass.
