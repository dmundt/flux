# Flux Dialog Specification v0.1

Dialogs are Window-owned overlays, not normal layout siblings.

```go
type Dialog struct { Title string; Content Element; Primary, Secondary, Cancel DialogAction }
type DialogAction struct { Text string; Kind ButtonKind; Disabled bool; Do func() error }
```

Do returns error to permit validation failure without dismissal.

```go
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

## Ownership

One active modal Dialog per Window in v0. Nested modal ShowDialog is diagnosed rather than silently stacked. Content belongs to active overlay frames.

## Focus

Open remembers prior focus, creates modal scope, focuses enabled Primary or first eligible control, and traps focus. Close removes scope and restores prior valid focus.

## Actions

Disabled does nothing. Nil Do succeeds. Nil result auto-closes. Error keeps open. Cancel with nil Do closes. Application may display errors and invalidate.

## Escape

Escape activates enabled Cancel. Without Cancel, Escape dismisses unless a future explicit non-dismissible policy is added.

## Async

Use goroutines and Dispatch, not Future/Promise. `ErrKeepDialogOpen` signals that asynchronous completion owns closing.

```go
var ErrKeepDialogOpen = errors.New("flux: keep dialog open")
```

## Lifetime

Window close tears down dialog. Creator View disappearance does not automatically close it because ownership is Window-level.

## Layout/accessibility

Content uses normal Elements in a constrained theme surface; oversized content scrolls. Dialog exposes modal semantics and underlying content is inert.

## Tests

Modal scope, initial focus, focus trap, success/error dismissal, Cancel, Escape, restoration, nested attempt, window teardown, creator View disappearance.
