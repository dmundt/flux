# Flux Component Specification v0.1

Components compose layout, text, interaction, theme, accessibility, and scene primitives. Semantic values are controlled by application state; hover/pressed/focus belongs to Flux.

## Basic controls

```go
flux.Button{Text: "Save", Kind: flux.ButtonAccent, OnClick: save}.Element()
flux.Checkbox{Text: "Automatically save", Checked: model.AutoSave, OnChange: setAutoSave}.Element()
flux.Switch{Text: "Dark mode", Checked: model.DarkMode, OnChange: setDarkMode}.Element()
```

Button states: normal, hover, pressed, focused, disabled. Semantic Button OnClick has no pointer event parameter.

## IconButton and Tooltip

```go
flux.Tooltip{Text: "Refresh", Child: flux.IconButton{Icon: flux.IconRefresh, Label: "Refresh", OnClick: refresh}.Element()}.Element()
```

Label is accessible identity. Tooltip uses composition.

## RadioGroup

```go
flux.RadioGroup[Theme]{
    Value: model.Theme,
    Options: []flux.RadioOption[Theme]{{Value: ThemeSystem, Text: "System"}, {Value: ThemeLight, Text: "Light"}, {Value: ThemeDark, Text: "Dark"}},
    OnChange: setTheme,
}.Element()
```

## TextInput

TextState owns text, selection, caret, and composition.

```go
flux.TextInput{State: &s.Query, Placeholder: "Search", OnChange: s.search, OnSubmit: s.openFirst}.Element()
```

## Menus and dialogs

Menus are heterogeneous declarative data. Typed radio menus use `RadioMenu[T].Entry()`. MenuButton and ContextMenu use the shared popup system. Dialogs are Context/window-managed overlays with modal focus and restoration. See `MENU.md` and `DIALOG.md`.

## Component priority

1. Text, TextBlock, Row, Column, Spacer.
2. Button, IconButton, Checkbox, Switch, RadioGroup, Slider, Progress.
3. TextInput.
4. Scroll and List.
5. Tooltip, Popup, Menu, RadioMenu, ContextMenu, Dialog.
6. Tabs, navigation, toolbar, breadcrumbs, split panes, tree.
