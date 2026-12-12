# Flux Agent Instructions

Flux is a GPU-accelerated Go desktop UI framework inspired by GPUI.

## Required reading

Before modifying code, read:

1. `docs/DECISIONS.md`
2. `docs/API.md`
3. `docs/CORE.md`
4. `docs/DESIGN.md`
5. `docs/LAYOUT.md`
6. `docs/THEME.md`
7. `docs/INPUT.md`
8. `docs/TEXT.md`
9. `docs/COMPONENTS.md`
10. `docs/MENU.md`
11. `docs/DIALOG.md`
12. `docs/PLATFORM.md`
13. `docs/TESTING.md`
14. `docs/PORTING.md`
15. `docs/ROADMAP.md`

Conflict priority follows this order. More specific subsystem specs govern details unless they contradict a higher-priority decision.

## Rules

- Preserve idiomatic Go.
- Do not mechanically translate Rust.
- No fluent builders or React-style Props.
- Prefer useful zero values.
- Avoid unnecessary interfaces/reflection.
- Update specs and API before expanding exported API.
- Keep implementation under internal where specified.
- Use ordinary structs/functions and standard context.
- No custom Promise/Future without decision.
- UI mutation stays on UI thread.
- Do not ignore errors, weaken tests, combine unrelated refactors, or add permanent dependencies without documented decision.

## Workflow

Read specs; inspect code/upstream GPUI as relevant; identify behavior/invariants; state approach; make smallest coherent change; add tests; run gofmt, go vet ./..., go test ./..., and race tests where relevant; report files/results/limitations.

## Definition of done

Fits docs, matches public API, idiomatic Go, tests cover behavior, formatting/tests/vet pass, no unnecessary dependency/public API, limitations documented.
