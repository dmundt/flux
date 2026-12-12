# Flux Core Runtime Specification v0.1

## Purpose

This document freezes the core runtime model required before implementation of `App`, `Context`, `Entity[T]`, `Element`, `View`, `Window`, and the frame lifecycle.

## Threading model

- One UI thread owns App, windows, entity mutation, frame construction, focus, overlays, and renderer submission.
- Public UI mutation executes on the UI thread.
- Background goroutines return UI work through `Context.Dispatch`.
- Debug/test builds should detect invalid cross-thread mutation where practical.

## App

```go
type App struct { /* private */ }
type AppOptions struct { Theme Theme }
func NewApp(AppOptions) *App
func (a *App) Run(root func(*Context) View) error
func (a *App) Quit()
```

`NewApp` does not start the event loop. `Run` binds the UI thread, initializes the platform, and runs until required windows close or Quit is requested. One active Run is supported per App.

## View

```go
type View interface { Render(*Context) Element }
```

Render executes on the UI thread, must not block on I/O, and reconstructs transient UI from persistent state.

## Entity

```go
type Entity[T any] struct { /* private slot + generation */ }
func NewEntity[T any](cx *Context, value T) Entity[T]
func ReadEntity[T any, R any](cx *Context, e Entity[T], fn func(*T) R) (R, error)
func UpdateEntity[T any](cx *Context, e Entity[T], fn func(*T)) error
func DeleteEntity[T any](cx *Context, e Entity[T]) error
```

Handles are cheap to copy, slot reuse increments generation, stale access returns `ErrStaleEntity`, access is UI-thread confined, and raw persistent pointers do not escape callbacks.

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

Do not store `*Context`. Dispatch may be called from background goroutines; other methods require the UI thread unless documented. Invalidations coalesce.

## Element

```go
type Element struct { impl elementImpl }
```

Element is public, type-erased, transient. Primitive functions return Element. Configurable components expose `Element() Element`.

```go
return Column(Text("Settings"), Button{Text: "Save", OnClick: save}.Element())
```

## Internal lifecycle

```text
Start -> RequestLayout -> LayoutComputed -> Prepaint -> Painted
```

Invalid order is an internal/programmer error.

## Frame ownership

A frame belongs to one Window/render pass and owns transient element allocation, layout, hit-test/dispatch tree, accessibility staging, scene builder, and temporary keyed state. Persistent state may copy only explicitly persistent data from a completed frame.

## Invalidation

Invalidation is idempotent until the next frame, asynchronous, coalesced, and safe during event dispatch. Invalidation during an active frame schedules a later frame.

## Window

App owns Windows. Each Window owns platform handle, root View, frame state, focus, overlays, theme resolution, and renderer.

## Shutdown

1. stop new frames;
2. close platform integrations;
3. release overlays/focus;
4. close renderers;
5. destroy windows;
6. release App resources;
7. return from Run.

## Required tests

- entity create/read/update/delete
- stale generation rejection
- slot reuse
- copied handles
- wrong-thread detection
- invalidation coalescing
- Dispatch on UI thread
- invalid phase transitions
- frame-owned data cannot escape public APIs
