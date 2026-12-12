# Flux Layout Specification v0.1

Goals: small Go-native row/column API, sufficient for Fluent controls, no CSS parser/compatibility promise, renderer-independent logic.

## Units and lengths

```go
type Pixels float32
type Length struct { /* private tagged representation */ }
func Px(float32) Length
func Percent(float32) Length
func Flex(float32) Length
var Auto Length
```

Layout uses logical pixels. Physical pixels derive from Window scale. Invalid numeric inputs never produce NaN/Inf bounds.

## Alignment

```go
type Align uint8
const ( AlignStart Align = iota; AlignCenter; AlignEnd; AlignStretch )
type Justify uint8
const ( JustifyStart Justify = iota; JustifyCenter; JustifyEnd; JustifySpaceBetween )
```

## Box and Stack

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

type Axis uint8
const ( Horizontal Axis = iota; Vertical )
type Stack struct { Key Key; Axis Axis; Gap float32; Align Align; Justify Justify; Padding Insets; Children []Element }
func (s Stack) Element() Element
func Row(...Element) Element
func Column(...Element) Element
func Spacer() Element
```

Zero Box sizes to child. Row/Column are default Stack conveniences. Spacer consumes remaining main-axis space. Grid is deferred.

```go
type Insets struct { Top, Right, Bottom, Left float32 }
func All(float32) Insets
func XY(float32, float32) Insets
func TRBL(float32, float32, float32, float32) Insets
```

Negative padding clamps to zero; negative margins unsupported in v0.1. Layout does not auto-clip; Box.Clip clips drawing and hit testing. Conditional composition uses ordinary Go slices/control flow.

## Measurement and DPI

Text/image/custom content provides intrinsic measurement internally. Equal inputs/theme/fonts produce deterministic results. DPI change invalidates layout/rendering while logical values remain unchanged.

## Required tests

Ordering, gap, alignment/justification, padding/margin, constraints, percentages, flex, intrinsic measurement, clipped hit testing, DPI, invalid numeric input.
