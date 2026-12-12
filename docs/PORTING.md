# Porting GPUI Concepts to Flux

## Objective

GPUI is an architectural reference. Extract behavior and invariants; implement them idiomatically in Go.

```text
GPUI App              -> Flux App
AppContext            -> Context
Entity<T>             -> Entity[T]
Render                -> View.Render
Element               -> Element
AnyElement            -> internal type-erased representation
Window                -> Window
Scene                 -> internal Scene
Platform              -> internal platform
TextSystem            -> internal text subsystem
Action/Keymap         -> semantic actions and key dispatch
Subscription          -> subscription/lifetime mechanism
```

Preserve persistent entities, transient element reconstruction, layout/prepaint/paint lifecycle, renderer-independent scenes, keyed interaction, focus/action dispatch, platform abstraction, frame-local allocation, and headless testing.

Do not mechanically translate Rust lifetimes, borrowing, trait bounds, associated types, proc macros, Send/Sync, Future syntax, Arc/Rc, or enums.

Use generational handles, explicit ownership, small interfaces, goroutines/channels/context, callbacks, structs, build tags, and internal packages.

## Workflow

1. Read relevant GPUI subsystem.
2. Record lifecycle, invariants, errors, observable behavior.
3. Ignore Rust-specific syntax/ownership expression.
4. Design smallest Go API consistent with `API.md`.
5. Implement against headless abstractions first.
6. Add invariant/behavior/regression tests.
7. Add platform/GPU only after core semantics pass.

Non-goals: source compatibility, identical type-system guarantees, identical package structure, or copying quirks without behavioral value.
