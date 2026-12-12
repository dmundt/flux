# Flux Menu Specification v0.1

## Model

Menus are declarative data rendered/managed by Flux's popup system. Ordinary menus are heterogeneous. Typed radio groups preserve compile-time value type.

## MenuEntry

`MenuEntry` is a sealed public interface: users consume built-in entry implementations but do not implement arbitrary menu-entry behavior in v0.

```go
type MenuEntry interface {
    menuEntry()
}

type Menu []MenuEntry
```

The unexported method preserves a closed set while allowing heterogeneous slices.

## Item

```go
type Item struct {
    Text     string
    Icon     Icon
    Keys     KeyBinding
    Checked  bool
    Disabled bool
    Do       func()
}

func (Item) menuEntry()
```

Activation:

1. disabled Item does nothing;
2. enabled Item invokes `Do` if non-nil;
3. menu stack dismisses after invocation unless a future explicit keep-open entry type is introduced;
4. focus returns to the originating control/window target.

`Checked` is presentation/state supplied by the application. Flux does not toggle it automatically.

## Separator

```go
type separator struct{}
func Separator() MenuEntry
```

Separators are non-focusable and skipped by keyboard traversal.

## Submenu

```go
func Submenu(text string, items ...MenuEntry) MenuEntry
```

Internal submenu entry contains label, optional icon, disabled state when added later, and child Menu.

Rules:

- opening a submenu keeps ancestor menus open;
- moving focus to a sibling closes the prior sibling submenu;
- Escape closes the deepest submenu first;
- Left/Right behavior follows menu orientation/platform convention;
- screen-edge collision may invert submenu placement.

## RadioMenu

```go
type RadioItem[T comparable] struct {
    Value    T
    Text     string
    Icon     Icon
    Disabled bool
}

type RadioMenu[T comparable] struct {
    Value    T
    Items    []RadioItem[T]
    Disabled bool
    OnChange func(T)
}
```

A `RadioMenu[T]` is adapted into the sealed `MenuEntry` model by Flux through an internal erased closure/value representation when `.Entry()` is requested:

```go
func (r RadioMenu[T]) Entry() MenuEntry
```

Usage:

```go
flux.Submenu("Theme",
    flux.RadioMenu[Theme]{
        Value: model.Theme,
        Items: []flux.RadioItem[Theme]{
            {Value: ThemeSystem, Text: "System"},
            {Value: ThemeLight, Text: "Light"},
            {Value: ThemeDark, Text: "Dark"},
        },
        OnChange: setTheme,
    }.Entry(),
)
```

Rules:

- exactly the item equal to `Value` is rendered selected when present;
- if Value matches no Item, no radio item is selected; Flux does not invent a value;
- activating an enabled item invokes `OnChange(item.Value)`;
- Flux does not mutate application state;
- menu dismisses after successful activation;
- individual RadioItem has no callback;
- duplicate Values are invalid configuration and should be detected in debug/tests; first-match behavior must not become relied on.

## MenuButton

```go
type MenuButton struct {
    Key      Key
    Text     string
    Icon     Icon
    Disabled bool
    Menu     Menu
}

func (m MenuButton) Element() Element
```

Activation opens Menu anchored to the button through the popup system.

## ContextMenu

```go
type ContextMenu struct {
    Menu  Menu
    Child Element
}

func (c ContextMenu) Element() Element
```

Secondary-click/context-menu gesture opens the Menu anchored at the gesture position or semantic child anchor.

## Keyboard behavior

Required:

- Up/Down move among enabled focusable entries.
- Home/End jump to first/last eligible entry.
- Enter activates current entry.
- Right opens submenu where applicable.
- Left closes current submenu where applicable.
- Escape closes deepest menu level; root Escape dismisses all.
- displayed `Keys` do not by themselves register application shortcuts; shortcut registration belongs to the action/key-binding system.

## Mnemonics

Alt-letter mnemonic parsing/rendering is deferred. Do not overload ampersands or underscores in menu labels before a mnemonic design decision.

## Accessibility

Entries expose menu/menuitem/check/radio semantics, labels, checked/selected states, disabled states, hierarchy, and current focus.

## Required tests

- enabled/disabled activation
- checked Item does not self-toggle
- dismissal after activation
- focus restoration
- separator traversal skip
- nested submenu Escape behavior
- edge-aware placement
- RadioMenu selection
- typed OnChange delivery
- duplicate radio values rejected in debug/test path
- unmatched radio value produces no selected item
