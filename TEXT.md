# Flux Text and TextInput Specification v0.1

## Principle

Application strings are Go UTF-8 strings. Internal platform APIs may require UTF-16, but UTF-16 indices must not leak into ordinary application-facing text APIs.

## Index model

Flux uses UTF-8 byte offsets for internal/public text ranges unless a specific API explicitly states otherwise.

```go
type TextRange struct {
    Start int
    End   int
}
```

Rules:

- offsets are byte positions in the associated UTF-8 string;
- valid ranges must align to UTF-8 rune boundaries;
- selection/caret editing operations further snap to grapheme boundaries where user-visible cursor behavior requires it;
- Windows UTF-16 ranges are converted only at the platform IME boundary;
- invalid external ranges are rejected/clamped centrally before mutation.

## TextState

```go
type TextState struct {
    // private text/editing state
}

func (s *TextState) Text() string
func (s *TextState) SetText(string)
func (s *TextState) SelectAll()
func (s *TextState) Selection() TextRange
func (s *TextState) SetSelection(TextRange) error
```

Zero value is valid empty text with caret at byte offset 0.

Persistent state contains:

- UTF-8 text
- selection
- caret affinity where required
- active composition range/text
- undo/redo history when implemented

## Grapheme behavior

User cursor movement, backspace/delete, and selection expansion operate on grapheme clusters, not arbitrary bytes. Word navigation uses Unicode word boundaries appropriate to the text subsystem.

## Newlines

Internal multiline text normalizes line endings to `\n`. Platform clipboard/IME adapters translate platform line endings at boundaries where required.

## TextInput

```go
type TextInput struct {
    Key         Key
    State       *TextState
    Placeholder string
    ReadOnly    bool
    Disabled    bool
    Multiline   bool
    Password    bool
    OnChange    func(string)
    OnSubmit    func(string)
}

func (t TextInput) Element() Element
```

Behavior:

- `OnChange` fires after a committed semantic text mutation.
- selection-only changes do not call `OnChange`.
- active IME marked/composition updates are represented internally; callback behavior must distinguish provisional composition from committed text so application logic is not spammed with unstable values.
- single-line Enter invokes `OnSubmit` when non-nil and not consumed by IME.
- multiline Enter inserts newline unless an explicit future command changes behavior.
- ReadOnly permits selection/copy but not mutation.
- Disabled is not focusable/editable.

## Password mode

- stores actual text in `TextState`;
- paints obscured glyphs;
- accessibility/platform exposure follows secure-text conventions of the backend;
- copy behavior defaults to disabled for selected password content unless a later explicit policy changes it.

## Selection

Selection uses half-open range `[Start, End)`. A caret is `Start == End`.

Pointer selection, Shift+keyboard extension, word selection, and SelectAll operate through TextState editing commands.

## IME composition

Internal composition state includes:

- marked range
- replacement range
- provisional text
- caret/selection within composition

Platform adapters convert between native index units and UTF-8 byte offsets.

Composition commit produces a semantic mutation and `OnChange`. Cancellation restores/reconciles the pre-composition committed state according to platform semantics.

## Undo/redo

Deferred until basic editing works, but ownership is fixed: undo/redo history belongs to `TextState`, not App-global state. Related edits may be coalesced according to editor conventions.

## Shaping

Text rendering abstraction must support:

- font fallback
- bidi text
- script shaping
- grapheme and line segmentation
- logical-to-visual glyph mapping
- glyph runs
- measurement independent of GPU backend

No control may assume one Unicode scalar equals one glyph.

## Required tests

- ASCII and multi-byte UTF-8
- byte/rune/grapheme boundaries
- invalid range rejection
- selection half-open semantics
- combining marks
- emoji graphemes
- RTL/bidi shaping fixtures
- newline normalization
- UTF-8 <-> UTF-16 range conversion
- IME provisional/commit/cancel
- OnChange timing
- single-line submit
- multiline newline
- password rendering does not expose clear text to Scene glyph labels/diagnostic output where avoidable
