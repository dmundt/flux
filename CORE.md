# Flux Core Runtime Specification v0.1

## Purpose

This document freezes the core runtime model required before implementation of `App`, `Context`, `Entity[T]`, `Element`, `View`, `Window`, and the frame lifecycle.

## Threading model

- One UI thread owns `App`, windows, entity mutation, frame construction, focus, overlays, and renderer submission.
- Public UI mutation must execute on the UI thread.
- Background goroutines return UI work through `Context.Dispatch`.
- Flux must detect invalid cross-thread mutation in debug/test configurations where practical.

## App

`App` owns process-level Flux UI state:

- entity arena
- windows
- globals/services required by Flux
- UI dispatch queue
- application lifecycle

Proposed API:

```go
type App struct { /* private */ }

type AppOptions struct {
    Theme Theme
}

func NewApp(AppOptions) *App
func (a *App) Run(root func(*Context) View) error
func (a *App) Quit()
```

Rules:

- `NewApp` does not start the platform event loop.
- `Run` binds the calling goroutine/thread as the Flux UI thread, initializes the platform, creates the initial application context, and runs until all required windows close or `Quit` is requested.
- `Run` returns platform/initialization failures as `error`.
- Only one active `Run` is supported per `App`.
- Re-entering `Run` is an error.

The precise root-window creation convenience may evolve during Phase 1, but lifecycle ownership above is fixed.

## View

```go
type View interface {
    Render(*Context) Element
}
```

A View is persistent application UI state capable of describing a transient Element tree.

Rules:

- `Render` executes on the UI thread.
- `Render` must not perform blocking I/O.
- `Render` may read/mutate its own transient bookkeeping only; semantic mutations that require another frame call `Invalidate`.
- A View is not itself a renderer object.

## Entity

```go
type Entity[T any] struct {
    // private slot + generation
}
```

Public operations are provided by `Context`:

```go
func NewEntity[T any](cx *Context, value T) Entity[T]
func ReadEntity[T any, R any](cx *Context, e Entity[T], fn func(*T) R) (R, error)
func UpdateEntity[T any](cx *Context, e Entity[T], fn func(*T)) error
func DeleteEntity[T any](cx *Context, e Entity[T]) error
```

Design requirements:

- Handles contain slot and generation internally.
- Reused slots increment generation.
- Stale handles return `ErrStaleEntity`.
- Deleted handles return `ErrStaleEntity` on later access.
- Entity access is UI-thread confined.
- `Entity[T]` is cheap to copy.
- Entity values are not exposed as raw persistent pointers outside an access callback.
- Entity allocation must not require reflection on rendering hot paths.

Errors:

```go
var ErrStaleEntity = errors.New("flux: stale entity")
var ErrWrongThread = errors.New("flux: UI operation on wrong thread")
```

Implementation may refine error types while preserving `errors.Is` behavior.

## Context

`Context` is a short-lived capability passed during UI operations.

```go
type Context struct { /* private */ }

func (cx *Context) Invalidate()
func (cx *Context) Focus(Key)
func (cx *Context) Blur()
func (cx *Context) Dispatch(func())
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

Rules:

- Do not store `*Context` in persistent application state.
- `Dispatch` may be called from background goroutines and schedules the callback on the UI thread.
- Other Context methods require the UI thread unless explicitly documented otherwise.
- Multiple invalidations before a scheduled frame coalesce.

## Element

`Element` is the public type-erased representation of a transient UI element.

```go
type Element struct {
    impl elementImpl
}
```

`elementImpl` is unexported and defines Flux's internal lifecycle. Public controls and primitive constructors produce `Element` values.

This resolves the component conversion rule:

- functions such as `Text`, `Row`, `Column`, `Spacer` return `Element` directly;
- configurable component structs expose an `Element() Element` method;
- `Render` returns an `Element`.

Example:

```go
func (b Button) Element() Element
func (c Checkbox) Element() Element
func (s Switch) Element() Element
```

Nested composition therefore uses explicit conversion where needed:

```go
return Column(
    Text("Settings"),
    Button{Text: "Save", OnClick: save}.Element(),
)
```

A future convenience conversion mechanism must not require method chaining or weaken Go type clarity.

## Internal element lifecycle

Every drawable internal element follows:

```text
Start
  -> RequestLayout
  -> LayoutComputed
  -> Prepaint
  -> Painted
```

Invalid phase order is a programmer/internal error.

Internal contract conceptually provides:

```go
type elementImpl interface {
    requestLayout(*frameContext) layoutID
    prepaint(*frameContext)
    paint(*frameContext)
}
```

The concrete interface remains internal.

## Frame ownership

A `Frame` belongs to one Window and one render pass.

It owns:

- transient element arena
- computed layout
- hit-test/dispatch tree
- accessibility staging tree
- scene builder
- temporary keyed element state

A frame is never reused after completion. Persistent window state may copy only explicitly persistent data from a completed frame.

## Invalidation

`Context.Invalidate` marks the current owning view/window dirty.

Rules:

- invalidation is idempotent until the next scheduled frame;
- multiple invalidations coalesce;
- invalidation does not render synchronously;
- callbacks may safely invalidate during event dispatch;
- a frame requested during an active frame is scheduled after the current frame.

## Window relationship

`App` owns Window objects. Each Window owns:

- platform window handle
- root View
- current/next frame state
- focus state
- overlay stack
- theme resolution
- renderer

Closing a Window releases its platform and renderer resources. The App may quit automatically when its last top-level window closes; this behavior must be configurable before v1 if multi-window/server-style use cases require otherwise.

## Shutdown

Shutdown order:

1. stop scheduling new frames;
2. cancel/close window-owned platform integrations;
3. release overlays and focus state;
4. close renderers;
5. destroy windows;
6. release App-owned entities/resources;
7. return from `Run`.

Background work remains application-owned and should use standard cancellation where lifetime matters.

## Required Phase 1 tests

- entity create/read/update/delete
- stale generation rejection
- slot reuse increments generation
- copied Entity handles behave consistently
- wrong-thread mutation detection where enabled
- invalidation coalescing
- Dispatch executes on UI thread
- invalid frame phase transition fails deterministically
- frame-owned data cannot escape through public APIs
