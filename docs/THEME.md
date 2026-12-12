# Flux Theme and Fluent Visual Specification v0.1

Fluent is initial visual language, not architecture. Controls consume semantic tokens; renderers consume resolved primitives.

```go
type ThemeMode uint8
const (ThemeSystem ThemeMode = iota; ThemeLight; ThemeDark; ThemeHighContrast)
type Theme struct {
    Mode ThemeMode
    Colors ThemeColors
    Type Typography
    Spacing SpacingTokens
    Radius RadiusTokens
    Stroke StrokeTokens
    Elevation ElevationTokens
    Controls ControlTokens
}
```

AppOptions.Theme supplies default; zero Theme resolves system/default; system changes invalidate windows.

Minimum semantic colors: WindowBackdrop, Surface, SurfaceSecondary, Card, TransientSurface, TextPrimary, TextSecondary, TextDisabled, Accent, AccentForeground, Border, BorderStrong, Focus, Error, Warning, Success. Controls do not hardcode RGB.

```go
type Typography struct { Body, Caption, Secondary, Subtitle, Title TextStyle }
type RadiusTokens struct { Control, Overlay, Small float32 }
```

Default intent: controls 4 logical px; larger overlays/dialogs 8; small tooltip-like 4. Theme values, not renderer assumptions.

States: Rest, PointerOver, Pressed, Focused, Disabled, Selected. ControlTokens covers controls.

Backdrops are semantic requests with solid fallback. Transient surfaces may use Acrylic-like native effects or themed fallback.

Light/Dark complete sets; System follows OS; High Contrast prioritizes accessibility and disables harmful effects. Missing custom tokens resolve against defaults centrally.
