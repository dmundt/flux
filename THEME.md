# Flux Theme and Fluent Visual Specification v0.1

## Principle

Fluent is Flux's initial visual language, not its architecture. Controls consume semantic tokens. Renderers consume resolved primitive colors, brushes, borders, radii, shadows, and text styles.

## Theme

```go
type ThemeMode uint8

const (
    ThemeSystem ThemeMode = iota
    ThemeLight
    ThemeDark
    ThemeHighContrast
)

type Theme struct {
    Mode       ThemeMode
    Colors     ThemeColors
    Type       Typography
    Spacing    SpacingTokens
    Radius     RadiusTokens
    Stroke     StrokeTokens
    Elevation  ElevationTokens
    Controls   ControlTokens
}
```

Exact token structs may evolve internally during v0, but the semantic categories are fixed.

## Installation

- `AppOptions.Theme` supplies the application default.
- Zero-value Theme means system/default theme resolution.
- Window may override App theme later only through an explicit API decision.
- System theme changes invalidate affected windows.

## Semantic colors

Minimum semantic colors:

```text
WindowBackdrop
Surface
SurfaceSecondary
Card
TransientSurface
TextPrimary
TextSecondary
TextDisabled
Accent
AccentForeground
Border
BorderStrong
Focus
Error
Warning
Success
```

Controls must never hardcode platform RGB values in component implementation.

## Typography

```go
type Typography struct {
    Body      TextStyle
    Caption   TextStyle
    Secondary TextStyle
    Subtitle  TextStyle
    Title     TextStyle
}
```

`TextRole` resolves through Typography.

## Radius

Initial Fluent targets:

```go
type RadiusTokens struct {
    Control float32
    Overlay float32
    Small   float32
}
```

Default visual intent:

- ordinary rectangular controls: 4 logical px
- larger transient surfaces/dialogs/flyouts: 8 logical px
- small tooltip-like elements may use 4 logical px

These are default theme values, not assumptions in the renderer.

## Control state tokens

Each interactive control resolves visual states:

```text
Rest
PointerOver
Pressed
Focused
Disabled
Selected where relevant
```

Example internal shape:

```go
type ControlStateStyle struct {
    Background Brush
    Foreground Color
    Border     Border
}
```

`ControlTokens` includes per-control semantic resources for Button, Checkbox, Switch, Radio, TextInput, Slider, List, Menu, Dialog, and other implemented controls.

## Backdrops

Window backdrops:

```go
type Backdrop uint8

const (
    BackdropDefault Backdrop = iota
    BackdropMica
    BackdropMicaAlt
)
```

On unsupported systems the platform backend resolves a solid semantic fallback. Application content must not assume backdrop availability.

## Transient materials

Menus, flyouts, tooltips, and similar transient surfaces resolve through `TransientSurface`. The Windows backend may provide Acrylic-like platform effects where supported; other backends use theme-defined fallbacks.

## Light/dark/high contrast

- Light and Dark are complete token sets.
- System follows the OS preference.
- High Contrast prioritizes OS accessibility colors and disables visual effects that would reduce contrast.
- Components must remain functional without transparency, shadows, or backdrop effects.

## Theme correctness

Every control must be tested in:

- light
- dark
- high contrast where backend permits
- disabled
- hover
- pressed
- focused
- selected where applicable

## Custom themes

Custom Theme values are allowed at App creation. Missing/zero token values must be resolved against defaults rather than resulting in invisible controls. Exact merge semantics must be implemented centrally, not independently in controls.

## Required tests

- semantic token resolution
- system/default fallback
- light/dark state differences
- missing-token fallback
- no renderer hardcoded control colors
- control state lookup
- backdrop fallback path
