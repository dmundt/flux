# Flux

Flux is a GPU-accelerated desktop UI framework for Go, architecturally inspired by Zed GPUI and initially styled around the Windows 11 Fluent design language.

Flux is an early design-stage project. The repository specifications are intended to be sufficient context for coding agents to implement Flux without relying on external chat history.

## Principles

- Idiomatic Go public API.
- Persistent application state; transient element trees.
- No virtual DOM.
- Layout -> prepaint -> paint -> renderer-independent scene -> GPU.
- One public `flux` package initially.
- Configurable controls are struct values converted explicitly to `Element`.
- Simple primitives use functions such as `Text`, `Row`, and `Column`.
- No fluent builders and no React-style `Props` types.
- Platform, renderer, layout implementation, scene, and text implementation remain under `internal/`.

## Specifications

Read in this order when implementing:

1. [DECISIONS.md](DECISIONS.md)
2. [API.md](API.md)
3. [CORE.md](CORE.md)
4. [DESIGN.md](DESIGN.md)
5. [LAYOUT.md](LAYOUT.md)
6. [THEME.md](THEME.md)
7. [INPUT.md](INPUT.md)
8. [TEXT.md](TEXT.md)
9. [COMPONENTS.md](COMPONENTS.md)
10. [MENU.md](MENU.md)
11. [DIALOG.md](DIALOG.md)
12. [PLATFORM.md](PLATFORM.md)
13. [PORTING.md](PORTING.md)
14. [ROADMAP.md](ROADMAP.md)
15. [AGENTS.md](AGENTS.md)

## Example direction

```go
type Counter struct {
    Count int
}

func (c *Counter) Render(cx *flux.Context) flux.Element {
    return flux.Column(
        flux.Text("Counter"),
        flux.Button{
            Text: "Increment",
            Kind: flux.ButtonAccent,
            OnClick: func() {
                c.Count++
                cx.Invalidate()
            },
        }.Element(),
    )
}
```

## Status

Pre-alpha, `v0`. Public API may change until the first stable release.
