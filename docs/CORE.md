# Flux Core Runtime Specification v0.1

## Threading model

One UI thread owns App, windows, entity mutation, frames, focus, overlays, and renderer submission. Background goroutines return UI work through `Context.Dispatch`. Invalid cross-thread mutation should be detected in debug/test builds where practical.

## App

```go
type App struct { /* private */ }
type AppOptions struct { Theme Theme }
func NewApp(AppOptions) *App
func (a *App) Run(root func(*Context) View) error
func (a *App) Quit()
```

`Run` binds the UI thread, initializes the platform, and runs until required windows close or Quit is requested. Only one active Run is supported.

## View

```go
type View interface { Render(*Context) Element }
```

Render runs on the UI thread and must not perform blocking I/O.

## Entity

```go
type Entity[T any] struct { /* private slot + generation */ }
func NewEntity[T any](cx *Context, value T) Entity[T]
func ReadEntity[T any, R any](cx *Context, e Entity[T], fn func(*T) R) (R, error)
func UpdateEntity[T any](cx *Context, e Entity[T], fn func(*T)) error
func DeleteEntity[T any](cx *Context, e Entity[T]) error
var ErrStaleEntity = errors.New("flux: stale entity")
var ErrWrongThread = errors.New("flux: UI operation on wrong thread")
```

Handles are cheap-to-copy generational values. Reused slots increment generation. State pointers do not escape access callbacks.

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

Do not persist `*Context`. Dispatch is goroutine-safe; other operations require the UI thread unless documented. Invalidation coalesces.

## Element

```go
type Element struct { impl elementImpl }
```

Primitive functions return Element. Configurable components expose `Element() Element`. Render returns Element.

```go
return Column(Text("Settings"), Button{Text: "Save", OnClick: save}.Element())
```

Internal lifecycle: Start -> RequestLayout -> LayoutComputed -> Prepaint -> Painted. Invalid order is an internal error.

## Frame ownership

A frame belongs to one Window/render pass and owns transient element arena, layout, dispatch tree, accessibility staging, scene builder, and temporary keyed state. Persistent objects cannot retain frame-arena references.

## Window and shutdown

App owns Windows. Each Window owns platform handle, root View, frame state, focus, overlays, theme resolution, and renderer. Shutdown stops frames, closes platform integrations, releases overlays/focus, closes renderers/windows, releases App resources, and returns from Run.

## Required tests

- entity create/read/update/delete
- stale generation rejection and slot reuse
- copied handles
- wrong-thread detection
- invalidation coalescing
- Dispatch on UI thread
- frame phase validation
- frame data cannot escape public APIs
