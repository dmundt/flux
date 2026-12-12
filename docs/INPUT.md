# Flux Input, Focus, and Action Specification v0.1

```text
platform event -> normalized event -> hit testing/focus -> key binding -> semantic action -> dispatch tree -> callback
```

## Pointer/keyboard

```go
type PointerEvent struct { Position Point; Button PointerButton; Modifiers Modifiers }
type KeyEvent struct { Key KeyCode; Modifiers Modifiers; Repeat bool }
type Modifiers struct { Shift, Ctrl, Alt, Meta bool }
type KeyBinding string
```

String KeyBinding is accepted in v0, parsed/validated centrally, normalized internally.

## Actions

Semantic actions include Copy, Paste, Cut, SelectAll, Undo, Redo, Submit, Cancel, Activate. Do not expose a global stringly typed bus in Phase 1.

## Hit testing

Prepaint registers z-ordered/clipped hitboxes. Topmost eligible wins; disabled controls do not activate; pointer capture supports drags; overlays precede underlying content.

## Click

Pointer down starts on enabled control; pressed/capture recorded; pointer up activates only when criteria remain satisfied. Keyboard activation follows desktop/accessibility conventions.

## Focus

Focus is Window-owned. Tab/Shift+Tab traverse eligible controls. Overlays create scopes; dialogs trap focus; closing overlays restores prior valid target.

Hover/pressed are Window-managed ephemeral states, not application fields.

## Dispatch

Prepaint constructs hierarchical dispatch tree. Exact public capture/bubble hooks are deferred.

## IME

Composition routes to focused text input and must not be consumed by ordinary shortcut dispatch.

## Menus

Arrow navigation, Enter/Space activation, Escape dismissal/back, shortcut display, focus restoration. Mnemonics deferred.

## Tests

Z-order, clipping, disabled controls, click semantics, pointer capture, traversal, restoration, dialog trap, popup priority, key parser, IME bypass.
