# Lipik Layout Format (.lipiklayout)

Made by Lipik Studio's Layout maker. Fixed layouts only — no phonetic.

## Container
`LPKL1` magic + version byte `1` + 12-byte random nonce +
AES-256-GCM ciphertext of UTF-8 JSON. Same seal approach and key as
`.lipiktheme` (see THEME-FORMAT.md), distinct magic so the two file
types can never be confused. Plain JSON is not a valid layout file.

## JSON
- `format`: `"lipik-layout"`, `schemaVersion`: `1`
- `name` (≤40 chars) — the name the user gives; it shows on the
  preview board spacebar in the maker and must show on the
  spacebar in the app too. `author` (≤40, may be empty),
  `generator`: `"Made with Lipik Studio"`
- `language`: `bn|en|chakma|marma|mro|sylheti|hi|ar|ur|sat|mni|ckb|zgh|sd|ps|pnb|as|brx|mai|or|pa|ug|ku`
- `binding`: `bn-fixed|en-fixed|none`
- `direction`: `ltr|rtl`
- `heightDp`: always `200` (the maker has no height option; the
  app's own height setting is final)
- `shiftKey`: boolean, `numberRow`: boolean
  (number row never appears on a 5-row layout)
- `rows`: 3–5 letter rows, 5–12 keys per row.
- `symbols`: 3–5 symbol-board rows, 5–12 keys per row, same key
  shape. The symbols board is fully editable in the maker.
- `symbols2`: the second symbols board (the `=<\` page), same
  shape and limits, also fully editable.
- `bottom`: exactly 2 editable punctuation keys (left of globe,
  right of spacebar). Spacebar, Enter, globe and the symbols key
  stay app-owned and are never in the file.
- Key: `{out, shift?, popup?}` — `out` is both the label and what
  the key types (no separate output field). Label ≤4 graphemes,
  shift ≤4 graphemes (may be absent/empty), popup ≤10 items,
  each ≤4 graphemes.

## Validation (app, later)
Strict: wrong types/ranges reject the whole file; unknown fields
ignored; newer schemaVersion rejected with an update message.
Encryption is obfuscation, not trust — validate everything.
