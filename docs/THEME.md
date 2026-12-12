# Flux Theme and Fluent Visual Specification v0.1

Fluent is the initial visual language, not architecture. Controls consume semantic tokens; renderers consume resolved primitives.

```go
type ThemeMode uint8
const ( ThemeSystem ThemeMode = iota; ThemeLight; ThemeDark; ThemeHighContrast )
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

AppOptions.Theme supplies default; zero Theme resolves system/default. System changes invalidate windows.

Minimum semantic colors: WindowBackdrop, Surface, SurfaceSecondary, Card, TransientSurface, TextPrimary, TextSecondary, TextDisabled, Accent, AccentForeground, Border, BorderStrong, Focus, Error, Warning, Success. Controls never hardcode platform RGB.

Typography resolves TextRole. Default radius intent: controls 4 logical px, larger overlays 8, small overlays 4. Every interactive control resolves Rest, PointerOver, Pressed, Focused, Disabled, Selected where relevant.

Mica/MicaAlt are semantic backdrop requests with solid fallback. Transient surfaces may use Acrylic-like platform effects with deterministic theme fallback. Light/Dark are complete token sets; High Contrast prioritizes system accessibility colors and disables harmful effects.

Custom themes merge missing values centrally against defaults.

Required tests: token resolution/fallback, light/dark, missing tokens, no renderer hardcoding, state lookup, backdrop fallback, deterministic headless material behavior.
