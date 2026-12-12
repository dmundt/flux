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

## Phase 4: headless backend and PNG golden testing

- scene capture
- deterministic software/headless raster renderer
- `RenderImage` output as `image.RGBA`
- `RenderPNG` encoding of the same rendered image
- fixed logical size, scale, theme, background, clock, and random seed
- deterministic test fonts and font fallback
- deterministic input injection for hover, pressed, focus, selection, menu, and dialog states
- exact pixel comparison by default
- explicit optional tolerance
- `actual.png`, `expected.png`, and `diff.png` failure artifacts
- explicit-only golden update workflow
- CI execution without a physical GPU or visible desktop session
- layout tests
- interaction harness

Acceptance:

- a View renders to `image.RGBA` without a visible window or physical GPU;
- PNG output is deterministic;
- rendering uses normal layout, prepaint, Scene, theme, and component logic;
- exact golden comparison and mismatch artifacts work;
- normal `go test ./...` never rewrites committed goldens;
- CI can execute the golden suite.

Detailed contract: `docs/TESTING.md`.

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
- deterministic headless material fallbacks
- golden coverage for light/dark and control states

## Phase 8: text

- font abstraction
- shaping abstraction
- measurement
- GlyphRun
- glyph cache interface
- fake/headless text implementation
- deterministic test fonts

## Phase 9: basic controls

- Button
- IconButton
- Checkbox
- Switch
- RadioGroup
- Slider
- Progress
- required PNG goldens for normal and relevant interaction states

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
- required Menu and Dialog PNG goldens

## Phase 12: text editing

- TextState
- TextInput
- selection
- caret
- clipboard
- IME abstraction
- required TextInput PNG goldens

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
- conforms to `docs/TESTING.md` where rendering is affected
- idiomatic Go
- formatted
- tests added
- `go test ./...` passes
- `go vet ./...` passes
- race tests used where relevant
- golden images added or reviewed when pixels change
- golden updates are explicit and reviewable
- no unnecessary dependency
- no unrelated refactor
- limitations documented
