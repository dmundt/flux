# Flux Design Decisions

## D001: Go implementation

Flux is implemented primarily in Go. Native libraries and platform backends may be used where required.

## D002: Semantic GPUI port

Flux preserves useful GPUI architecture, lifecycle, invariants, and behavior. It does not mechanically translate Rust syntax or APIs.

## D003: No fluent builders

Rejected:

```go
flux.Button("save").Text("Save").OnClick(save)
```

Accepted:

```go
flux.Button{Text: "Save", OnClick: save}
```

## D004: No Props types

Rejected: `ButtonProps`, `CheckboxProps`, `TextInputProps`.

Controls are ordinary Go struct values.

## D005: Functions for simple primitives

Accepted:

```go
flux.Text("Hello")
flux.Row(...)
flux.Column(...)
flux.Spacer()
```

Configurable controls use structs.

## D006: One public package initially

Public package: `flux`.

Internal implementation:

```text
internal/arena
internal/layout
internal/scene
internal/render
internal/text
internal/platform
```

Do not create public `ui`, `fluent`, `renderer`, or `platform` packages without a later decision.

## D007: Controlled semantic values

Application state owns checkbox, switch, radio, slider, selection, and similar semantic values. Flux owns ephemeral interaction state. Persistent interaction state exists only where needed, such as `TextState` and `ScrollState`.

## D008: Optional Key

`Key` is stable render/interaction identity. It is not a universal object ID and is not required for every control.

## D009: Typed radio APIs

`RadioGroup[T]` and `RadioMenu[T]` require `T comparable`. Group-level `OnChange(T)` owns selection semantics. String group IDs and per-item callbacks are rejected.

## D010: Dialogs are window-managed

Use `cx.ShowDialog` and `cx.CloseDialog`. Dialogs are not ordinary inline layout elements.

## D011: Menus are declarative

Menus use `Menu`, `Item`, `Submenu`, `Separator`, `RadioMenu[T]`, and `RadioItem[T]`.

## D012: Normal Go concurrency

Use goroutines, channels, and standard `context.Context`. Custom Promise/Future abstractions are rejected until proven necessary. UI mutations return through `cx.Dispatch`.

## D013: Fluent is appearance, not architecture

The initial visual language resembles modern Windows 11/WinUI. Renderer and component semantics remain independent.

## D014: No virtual DOM

Flux reconstructs transient element trees from persistent state. It does not introduce a React-style virtual DOM diff.

## D015: Renderer-independent Scene

Controls paint into Scene. They never call platform GPU APIs directly.

## D016: Virtualization hidden initially

Public API exposes `List[T]`. Virtualization is initially an implementation detail rather than a separate `VirtualList` control.

## D017: Explicit indeterminate progress

Use `Indeterminate bool`. Magic numeric values such as `-1` are rejected.

## D018: Accessibility is mandatory architecture

Custom GPU rendering must not remove semantic accessibility.
