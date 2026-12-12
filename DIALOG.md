# Flux Dialog Specification v0.1

## Principle

Dialogs are Window-owned overlays. They are not inserted as normal layout siblings.

## Public model

```go
type Dialog struct {
    Title     string
    Content   Element
    Primary   DialogAction
    Secondary DialogAction
    Cancel    DialogAction
}

type DialogAction struct {
    Text     string
    Kind     ButtonKind
    Disabled bool
    Do       func() error
}
```

`Do` returns `error` to allow synchronous validation/failure without forcing dismissal.

Context operations:

```go
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

## Ownership

- Each Window owns an overlay stack.
- v0 permits one active modal Dialog per Window.
- Calling `ShowDialog` while another modal Dialog is active replaces the previous dialog only if explicitly implemented; default behavior is to reject/diagnose nested modal ShowDialog rather than silently stack dialogs.
- Dialog Content belongs to the active overlay frame and is reconstructed as needed.

## Focus

On open:

1. remember prior focused Key;
2. create modal focus scope;
3. focus Primary action if enabled, otherwise first eligible dialog control/action;
4. prevent focus traversal into underlying window content.

On close:

1. remove modal scope;
2. restore prior focus when the target still exists;
3. otherwise use normal window focus resolution.

## Action dismissal

When activated:

- disabled action does nothing;
- nil `Do` counts as success;
- if `Do` returns nil, Flux closes the dialog automatically;
- if `Do` returns an error, dialog remains open;
- application may expose the error in its Content state and call `Invalidate`;
- `Cancel` with nil Do closes immediately.

Applications needing custom close timing may call `CloseDialog` themselves and return nil.

## Escape and close

- Escape activates Cancel when Cancel is present and enabled.
- Without Cancel, Escape dismisses the dialog unless the dialog is later extended with an explicit non-dismissible policy.
- Window close behavior remains a Window lifecycle concern; active dialogs do not prevent window close by default.

## Async actions

Flux does not introduce Promise/Future APIs.

Pattern:

```go
Do: func() error {
    go func() {
        err := save()
        cx.Dispatch(func() {
            if err != nil {
                model.Err = err
                cx.Invalidate()
                return
            }
            cx.CloseDialog()
        })
    }()
    return ErrKeepDialogOpen
}
```

Reserved sentinel:

```go
var ErrKeepDialogOpen = errors.New("flux: keep dialog open")
```

`ErrKeepDialogOpen` is control flow, not presented as a validation error. A later task may refine this API if async dialog actions prove awkward, but must not introduce a custom Future abstraction without a decision update.

## View lifetime

If the owning Window closes, the Dialog closes. If a View that created a Dialog stops rendering but the Window remains, the Dialog remains until closed because ownership is the Window, not the creating View. Applications should close obsolete dialogs explicitly when their domain state changes.

## Layout

Dialog Content uses normal Flux Elements inside a theme-defined dialog surface. Dialog width/height are constrained by Window available space. Oversized content becomes scrollable according to the dialog container policy rather than escaping screen bounds.

## Accessibility

Dialog exposes modal dialog role, title/name, action roles, focus scope, and underlying content as inaccessible/inert while modal.

## Required tests

- opening creates modal scope
- initial focus selection
- Tab cannot escape dialog
- success action auto-dismisses
- error keeps dialog open
- nil Cancel closes
- Escape behavior
- focus restoration
- nested modal attempt diagnosed
- window close tears down dialog
- owner View disappearance does not invalidate active dialog state
