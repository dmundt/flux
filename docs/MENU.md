# Flux Menu Specification v0.1

Menus are declarative popup-managed data. Ordinary menus are heterogeneous; typed radio groups preserve value type.

## Entries

```go
type MenuEntry interface { menuEntry() }
type Menu []MenuEntry
type Item struct { Text string; Icon Icon; Keys KeyBinding; Checked, Disabled bool; Do func() }
func Separator() MenuEntry
func Submenu(text string, items ...MenuEntry) MenuEntry
```

MenuEntry is sealed in v0. Disabled Item does nothing. Enabled Item invokes Do and dismisses the stack. Checked is controlled presentation state; Flux does not self-toggle. Separators are skipped. Submenus preserve ancestors, close siblings, support deepest-first Escape, keyboard direction, and edge-aware placement.

## Typed radio menu

```go
type RadioItem[T comparable] struct { Value T; Text string; Icon Icon; Disabled bool }
type RadioMenu[T comparable] struct { Value T; Items []RadioItem[T]; Disabled bool; OnChange func(T) }
func (r RadioMenu[T]) Entry() MenuEntry
```

Matching Value is selected. Unmatched Value selects none. Activation calls group OnChange without mutating application state, then dismisses. Duplicate values are invalid. Individual items have no callbacks.

## MenuButton and ContextMenu

```go
type MenuButton struct { Key Key; Text string; Icon Icon; Disabled bool; Menu Menu }
func (m MenuButton) Element() Element
type ContextMenu struct { Menu Menu; Child Element }
func (c ContextMenu) Element() Element
```

## Keyboard/accessibility

Up/Down, Home/End, Enter, Left/Right submenu, Escape. Displayed Keys do not register shortcuts. Mnemonics deferred. Expose menu/item/check/radio semantics, labels, state, hierarchy, focus.

## Required tests

Activation/disabled, checked control, dismissal/restoration, separator skip, nested Escape, placement, typed radio delivery, duplicate/unmatched values.
