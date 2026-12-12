# Flux Roadmap

## Phase 0: specification and repository

- module setup
- license
- design/API/component/decision/porting documents
- agent instructions
- CI

## Phase 1: pure Go foundation

- geometry
- color
- Key
- generational entity arena
- App
- Context
- View
- Element
- tests

Acceptance: stale entity handles detected; no platform or GPU dependencies.

## Phase 2: frame lifecycle

- Frame
- frame arena
- transient element tree
- request-layout
- prepaint
- paint

Acceptance: lifecycle order and arena lifetime covered by tests.

## Phase 3: Scene

- Quad
- Border
- Clip
- Shadow
- deterministic ordering

Acceptance: renderer-independent scene command tests.

## Phase 4: headless backend

- scene capture
- layout tests
- interaction harness
- golden rendering foundation

## Phase 5: layout

- Row
- Column
- gap
- padding/margin
- alignment
- sizing
- min/max constraints

## Phase 6: interaction

- hitboxes
- pointer
- keyboard
- focus
- dispatch tree
- stable keys
- semantic actions

## Phase 7: theme

- semantic colors
- typography
- radii
- strokes
- control-state resources
- light/dark

## Phase 8: text

- font abstraction
- shaping abstraction
- measurement
- GlyphRun
- glyph cache interface
- fake/headless text implementation

## Phase 9: basic controls

- Button
- IconButton
- Checkbox
- Switch
- RadioGroup
- Slider
- Progress

## Phase 10: scrolling and data

- ScrollState
- Scroll
- virtualization infrastructure
- List

## Phase 11: overlays

- Popup
- Tooltip
- Menu
- RadioMenu
- ContextMenu
- Dialog

## Phase 12: text editing

- TextState
- TextInput
- selection
- caret
- clipboard
- IME abstraction

## Phase 13: Windows platform

- Win32 window
- event loop
- frame scheduling
- pointer and keyboard
- DPI
- clipboard
- IME
- system theme
- Mica

## Phase 14: GPU

- Windows renderer
- scene encoding
- glyph atlas
- image atlas
- clipping
- shaders

## Phase 15: accessibility

- semantic tree
- roles/states/actions
- focus integration
- text accessibility

## Phase 16: additional platforms

- Wayland
- X11
- macOS

## Per-task definition of done

- conforms to `DECISIONS.md`
- exported API matches `API.md`
- idiomatic Go
- formatted
- tests added
- `go test ./...` passes
- `go vet ./...` passes
- race tests used where relevant
- no unnecessary dependency
- no unrelated refactor
- limitations documented
