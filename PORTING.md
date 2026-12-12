# Porting GPUI Concepts to Flux

## Objective

GPUI is an architectural reference. Extract behavior and invariants; implement them idiomatically in Go.

## Semantic mapping

```text
GPUI                     Flux
App                      App
AppContext               Context
Entity<T>                Entity[T]
Render                   View.Render
Element                  Element
AnyElement               internal heterogeneous element representation
Window                   Window
Scene                    internal Scene
Platform                 internal platform
PlatformWindow           internal platform window
TextSystem               internal text subsystem
Action                   semantic action system
Keymap                    key binding/action dispatch
Subscription              subscription/lifetime mechanism
```

## Preserve

- persistent entities
- transient element reconstruction
- request-layout -> prepaint -> paint lifecycle
- renderer-independent scenes
- stable keyed interaction state
- focus/action dispatch tree
- explicit platform abstraction
- efficient frame-local allocation
- headless testing

## Do not translate mechanically

- Rust lifetimes
- borrow semantics
- trait bounds
- associated types
- procedural macros
- `Send`/`Sync` type machinery
- Rust Future syntax
- `Arc`/`Rc` usage
- enum representation

## Go equivalents

- generational typed entity handles
- explicit ownership documentation
- interfaces only at behavior boundaries
- goroutines/channels/standard context
- function callbacks
- struct configuration
- build tags for platform code
- internal packages for unstable machinery

## Porting workflow

1. Read the relevant GPUI subsystem.
2. Record lifecycle, invariants, errors, and observable behavior.
3. Ignore source syntax and Rust-specific ownership expression.
4. Design the smallest idiomatic Go API consistent with `API.md`.
5. Implement against headless abstractions first.
6. Add invariant, behavior, and regression tests.
7. Add platform/GPU implementation only after core semantics pass.

## Non-goals

- source compatibility
- identical Rust type-system guarantees
- identical package/module structure
- copying private implementation quirks without behavioral value
