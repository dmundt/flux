# Flux Agent Instructions

Before modifying code, read:

1. `DECISIONS.md`
2. `API.md`
3. `CORE.md`
4. `DESIGN.md`
5. `LAYOUT.md`
6. `THEME.md`
7. `INPUT.md`
8. `TEXT.md`
9. `COMPONENTS.md`
10. `MENU.md`
11. `DIALOG.md`
12. `PLATFORM.md`
13. `TESTING.md`
14. `PORTING.md`
15. `ROADMAP.md`

Specific subsystem docs govern details unless contradicting a higher-priority decision.

Rules: idiomatic Go; no mechanical Rust translation, fluent builders, Props types, unnecessary interfaces/reflection, undocumented public APIs, custom Futures, off-thread UI mutation, ignored errors, weakened tests, unrelated refactors, or undocumented permanent dependencies. Keep implementation under internal where appropriate.

Workflow: read specs/code/upstream behavior; identify invariants; state brief approach; make smallest coherent change; add tests; run gofmt, go vet ./..., go test ./..., and race tests where relevant; report files/results/limits.

Done means conforming to docs, idiomatic Go, tests passing, no unnecessary dependency/API, rendering changes respecting TESTING.md, and limitations documented.
