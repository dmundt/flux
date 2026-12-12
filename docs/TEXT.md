# Flux Text and TextInput Specification v0.1

Application strings are UTF-8. UTF-16 indices stay at platform boundaries.

```go
type TextRange struct { Start, End int }
```

Offsets are UTF-8 byte positions aligned to rune boundaries; user cursor operations snap to graphemes. Windows UTF-16 converts at IME boundary. Ranges are half-open.

```go
type TextState struct { /* private */ }
func (s *TextState) Text() string
func (s *TextState) SetText(string)
func (s *TextState) SelectAll()
func (s *TextState) Selection() TextRange
func (s *TextState) SetSelection(TextRange) error
```

Zero value is valid empty text/caret 0. State owns text, selection, caret affinity, composition, later undo/redo.

Cursor/backspace/delete use grapheme clusters; word navigation uses Unicode boundaries. Multiline line endings normalize to `\n`.

```go
type TextInput struct {
    Key Key
    State *TextState
    Placeholder string
    ReadOnly, Disabled, Multiline, Password bool
    OnChange func(string)
    OnSubmit func(string)
}
func (t TextInput) Element() Element
```

OnChange fires after committed text mutation, not selection-only/provisional composition. Single-line Enter submits when not consumed by IME; multiline inserts newline. ReadOnly permits selection/copy; Disabled not focusable/editable.

Password stores actual text but paints obscured glyphs, follows secure accessibility, and disables copy by default.

IME state includes marked/replacement ranges, provisional text, caret/selection. Commit mutates/calls OnChange; cancellation reconciles committed state.

Undo/redo belongs to TextState. Shaping supports fallback, bidi, script shaping, grapheme/line segmentation, logical/visual mapping, glyph runs, backend-independent measurement.
