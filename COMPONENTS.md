# Flux Component Specification v0.1

## Model

Components compose layout, text, interaction, theme, accessibility, and scene primitives. They are not renderer objects. Semantic values are controlled by application state; ephemeral hover/pressed/focus state belongs to Flux.

## Button

```go
flux.Button{
    Text: "Save",
    Kind: flux.ButtonAccent,
    OnClick: save,
}
```

States: normal, hover, pressed, focused, disabled. `OnClick` has no event argument because semantic buttons generally do not need pointer details.

## IconButton and Tooltip

```go
flux.Tooltip{
    Text: "Refresh",
    Child: flux.IconButton{
        Icon: flux.IconRefresh,
        Label: "Refresh",
        OnClick: refresh,
    },
}
```

`Label` supplies accessible identity. Tooltip is composition, not a field repeated on every control.

## Checkbox

```go
flux.Checkbox{
    Text: "Automatically save",
    Checked: model.AutoSave,
    OnChange: func(v bool) {
        model.AutoSave = v
        cx.Invalidate()
    },
}
```

## Switch

```go
flux.Switch{
    Text: "Dark mode",
    Checked: model.DarkMode,
    OnChange: func(v bool) {
        model.DarkMode = v
        cx.Invalidate()
    },
}
```

## RadioGroup

```go
flux.RadioGroup[Theme]{
    Value: model.Theme,
    Options: []flux.RadioOption[Theme]{
        {Value: ThemeSystem, Text: "System"},
        {Value: ThemeLight, Text: "Light"},
        {Value: ThemeDark, Text: "Dark"},
    },
    OnChange: func(v Theme) {
        model.Theme = v
        cx.Invalidate()
    },
}
```

## TextInput

`TextState` owns text, selection, caret, and IME composition. The semantic value remains readable/settable through methods.

```go
type Search struct {
    Query flux.TextState
}

flux.TextInput{
    State: &s.Query,
    Placeholder: "Search",
    OnChange: s.search,
    OnSubmit: s.openFirst,
}
```

## Menu entries

Menus are heterogeneous declarative data.

```go
type Menu []MenuEntry

type Item struct {
    Text     string
    Icon     Icon
    Keys     KeyBinding
    Checked  bool
    Disabled bool
    Do       func()
}

func Submenu(text string, items ...MenuEntry) MenuEntry
func Separator() MenuEntry
```

Example:

```go
flux.Menu{
    flux.Submenu("File",
        flux.Item{Text: "Open...", Keys: "Ctrl+O", Do: open},
        flux.Separator(),
        flux.Item{Text: "Exit", Do: quit},
    ),
}
```

`Item.Checked` is an independent toggle/check command, not a radio group.

## Typed radio menu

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

Example:

```go
flux.RadioMenu[Theme]{
    Value: model.Theme,
    Items: []flux.RadioItem[Theme]{
        {Value: ThemeSystem, Text: "System"},
        {Value: ThemeLight, Text: "Light"},
        {Value: ThemeDark, Text: "Dark"},
    },
    OnChange: func(v Theme) {
        model.Theme = v
        cx.Invalidate()
    },
}
```

Do not use string group IDs or per-item callbacks. `OnChange(T)` owns group semantics.

## MenuButton

```go
type MenuButton struct {
    Text     string
    Icon     Icon
    Disabled bool
    Menu     Menu
}
```

## ContextMenu

```go
flux.ContextMenu{
    Menu: flux.Menu{
        flux.Item{Text: "Open", Do: open},
        flux.Item{Text: "Rename", Do: rename},
        flux.Separator(),
        flux.Item{Text: "Delete", Do: remove},
    },
    Child: fileRow,
}
```

## Popup foundation

Menus, tooltips, combo boxes, and flyouts share one placement/focus/dismissal system.

```go
type Popup struct {
    Anchor    Key
    Placement Placement
    Modal     bool
    Content   Element
    OnDismiss func()
}
```

Responsibilities: screen-edge collision, focus scopes, dismissal, Escape, click-outside behavior, z-order, transient presentation.

## Dialogs

Dialogs are Context/window-managed overlays, not inline content.

```go
type Dialog struct {
    Title     string
    Content   Element
    Primary   DialogAction
    Secondary DialogAction
    Cancel    DialogAction
}

type DialogAction struct {
    Text string
    Kind ButtonKind
    Do   func()
}
```

Example:

```go
cx.ShowDialog(flux.Dialog{
    Title: "Delete project?",
    Content: flux.Text("This action cannot be undone."),
    Primary: flux.DialogAction{
        Text: "Delete",
        Kind: flux.ButtonAccent,
        Do: func() {
            deleteProject()
            cx.CloseDialog()
        },
    },
    Cancel: flux.DialogAction{Text: "Cancel"},
})
```

Dialog system owns modal input, focus trapping, default action, Escape/cancel behavior, and focus restoration.

## Component priority

1. Text, TextBlock, Row, Column, Spacer.
2. Button, IconButton, Checkbox, Switch, RadioGroup, Slider, Progress.
3. TextInput.
4. Scroll and List.
5. Tooltip, Popup, Menu, RadioMenu, ContextMenu, Dialog.
6. Tabs, navigation, toolbar, breadcrumbs, split panes, tree.
