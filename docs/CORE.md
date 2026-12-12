# Flux Core Runtime Specification v0.1

## Purpose

This document freezes the core runtime model required before implementation of `App`, `Context`, `Entity[T]`, `Element`, `View`, `Window`, and the frame lifecycle.

## Threading model

- One UI thread owns `App`, windows, entity mutation, frame construction, focus, overlays, and renderer submission.
- Public UI mutation must execute on the UI thread.
- Background goroutines return UI work through `Context.Dispatch`.
- Flux should detect invalid cross-thread mutation in debug/test configurations where practical.

## App

`App` owns process-level Flux UI state: entity arena, windows, Flux services, UI dispatch queue, and lifecycle.

```go
type App struct { /* private */ }

type AppOptions struct { Theme Theme }

func NewApp(AppOptions) *App
func (a *App) Run(root func(*Context) View) error
func (a *App) Quit()
```

- `NewApp` does not start the event loop.
- `Run` binds the calling thread as UI thread, initializes the platform, and runs until required windows close or `Quit` is requested.
- Only one active `Run` per App. Re-entry is an error.

## View

```go
type View interface { Render(*Context) Element }
```

`Render` executes on the UI thread, must not block on I/O, and reconstructs transient Elements from persistent state.

## Entity

```go
type Entity[T any] struct { /* private slot + generation */ }

func NewEntity[T any](cx *Context, value T) Entity[T]
func ReadEntity[T any, R any](cx *Context, e Entity[T], fn func(*T) R) (R, error)
func UpdateEntity[T any](cx *Context, e Entity[T], fn func(*T)) error
func DeleteEntity[T any](cx *Context, e Entity[T]) error
```

- Handles contain slot and generation.
- Reused slots increment generation.
- Deleted/stale access returns `ErrStaleEntity`.
- Access is UI-thread confined.
- Handles are cheap to copy.
- Values do not escape access callbacks as persistent raw pointers.
- No reflection on render hot paths.

```go
var ErrStaleEntity = errors.New("flux: stale entity")
var ErrWrongThread = errors.New("flux: UI operation on wrong thread")
```

## Context

```go
type Context struct { /* private */ }

func (cx *Context) Invalidate()
func (cx *Context) Focus(Key)
func (cx *Context) Blur()
func (cx *Context) Dispatch(func())
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

- Do not persist `*Context`.
- `Dispatch` may be called from background goroutines.
- Other methods require UI thread unless explicitly documented.
- Invalidations coalesce.

## Element

`Element` is a public type-erased transient value:

```go
type Element struct { impl elementImpl }
```

Primitive functions return Element. Configurable components expose `Element() Element`.

```go
func (b Button) Element() Element
func (c Checkbox) Element() Element
func (s Switch) Element() Element
```

```go
return Column(
    Text("Settings"),
    Button{Text: "Save", OnClick: save}.Element(),
)
```

Internal lifecycle:

```text
Start -> RequestLayout -> LayoutComputed -> Prepaint -> Painted
```

Invalid phase order is an internal/programmer error.

## Frame ownership

A Frame belongs to one Window/render pass and owns transient element arena, layout, hit-test/dispatch tree, accessibility staging, scene builder, and keyed temporary state. Persistent objects cannot retain frame-arena references.

## Invalidation

Invalidation is idempotent until the next scheduled frame, does not render synchronously, and requests made during a frame schedule a subsequent frame.

## Window

App owns Windows. Each Window owns platform handle, root View, frame state, focus, overlays, theme resolution, and renderer. Closing releases platform and renderer resources.

## Shutdown order

1. Stop scheduling frames.
2. Close platform integrations.
3. Release overlays/focus.
4. Close renderers.
5. Destroy windows.
6. Release App entities/resources.
7. Return from `Run`.

## Required tests

- entity create/read/update/delete
- stale generation rejection
- slot reuse increments generation
- wrong-thread detection
- invalidation coalescing
- Dispatch executes on UI thread
- invalid phase transitions fail deterministically
- frame-owned data cannot escape public APIs
