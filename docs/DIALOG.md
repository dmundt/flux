# Flux Dialog Specification v0.1

Dialogs are Window-owned overlays, not normal layout siblings.

## Public model

```go
type Dialog struct { Title string; Content Element; Primary, Secondary, Cancel DialogAction }
type DialogAction struct { Text string; Kind ButtonKind; Disabled bool; Do func() error }
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

`Do` returns error for synchronous validation/failure without forced dismissal.

## Ownership and focus

Each Window owns one active modal Dialog in v0. Nested modal ShowDialog is diagnosed rather than silently stacked. Opening remembers prior focus, creates a modal scope, focuses the primary or first eligible control, and traps traversal. Closing restores prior valid focus.

## Action dismissal

Disabled actions do nothing. Nil Do succeeds. Nil result closes automatically. Error keeps the dialog open. Cancel with nil Do closes immediately. Applications may expose validation errors in Content state.

## Escape and async

Escape activates enabled Cancel; without Cancel it dismisses by default. Async work uses goroutines and Dispatch. `ErrKeepDialogOpen` may indicate that completion will close later without presenting an error.

```go
var ErrKeepDialogOpen = errors.New("flux: keep dialog open")
```

## Lifetime, layout, accessibility

Window close tears down dialogs. A creating View disappearing does not close a Window-owned dialog. Content uses normal Elements, constrained to available space; oversized content scrolls. Dialog exposes modal semantics and makes underlying content inert.

## Required tests

Modal scope, initial focus, focus trap/restoration, success auto-dismiss, error retention, Cancel/Escape, nested-modal diagnosis, window close, and owner-View disappearance.
