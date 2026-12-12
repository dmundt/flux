# Flux

Flux is a GPU-accelerated desktop UI framework for Go, architecturally inspired by Zed's GPUI and initially targeting a Windows 11 Fluent-style visual language.

## Status

Flux is in specification and early implementation planning. The public API is unstable until v1.

## Core model

```text
Persistent application state
          |
          v
     View.Render()
          |
          v
Transient Element tree
          |
          v
Layout -> Prepaint -> Paint -> Scene -> GPU
```

Flux is not a mechanical Rust-to-Go translation, a React clone, a virtual DOM framework, an HTML/CSS renderer, or a WinUI wrapper.

## Design documents

Read these before implementation:

1. [DECISIONS.md](DECISIONS.md)
2. [API.md](API.md)
3. [DESIGN.md](DESIGN.md)
4. [COMPONENTS.md](COMPONENTS.md)
5. [PORTING.md](PORTING.md)
6. [ROADMAP.md](ROADMAP.md)
7. [AGENTS.md](AGENTS.md)

## API direction

```go
type Counter struct {
    Count int
}

func (c *Counter) Render(cx *flux.Context) flux.Element {
    return flux.Column(
        flux.Text("Counter"),
        flux.Button{
            Text: "Increment",
            OnClick: func() {
                c.Count++
                cx.Invalidate()
            },
        },
    )
}
```

## Design principles

- State is persistent; elements are transient.
- Views describe UI; elements perform frame work.
- Scene describes drawing; renderers execute scenes.
- Simple primitives are functions; configurable controls are structs.
- Semantic state belongs to the application; interaction state belongs to Flux.
- Menus are declarative; dialogs are window-managed.
- GPUI provides architectural lessons, not a Rust API that Go must imitate.

## Initial target

- Go
- Windows first
- GPU rendering
- Headless tests
- Fluent light/dark themes
- Mica integration
- Keyboard, focus, IME, accessibility

## License

License to be selected before implementation or external contributions begin.
