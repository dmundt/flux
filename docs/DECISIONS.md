# Flux Design Decisions

## D001: Go implementation
Flux is primarily Go. Native libraries/backends may be used where required.

## D002: Semantic GPUI port
Preserve useful GPUI architecture, lifecycle, invariants, and behavior; do not mechanically translate Rust.

## D003: No fluent builders
Rejected: `flux.Button("save").Text("Save").OnClick(save)`. Accepted: `flux.Button{Text: "Save", OnClick: save}`.

## D004: No Props types
Controls are ordinary Go struct values.

## D005: Functions for simple primitives
Use `Text`, `Row`, `Column`, `Spacer`; configurable controls use structs.

## D006: One public package initially
Public: `flux`. Implementation lives under `internal/`. No public `ui`, `fluent`, `renderer`, or `platform` without a later decision.

## D007: Controlled semantic values
Application state owns checkbox, switch, radio, slider, selection, etc. Flux owns ephemeral interaction. Persistent interaction state exists only where needed.

## D008: Optional Key
Key is stable render/interaction identity, not a universal object ID.

## D009: Typed radio APIs
`RadioGroup[T]` and `RadioMenu[T]` use `T comparable`; group `OnChange(T)` owns selection. No string group IDs or per-item callbacks.

## D010: Dialogs are window-managed
Use ShowDialog/CloseDialog; dialogs are not ordinary inline elements.

## D011: Menus are declarative
Use Menu, Item, Submenu, Separator, RadioMenu, RadioItem.

## D012: Normal Go concurrency
Use goroutines, channels, and standard context. No custom Future/Promise. UI mutations return through Dispatch.

## D013: Fluent is appearance, not architecture
Renderer and component semantics remain independent.

## D014: No virtual DOM
Flux reconstructs transient element trees from persistent state.

## D015: Renderer-independent Scene
Controls paint into Scene, never directly to platform GPU APIs.

## D016: Virtualization hidden initially
Public API exposes List; virtualization is implementation detail.

## D017: Explicit indeterminate progress
Use `Indeterminate bool`, not magic values.

## D018: Accessibility is mandatory
Custom GPU rendering must preserve semantic accessibility.

## D019: Deterministic PNG golden testing
Flux must render Views to `image.RGBA` and PNG headlessly through the normal frame/Scene pipeline, with explicit-only golden updates and deterministic fonts/time/theme/scale. See `TESTING.md`.
