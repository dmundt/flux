# Flux Design Decisions

## D001: Go implementation
Flux is implemented primarily in Go. Native libraries/platform backends may be used where required.

## D002: Semantic GPUI port
Preserve useful architecture, lifecycle, invariants, and behavior; do not mechanically translate Rust.

## D003: No fluent builders
Rejected: `flux.Button("save").Text("Save").OnClick(save)`. Accepted: `flux.Button{Text: "Save", OnClick: save}`.

## D004: No Props types
Controls are ordinary Go struct values.

## D005: Functions for simple primitives
Use `Text`, `Row`, `Column`, `Spacer`; configurable controls use structs.

## D006: One public package initially
Public: `flux`. Implementation under `internal/`. Do not create public `ui`, `fluent`, `renderer`, or `platform` packages without a decision.

## D007: Controlled semantic values
Application state owns checkbox, switch, radio, slider, selection. Flux owns ephemeral interaction state. Persistent interaction state exists only where needed.

## D008: Optional Key
Key is stable render/interaction identity, not universal object ID.

## D009: Typed radio APIs
`RadioGroup[T]` and `RadioMenu[T]` require comparable T; group-level OnChange owns selection.

## D010: Dialogs are window-managed
Use ShowDialog/CloseDialog. Dialogs are not ordinary inline elements.

## D011: Menus are declarative
Use Menu, Item, Submenu, Separator, RadioMenu[T], RadioItem[T].

## D012: Normal Go concurrency
Use goroutines, channels, standard context. No custom Future/Promise without a decision. UI mutations return through Dispatch.

## D013: Fluent is appearance, not architecture
Initial visual language resembles Windows 11/WinUI. Renderer/component semantics remain independent.

## D014: No virtual DOM
Reconstruct transient element trees from persistent state.

## D015: Renderer-independent Scene
Controls paint into Scene, never platform GPU APIs.

## D016: Virtualization hidden initially
Public API exposes List[T]; virtualization is implementation detail.

## D017: Explicit indeterminate progress
Use `Indeterminate bool`, no magic numeric value.

## D018: Accessibility is mandatory architecture
Custom GPU rendering must preserve semantic accessibility.
