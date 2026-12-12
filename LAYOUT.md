# Flux Layout Specification v0.1

## Goals

- Small Go-native layout API.
- Row/column first.
- Sufficient for Fluent desktop controls.
- No CSS parser or CSS compatibility promise.
- Layout logic remains renderer-independent.

## Units

Initial public unit is device-independent logical pixels.

```go
type Pixels float32
```

Physical pixels are derived by the Window scale factor inside platform/render code.

## Size values

```go
type Length struct {
    // private tagged representation
}

func Px(v float32) Length
func Percent(v float32) Length
func Flex(v float32) Length
var Auto Length
```

Validation:

- negative fixed sizes clamp to zero;
- `Percent` accepts logical percentages as `0..100`;
- negative flex factors are invalid and treated as zero in release builds;
- NaN/Inf must never enter computed layout.

## Alignment

```go
type Align uint8

const (
    AlignStart Align = iota
    AlignCenter
    AlignEnd
    AlignStretch
)

type Justify uint8

const (
    JustifyStart Justify = iota
    JustifyCenter
    JustifyEnd
    JustifySpaceBetween
)
```

## Box

`Box` is the general single-child layout/styling wrapper.

```go
type Box struct {
    Key Key

    Width, Height             Length
    MinWidth, MinHeight       Length
    MaxWidth, MaxHeight       Length
    Margin, Padding           Insets

    Background Brush
    Border     Border
    Radius     CornerRadius
    Clip       bool

    Child Element
}

func (b Box) Element() Element
```

Zero-value Box sizes to its child with no margin/padding/background/border.

## Stack

Configured multi-child layout uses `Stack` internally/publicly where configuration is needed.

```go
type Axis uint8

const (
    Horizontal Axis = iota
    Vertical
)

type Stack struct {
    Key      Key
    Axis     Axis
    Gap      float32
    Align    Align
    Justify  Justify
    Padding  Insets
    Children []Element
}

func (s Stack) Element() Element
```

Convenience constructors:

```go
func Row(children ...Element) Element
func Column(children ...Element) Element
```

Equivalent defaults:

```text
Row    = Stack{Axis: Horizontal}
Column = Stack{Axis: Vertical}
```

## Spacer

```go
func Spacer() Element
```

A Spacer consumes remaining main-axis space when placed in a Stack. Outside a compatible Stack it has zero preferred size.

## Grid

Grid is explicitly deferred. Do not invent a public Grid API during early phases. Add it only through a documented API decision.

## Insets

```go
type Insets struct {
    Top, Right, Bottom, Left float32
}

func All(v float32) Insets
func XY(x, y float32) Insets
func TRBL(top, right, bottom, left float32) Insets
```

Negative padding clamps to zero. Negative margins are not supported in v0.1.

## Overflow and clipping

- Layout does not automatically clip children.
- `Box.Clip` clips drawing and hit testing to the Box bounds.
- Popup/overlay content uses overlay placement rather than escaping normal layout by negative positioning.

## Conditional children

Go code controls conditional composition:

```go
children := []flux.Element{flux.Text("Title")}
if showDetails {
    children = append(children, flux.Text("Details"))
}
return flux.Stack{Axis: flux.Vertical, Children: children}.Element()
```

No special conditional Element primitive is required.

## Measurement

Layout computes logical-pixel rectangles. Text/image/custom content supply intrinsic measurement callbacks internally. Measurement must be deterministic for identical inputs and theme/font state.

## DPI

Layout remains in logical pixels. Scale conversion occurs at platform/render boundaries. A DPI change invalidates layout and rendering for the affected Window.

## Required tests

- Row/Column ordering
- gap
- alignment and justification
- padding/margin
- min/max constraints
- percent sizing
- flex allocation
- intrinsic measurement
- clipping affects hit testing
- DPI does not alter logical layout values
- invalid numeric inputs never produce NaN/Inf bounds
