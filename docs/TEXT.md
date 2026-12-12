# Flux Text and TextInput Specification v0.1

Application strings are UTF-8. UTF-16 remains at platform boundaries.

## Index model

```go
type TextRange struct { Start, End int }
```

Ranges use UTF-8 byte offsets, aligned to rune boundaries; user cursor/edit behavior snaps to grapheme boundaries. Windows UTF-16 conversion is centralized. Selection is half-open; caret has equal endpoints.

## TextState and TextInput

```go
type TextState struct { /* private */ }
func (s *TextState) Text() string
func (s *TextState) SetText(string)
func (s *TextState) SelectAll()
func (s *TextState) Selection() TextRange
func (s *TextState) SetSelection(TextRange) error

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

Zero state is empty/caret zero. Newlines normalize to `\n`. OnChange follows committed text mutation, not selection/provisional composition. Single-line Enter submits; multiline Enter inserts newline. ReadOnly permits selection/copy; Disabled is not focusable/editable.

Password stores clear text internally but paints obscured glyphs and follows secure platform/accessibility behavior; copy disabled by default.

## IME and shaping

Composition tracks marked/replacement ranges, provisional text, caret/selection. Commit produces semantic mutation; cancel reconciles committed state. Undo history belongs to TextState.

Shaping supports fallback, bidi, script shaping, grapheme/line segmentation, visual mapping, glyph runs, renderer-independent measurement. Never assume scalar equals glyph.

## Required tests

UTF-8 boundaries, graphemes/emoji/combining marks, invalid ranges, selection, bidi, newline normalization, UTF-8/UTF-16 conversion, IME lifecycle, callbacks, submit/multiline, password leakage protections.
