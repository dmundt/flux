# Flux

Flux is a GPU-accelerated desktop UI framework for Go, architecturally inspired by Zed GPUI and initially styled around Windows 11 Fluent design.

Flux is pre-alpha. Repository specifications are intended to give coding agents sufficient context without external chat history.

## Principles

- idiomatic Go API
- persistent application state, transient element trees
- no virtual DOM
- layout -> prepaint -> paint -> renderer-independent Scene -> GPU
- one public `flux` package initially
- configurable controls are struct values with explicit `Element()` conversion
- simple primitives use `Text`, `Row`, `Column`, `Spacer`
- no fluent builders or React-style Props
- platform/render/layout/scene/text implementation under `internal/`
- deterministic headless PNG golden testing

## Documentation

- [Design decisions](docs/DECISIONS.md)
- [Public API](docs/API.md)
- [Core runtime](docs/CORE.md)
- [Architecture](docs/DESIGN.md)
- [Layout](docs/LAYOUT.md)
- [Theme](docs/THEME.md)
- [Input and focus](docs/INPUT.md)
- [Text](docs/TEXT.md)
- [Components](docs/COMPONENTS.md)
- [Menus](docs/MENU.md)
- [Dialogs](docs/DIALOG.md)
- [Platform](docs/PLATFORM.md)
- [Golden testing](docs/TESTING.md)
- [GPUI porting](docs/PORTING.md)
- [Roadmap](docs/ROADMAP.md)
- [Agent instructions](docs/AGENTS.md)

## Example direction

```go
func (c *Counter) Render(cx *flux.Context) flux.Element {
    return flux.Column(
        flux.Text("Counter"),
        flux.Button{Text: "Increment", Kind: flux.ButtonAccent, OnClick: func() {
            c.Count++
            cx.Invalidate()
        }}.Element(),
    )
}
```
