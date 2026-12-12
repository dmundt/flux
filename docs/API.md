# Flux Public API v0.1

## Rules

- One public package: `flux`.
- No method-chaining DSL.
- No React-style `Props`.
- Configurable controls are structs with `Element() Element`.
- Simple primitives are functions.
- Prefer useful zero values and small interfaces.
- No `Get` prefix for ordinary getters.
- Application state uses ordinary Go structs; callbacks ordinary funcs.
- Export changes require this document update.

## Core and geometry

```go
type View interface { Render(*Context) Element }
type Key string

type Point struct{ X, Y float32 }
type Size struct{ Width, Height float32 }
type Rect struct { Origin Point; Size Size }
type Insets struct{ Top, Right, Bottom, Left float32 }

func All(v float32) Insets
func XY(x, y float32) Insets
func TRBL(top, right, bottom, left float32) Insets
```

## Context

```go
func (cx *Context) Invalidate()
func (cx *Context) Focus(Key)
func (cx *Context) Blur()
func (cx *Context) Dispatch(func())
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

## Primitives

```go
func Text(string) Element
func Row(...Element) Element
func Column(...Element) Element
func Spacer() Element
```

Configured layout uses `Box` and `Stack` from `LAYOUT.md`.

## Styled text

```go
type TextRole uint8
const (
    TextBody TextRole = iota
    TextCaption
    TextSecondary
    TextSubtitle
    TextTitle
)

type TextBlock struct { Text string; Role TextRole }
func (t TextBlock) Element() Element
```

## Controls

```go
type ButtonKind uint8
const (
    ButtonStandard ButtonKind = iota
    ButtonAccent
    ButtonSubtle
)

type Button struct { Key Key; Text string; Icon Icon; Kind ButtonKind; Disabled bool; OnClick func() }
type IconButton struct { Key Key; Icon Icon; Label string; Disabled bool; OnClick func() }
type Checkbox struct { Key Key; Text string; Checked bool; Disabled bool; OnChange func(bool) }
type Switch struct { Key Key; Text string; Checked bool; Disabled bool; OnChange func(bool) }
```

Each exposes `Element() Element`.

## Radio

```go
type RadioOption[T comparable] struct { Value T; Text string; Disabled bool }
type RadioGroup[T comparable] struct { Value T; Options []RadioOption[T]; Disabled bool; OnChange func(T) }
func (r RadioGroup[T]) Element() Element
```

## Text input

```go
type TextRange struct{ Start, End int }
type TextState struct { /* private */ }
func (s *TextState) Text() string
func (s *TextState) SetText(string)
func (s *TextState) SelectAll()
func (s *TextState) Selection() TextRange
func (s *TextState) SetSelection(TextRange) error

type TextInput struct {
    Key Key; State *TextState; Placeholder string
    ReadOnly, Disabled, Multiline, Password bool
    OnChange func(string); OnSubmit func(string)
}
func (t TextInput) Element() Element
```

## Slider/progress

```go
type Slider struct { Value, Min, Max, Step float64; Disabled bool; OnChange func(float64) }
type Progress struct { Value float64; Indeterminate bool }
```

## Scroll/list

```go
type ScrollState struct { /* private */ }
func (s *ScrollState) Offset() Point
func (s *ScrollState) ScrollTo(Point)
func (s *ScrollState) ScrollToTop()

type Scroll struct { State *ScrollState; Child Element }

type List[T any] struct {
    Items []T
    Key func(T) Key
    Item func(T) Element
    SelectedKey Key
    OnSelect func(T)
}
```

Virtualization is initially internal.

## Window

```go
type Backdrop uint8
const (
    BackdropDefault Backdrop = iota
    BackdropMica
    BackdropMicaAlt
)

type WindowOptions struct { Title string; Size Size; Backdrop Backdrop }
func NewWindow(WindowOptions) (*Window, error)
```

## Concurrency

Use goroutines and standard `context.Context`. Background work marshals UI mutation through `cx.Dispatch`. No custom Promise/Future API.
