# Flux Testing and Golden Rendering Specification v0.1

## Purpose

Flux must render UI deterministically without a visible native window or physical GPU so automated tests can compare output against committed PNG golden images.

Golden tests validate the real Flux rendering pipeline, not a separate test-only widget renderer.

## Required pipeline

```text
View / Element
    -> normal Flux layout
    -> normal prepaint
    -> normal Scene construction
    -> headless raster renderer
    -> image.RGBA
    -> PNG and/or pixel comparison
```

The headless path must reuse production layout, prepaint, Scene construction, clipping, text layout, theme resolution, and component rendering logic wherever possible.

## Public test rendering API

```go
type RenderOptions struct {
    Size       Size
    Scale      float32
    Theme      Theme
    Background Color
}

func RenderImage(view View, opts RenderOptions) (*image.RGBA, error)
func RenderPNG(view View, opts RenderOptions, w io.Writer) error
```

`RenderImage` is canonical. `RenderPNG` encodes exactly that image and must not use a separate rendering path. A later API review may move these helpers into a testing package before v1 without changing the required behavior.

## Determinism contract

Golden renders explicitly control all pixel-affecting inputs:

- fixed logical window size;
- explicit finite positive scale factor;
- explicit theme;
- explicit background;
- deterministic test fonts and font fallback;
- deterministic software/headless rasterization;
- fixed animation clock;
- no blinking unless time is explicitly advanced;
- no OS animations;
- no live wallpaper, Mica, or Acrylic sampling;
- fixed random seed where applicable;
- deterministic image decoding and color representation.

Headless backdrop/material requests resolve to deterministic theme-defined test surfaces.

## Pixel format

Canonical output is `image.RGBA`, 8 bits per RGBA channel. PNG is the canonical committed golden format. Images with different dimensions or scale factors must not be silently compared.

## Golden files

Recommended layout:

```text
testdata/golden/
    button-light.png
    button-dark.png
    button-hover.png
    button-pressed.png
    button-disabled.png
    button-focused.png
    checkbox-light.png
    menu-dark.png
    dialog-light.png
```

## Comparison

Two modes are supported:

1. Exact: every RGBA channel must match.
2. Tolerant: explicit per-channel and/or differing-pixel tolerance.

Exact comparison is default. Tolerance must be explicitly configured; Flux must not silently apply broad tolerance.

## Failure artifacts

On mismatch the harness should produce:

```text
actual.png
expected.png
diff.png
```

Failure output reports expected/actual dimensions, differing-pixel count, maximum channel difference when tolerance is active, and artifact paths.

## Updating goldens

Golden updates require explicit developer action through a dedicated command, test flag, or environment variable. Normal `go test ./...` must never rewrite committed golden files. Updated images are reviewed like source changes.

## Fonts

Golden tests must not depend on arbitrary host-installed fonts. Tests use known test fonts distributed with Flux or otherwise made deterministic by repository setup, with suitable licensing. System-font integration is tested separately where necessary.

## Animation and time

Headless rendering uses a controllable clock. Default golden rendering uses a fixed time origin. Animated tests explicitly advance the clock. Wall-clock time must not influence golden pixels.

## Input-state rendering

The headless harness supports deterministic input injection for hover, pressed, focus, selection, popup/menu, dialog, and text selection/caret states. Tests should drive these states through normal Flux input dispatch rather than private-state mutation.

## DPI and scale

Golden suites include explicit scale factors where relevant. Logical layout remains in Flux logical pixels; output pixels derive from `RenderOptions.Scale`. Invalid scales return an error.

## Theme coverage

Foundational controls should cover relevant light, dark, disabled, hover, pressed, focused, selected, and checked states. High-contrast goldens follow once deterministic high-contrast tokens are finalized.

## CI contract

CI golden tests:

- use deterministic test fonts;
- require no physical GPU;
- require no visible desktop session;
- fail on unexpected differences;
- expose failure artifacts when CI artifact support exists.

## Platform tests remain separate

Golden tests do not replace native integration tests for real Mica/Acrylic, native font discovery, IME, accessibility bridges, GPU backend output, or OS window chrome.

## Initial required golden scenarios

Before the headless renderer foundation is complete, provide golden tests for:

- Text;
- Row/Column layout;
- clipping;
- Button normal/hover/pressed/disabled/focused;
- Checkbox unchecked/checked;
- Switch off/on;
- TextInput empty/text/focused;
- Menu with item/separator/radio selection;
- Dialog with primary/cancel actions.

## Definition of done

PNG golden testing is complete when:

- a View renders to `image.RGBA` without visible window or physical GPU;
- the image encodes deterministically as PNG;
- rendering runs through normal layout, prepaint, Scene, theme, and component logic;
- fonts and time are deterministic;
- exact pixel comparison works;
- mismatches generate useful PNG artifacts;
- golden updates require explicit action;
- `go test ./...` executes the suite in CI.
