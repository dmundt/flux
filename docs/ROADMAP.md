# Flux Roadmap

## Phase 0
Module setup, license, specs, agent instructions, CI.

## Phase 1: pure Go foundation
Geometry, color, Key, generational entities, App, Context, View, Element, tests. Acceptance: stale handles detected; no platform/GPU dependencies.

## Phase 2: frame lifecycle
Frame/arena, transient tree, request-layout, prepaint, paint. Acceptance: lifecycle/arena tests.

## Phase 3: Scene
Quad, Border, Clip, Shadow, deterministic ordering. Acceptance: Scene tests.

## Phase 4: headless backend and PNG goldens
Scene capture, deterministic software renderer, RenderImage/image.RGBA, RenderPNG, fixed size/scale/theme/background/clock/seed/fonts, input injection, exact comparison default, explicit tolerance, actual/expected/diff artifacts, explicit updates, headless CI.

Acceptance: render View without window/GPU, deterministic PNG, production pipeline reuse, comparisons/artifacts, tests never rewrite goldens, CI execution. See TESTING.md.

## Phase 5: layout
Row, Column, gap, padding/margin, alignment, sizing, constraints.

## Phase 6: interaction
Hitboxes, pointer, keyboard, focus, dispatch tree, keys, actions.

## Phase 7: theme
Semantic colors/type/radius/stroke/states, light/dark, deterministic headless material fallback, goldens.

## Phase 8: text
Fonts, shaping, measurement, GlyphRun, cache, headless text, deterministic test fonts.

## Phase 9: controls
Button, IconButton, Checkbox, Switch, RadioGroup, Slider, Progress, state goldens.

## Phase 10: scrolling/data
ScrollState, Scroll, virtualization, List.

## Phase 11: overlays
Popup, Tooltip, Menu, RadioMenu, ContextMenu, Dialog, Menu/Dialog goldens.

## Phase 12: editing
TextState, TextInput, selection, caret, clipboard, IME, goldens.

## Phase 13: Windows
Win32 window/event loop/frame scheduling/input/DPI/clipboard/IME/theme/Mica.

## Phase 14: GPU
Windows renderer, scene encoding, atlases, clipping, shaders.

## Phase 15: accessibility
Semantic tree, roles/states/actions, focus, text accessibility.

## Phase 16: platforms
Wayland, X11, macOS.

## Definition of done
Conforms to decisions/API/testing docs; idiomatic/formatted; tests/vet/race as relevant; goldens reviewed when pixels change; no unnecessary dependency/refactor; limitations documented.
