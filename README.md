# Flux

Flux is a GPU-accelerated desktop UI framework for Go, architecturally inspired by Zed GPUI and initially styled around the Windows 11 Fluent design language.

Flux is an early design-stage project. The current repository documents the architecture, public API, component model, porting rules, implementation roadmap, and AI-agent contract.

## Principles

- Idiomatic Go public API.
- Persistent application state; transient element trees.
- No virtual DOM.
- Layout -> prepaint -> paint -> renderer-independent scene -> GPU.
- One public `flux` package initially.
- Configurable controls are struct values.
- Simple primitives use functions such as `Text`, `Row`, and `Column`.
- No fluent builders and no React-style `Props` types.
- Platform, renderer, layout, scene, and text implementations remain under `internal/`.

## Example

```go
type Counter struct {
    Count int
}

func (c *Counter) Render(cx *flux.Context) flux.Element {
    return flux.Column(
        flux.Text("Counter"),
        flux.Text(strconv.Itoa(c.Count)),
        flux.Button{
            Text: "Increment",
            Kind: flux.ButtonAccent,
            OnClick: func() {
                c.Count++
                cx.Invalidate()
            },
        },
    )
}
```

## Specifications

- [DESIGN.md](DESIGN.md): architecture and invariants
- [API.md](API.md): public Go API
- [COMPONENTS.md](COMPONENTS.md): controls, menus, dialogs, and interaction
- [DECISIONS.md](DECISIONS.md): accepted and rejected design choices
- [PORTING.md](PORTING.md): GPUI-to-Flux semantic mapping
- [ROADMAP.md](ROADMAP.md): implementation phases
- [AGENTS.md](AGENTS.md): coding-agent instructions

## Status

Pre-alpha, `v0`. Public API may change until the first stable release.
