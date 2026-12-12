# Flux Roadmap

## Phase 0: specification and repository
Module, license, docs, agent instructions, CI.

## Phase 1: pure Go foundation
Geometry, color, Key, generational entity arena, App, Context, View, Element, tests. Acceptance: stale handles detected; no platform/GPU dependencies.

## Phase 2: frame lifecycle
Frame, arena, transient tree, request-layout, prepaint, paint. Acceptance: lifecycle/arena invariants tested.

## Phase 3: Scene
Quad, Border, Clip, Shadow, deterministic ordering. Acceptance: renderer-independent Scene tests.

## Phase 4: headless backend and PNG golden testing
Scene capture, deterministic software renderer, RenderImage/image.RGBA, RenderPNG, fixed size/scale/theme/background/clock/seed/fonts, deterministic input injection, exact comparison, explicit tolerance, actual/expected/diff artifacts, explicit golden updates, headless CI. Acceptance follows `TESTING.md`.

## Phase 5: layout
Row, Column, gap, padding/margin, alignment, sizing, constraints.

## Phase 6: interaction
Hitboxes, pointer, keyboard, focus, dispatch tree, keys, actions.

## Phase 7: theme
Semantic colors/type/radii/strokes/states, light/dark, deterministic headless material fallbacks, golden coverage.

## Phase 8: text
Fonts, shaping, measurement, GlyphRun, cache, headless text, deterministic test fonts.

## Phase 9: controls
Button, IconButton, Checkbox, Switch, RadioGroup, Slider, Progress and state goldens.

## Phase 10: scrolling/data
ScrollState, Scroll, virtualization, List.

## Phase 11: overlays
Popup, Tooltip, Menu, RadioMenu, ContextMenu, Dialog and goldens.

## Phase 12: text editing
TextState, TextInput, selection, caret, clipboard, IME and goldens.

## Phase 13: Windows
Win32 window/event loop/frame scheduling/input/DPI/clipboard/IME/theme/Mica.

## Phase 14: GPU
Windows renderer, scene encoding, atlases, clipping, shaders.

## Phase 15: accessibility
Semantic tree, roles/states/actions, focus, text accessibility.

## Phase 16: additional platforms
Wayland, X11, macOS.

## Per-task done
Conform to docs, idiomatic Go, format, tests/vet/race where relevant, review goldens for pixel changes, explicit golden updates, no unrelated dependency/refactor, document limitations.
