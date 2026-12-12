# Flux Layout Specification v0.1

Small Go-native row/column layout; no CSS compatibility promise; renderer-independent.

```go
type Pixels float32
type Length struct { /* private */ }
func Px(float32) Length
func Percent(float32) Length
func Flex(float32) Length
var Auto Length
```

Negative fixed sizes clamp to zero; percent uses 0..100; negative flex invalid/zero; NaN/Inf forbidden.

```go
type Align uint8
const (AlignStart Align = iota; AlignCenter; AlignEnd; AlignStretch)
type Justify uint8
const (JustifyStart Justify = iota; JustifyCenter; JustifyEnd; JustifySpaceBetween)
```

## Box

```go
type Box struct {
    Key Key
    Width, Height, MinWidth, MinHeight, MaxWidth, MaxHeight Length
    Margin, Padding Insets
    Background Brush
    Border Border
    Radius CornerRadius
    Clip bool
    Child Element
}
func (b Box) Element() Element
```

Zero Box sizes to child with no decoration.

## Stack

```go
type Axis uint8
const (Horizontal Axis = iota; Vertical)
type Stack struct { Key Key; Axis Axis; Gap float32; Align Align; Justify Justify; Padding Insets; Children []Element }
func (s Stack) Element() Element
func Row(...Element) Element
func Column(...Element) Element
func Spacer() Element
```

Spacer consumes remaining main-axis space in Stack. Grid is deferred.

```go
type Insets struct { Top, Right, Bottom, Left float32 }
func All(float32) Insets
func XY(float32, float32) Insets
func TRBL(float32, float32, float32, float32) Insets
```

Negative padding clamps to zero; negative margins unsupported. Layout does not auto-clip; Box.Clip clips drawing/hit testing. Popup positioning is outside normal layout.

Logical pixels remain stable across DPI; scale conversion occurs at platform/render boundaries.
