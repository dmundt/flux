# Flux Public API v0.1

## Rules

- Package: `flux`.
- No method-chaining DSL.
- No React-style `Props` types.
- Configurable controls are structs.
- Simple primitives are functions.
- Prefer useful zero values.
- Keep interfaces small.
- No `Get` prefix for ordinary getters.
- Application state uses ordinary Go structs.
- Callbacks use ordinary funcs.
- New exported API requires an update to this file.

## Core

```go
type View interface {
    Render(*Context) Element
}

type Key string

type Point struct{ X, Y float32 }
type Size struct{ Width, Height float32 }
type Rect struct {
    Origin Point
    Size   Size
}
type Insets struct{ Top, Right, Bottom, Left float32 }

func All(v float32) Insets
func XY(x, y float32) Insets
```

`Element` is a framework-owned transient UI value. An advanced custom-paint API may be added later without exposing renderer internals.

## Context

```go
func (cx *Context) Invalidate()
func (cx *Context) Focus(key Key)
func (cx *Context) Blur()
func (cx *Context) Dispatch(fn func())
func (cx *Context) ShowDialog(Dialog)
func (cx *Context) CloseDialog()
```

Use receiver name `cx` to distinguish it from `context.Context`.

## Primitive construction

```go
func Text(text string) Element
func Row(children ...Element) Element
func Column(children ...Element) Element
func Spacer() Element
```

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

type TextBlock struct {
    Text string
    Role TextRole
}
```

## Controls

```go
type ButtonKind uint8

const (
    ButtonStandard ButtonKind = iota
    ButtonAccent
    ButtonSubtle
)

type Button struct {
    Key      Key
    Text     string
    Icon     Icon
    Kind     ButtonKind
    Disabled bool
    OnClick  func()
}

type IconButton struct {
    Key      Key
    Icon     Icon
    Label    string
    Disabled bool
    OnClick  func()
}

type Checkbox struct {
    Key      Key
    Text     string
    Checked  bool
    Disabled bool
    OnChange func(bool)
}

type Switch struct {
    Key      Key
    Text     string
    Checked  bool
    Disabled bool
    OnChange func(bool)
}
```

## Radio controls

```go
type RadioOption[T comparable] struct {
    Value    T
    Text     string
    Disabled bool
}

type RadioGroup[T comparable] struct {
    Value    T
    Options  []RadioOption[T]
    Disabled bool
    OnChange func(T)
}
```

## Text input

```go
type TextState struct { /* private */ }

func (s *TextState) Text() string
func (s *TextState) SetText(text string)
func (s *TextState) SelectAll()

type TextInput struct {
    Key         Key
    State       *TextState
    Placeholder string
    ReadOnly    bool
    Disabled    bool
    OnChange    func(string)
    OnSubmit    func(string)
}
```

Zero-value `TextState` is valid and empty.

## Slider and progress

```go
type Slider struct {
    Value    float64
    Min      float64
    Max      float64
    Step     float64
    Disabled bool
    OnChange func(float64)
}

type Progress struct {
    Value         float64
    Indeterminate bool
}
```

## Scrolling

```go
type ScrollState struct { /* private */ }

func (s *ScrollState) Offset() Point
func (s *ScrollState) ScrollTo(Point)
func (s *ScrollState) ScrollToTop()

type Scroll struct {
    State *ScrollState
    Child Element
}
```

Zero-value `ScrollState` is valid.

## List

```go
type List[T any] struct {
    Items       []T
    Key         func(T) Key
    Item        func(T) Element
    SelectedKey Key
    OnSelect    func(T)
}
```

Virtualization is an implementation detail initially.

## Window

```go
type Backdrop uint8

const (
    BackdropDefault Backdrop = iota
    BackdropMica
    BackdropMicaAlt
)

type WindowOptions struct {
    Title    string
    Size     Size
    Backdrop Backdrop
}

func NewWindow(WindowOptions) (*Window, error)
```

## Concurrency

Flux uses goroutines and standard `context.Context` where appropriate. Background work must marshal UI mutations through `cx.Dispatch`. No custom Promise/Future API.
