# Flux Menu Specification v0.1

Menus are declarative popup-managed data. MenuEntry is sealed.

```go
type MenuEntry interface { menuEntry() }
type Menu []MenuEntry

type Item struct { Text string; Icon Icon; Keys KeyBinding; Checked, Disabled bool; Do func() }
func Separator() MenuEntry
func Submenu(text string, items ...MenuEntry) MenuEntry
```

Enabled Item invokes Do then dismisses; Checked is application-controlled and does not self-toggle. Separators are skipped. Submenus preserve ancestors, close siblings, Escape closes deepest, and placement may invert at screen edges.

## RadioMenu

```go
type RadioItem[T comparable] struct { Value T; Text string; Icon Icon; Disabled bool }
type RadioMenu[T comparable] struct { Value T; Items []RadioItem[T]; Disabled bool; OnChange func(T) }
func (r RadioMenu[T]) Entry() MenuEntry
```

Exactly matching value selected; unmatched means none; activation calls OnChange and dismisses; no per-item callbacks; duplicate values invalid.

## MenuButton/ContextMenu

```go
type MenuButton struct { Key Key; Text string; Icon Icon; Disabled bool; Menu Menu }
func (m MenuButton) Element() Element

type ContextMenu struct { Menu Menu; Child Element }
func (c ContextMenu) Element() Element
```

## Keyboard/accessibility

Up/Down, Home/End, Enter, Right/Left submenu, Escape. Displayed Keys do not register shortcuts. Mnemonics deferred. Expose menuitem/check/radio semantics and hierarchy.
