# Flux Agent Instructions

Flux is a GPU-accelerated Go desktop UI framework inspired by GPUI.

## Required reading

Before modifying code, read:

1. `DECISIONS.md`
2. `API.md`
3. `DESIGN.md`
4. `COMPONENTS.md`
5. `PORTING.md`
6. `ROADMAP.md`

Conflict priority follows the same order.

## Rules

- Preserve idiomatic Go.
- Do not mechanically translate Rust.
- Do not introduce fluent builders.
- Do not introduce React-style `Props` types.
- Prefer useful zero values.
- Avoid unnecessary interfaces and reflection.
- Do not expand exported API beyond `API.md` without updating the specification.
- Keep implementation details under `internal/`.
- Use ordinary Go structs for application state.
- Use ordinary funcs for callbacks.
- Use standard `context.Context` for cancellation where required.
- Do not introduce custom Promise/Future abstractions.
- Do not mutate UI state off the UI thread.
- Do not silently ignore errors.
- Do not weaken or delete tests merely to pass a change.
- Do not combine unrelated refactors with a scoped task.

## Workflow

For every task:

1. Read relevant specifications.
2. Inspect existing implementation.
3. Inspect the relevant upstream GPUI subsystem when porting behavior.
4. Identify behavior and invariants, not Rust syntax.
5. State a brief implementation approach.
6. Make the smallest coherent change.
7. Add or update tests.
8. Run `gofmt` on modified Go files.
9. Run `go vet ./...`.
10. Run `go test ./...`.
11. Run `go test -race ./...` where concurrency is relevant.
12. Report changed files, validation results, and known limitations.

## Definition of done

- fits `DESIGN.md`
- does not contradict `DECISIONS.md`
- exported API matches `API.md`
- idiomatic Go
- tests cover new behavior
- formatting, tests, and vet pass
- no unnecessary dependency
- no unrelated public API
- remaining limitations documented
