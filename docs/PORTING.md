# Porting GPUI Concepts to Flux

GPUI is an architectural reference. Extract behavior and invariants; implement idiomatically in Go.

```text
GPUI App -> Flux App
AppContext -> Context
Entity<T> -> Entity[T]
Render -> View.Render
Element -> Element
AnyElement -> internal heterogeneous representation
Window -> Window
Scene -> internal Scene
Platform -> internal platform
TextSystem -> internal text
Action/Keymap -> semantic action/binding dispatch
Subscription -> lifetime mechanism
```

Preserve persistent entities, transient reconstruction, request-layout/prepaint/paint lifecycle, Scene, keyed interaction, dispatch tree, platform abstraction, frame-local allocation, headless testing.

Do not mechanically translate lifetimes, borrows, trait bounds, associated types, proc macros, Send/Sync, Future syntax, Arc/Rc, enum representation.

Use generational handles, explicit ownership, interfaces at behavior boundaries, normal Go concurrency, callbacks, structs, build tags, internal packages.

Workflow: inspect upstream subsystem, record invariants/behavior, ignore Rust syntax, design minimal Go API consistent with docs, implement headless first, test, then platform/GPU.
