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
  shape. Default is the app's own symbol board for the layout's
  language: localized digits row (the `% \ | = [ ] < > { }` row is
  carried as digit popups, exactly as the app does when the number
  row is off; with the number row on the app shows both rows),
  `@ # <currency> _ & - + ( ) /`, then `* " ' : ; ! ?` with the
  app-owned `=<\` key at the left of that row and backspace at the
  right. Arabic/Urdu-family languages default to the app's Arabic
  symbol board (`٬ ٫ <currency> _ & - + ( )`, `* « » : ؛ ! ؟`).
  Currency key follows the app's per-language currency. Fully
  editable in the maker.
- `symbols2`: the second symbols board (the `=<\` page), same
  shape and limits, also fully editable. Default is the app's:
  `~ \` | • √ π ÷ × ¶ ∆`, the currency popup keys then
  `^ ° = { }`, then `\ © ® ™ % [ ]` with app-owned `?123` at the
  left of that row. Bottom row on both symbol boards is app-owned:
  ABC, comma (or `<` on symbols2), numpad key, spacebar (layout
  name), period (or `>` on symbols2), Enter.
- `bottom`: exactly 2 editable punctuation keys (left of globe,
  right of spacebar). Spacebar, Enter, globe and the symbols key
  stay app-owned and are never in the file.
- Key: `{out, shift?, popup?}` — `out` is both the label and what
  the key types (no separate output field). Label ≤4 graphemes,
  shift ≤4 graphemes (may be absent/empty), popup ≤14 items,
  each ≤4 graphemes.

## Validation (app, later)
Strict: wrong types/ranges reject the whole file; unknown fields
ignored; newer schemaVersion rejected with an update message.
Encryption is obfuscation, not trust — validate everything.

## Foreign format import (page only, 2026-12-22)

The maker's Open file also accepts other layout formats and converts
them into the maker for checking/editing; Download always writes the
sealed `.lipiklayout` above. Accepted: generic JSON (`rows`/`keys`/
`layout` arrays of strings or `{out|label|keyLabel|text|value|code,
shift, popup}` objects), Android/HeliBoard-style keyboard XML
(`Row`/`Key` with `keyLabel`/`codes`/`popupCharacters`), and
CSV/TSV/plain text (one row per line). Maker limits apply on import
(first 5 rows, first 12 keys per row; shift/delete/space/enter/
symbols/globe cells dropped as app-owned). Excel `.xlsx` is not
accepted. No app change needed for this.
