# Lipik Theme Format (.lipiktheme) — Contract v1

This document is the contract between **Lipik Studio** (web page, `index.html`)
and the **Lipik Privacy Keyboard** app importer. Both sides must implement it
identically so a theme made on the page looks exactly the same in the app
(WYSIWYG). Any change here requires a `schemaVersion` bump.

## File

- Extension: `.lipiktheme`
- Content: **encrypted binary only** (since 2026-12-19). A plain-text
  JSON file is NOT a valid `.lipiktheme` — exporters must never write
  one and the app importer must reject one (no legacy plain files).
  Byte layout, in order:
  1. Magic: ASCII `LPKT1` (5 bytes).
  2. Version byte: `1` (1 byte). Any other value rejects the file.
  3. Nonce: 12 random bytes, fresh for every export (never reused).
  4. Ciphertext + tag: AES-256-GCM encryption of the UTF-8 JSON
     described below, with the 16-byte GCM authentication tag appended
     after the ciphertext (WebCrypto / Android `AES/GCM/NoPadding`
     default layout). No additional authenticated data.
- The 256-bit key is shared by Lipik Studio and the app importer and
  is never written in this document or in the theme file. Decryption
  or tag-verification failure rejects the whole file.
- The decrypted plaintext is UTF-8 JSON, one object. No code, no
  external references. Everything below describes that JSON.
- Sealed text forms (page only, since 2026-12-20): "Copy code"
  emits `LPKT1.` + base64url of the exact sealed bytes above, and
  "Copy share link" puts base64url of the same sealed bytes in the
  `#t=` URL fragment (photo fields nulled, as before). The page
  opens only these sealed forms for paste/share; plain JSON paste
  and old plain share links are rejected. The app does not consume
  copy codes or share links, so no app change is needed.
- Hard caps (importer must reject above these, never crash):
  - Whole file ≤ 900 KB.
  - Background image decoded bytes ≤ 512,000 (500 KB).
  - Spacebar image decoded bytes ≤ 102,400 (100 KB).
  - `painted` and `labelPainted` entries ≤ 200 each per variant; each key ≤ 60 chars.
  - `name`, `author` ≤ 40 chars (truncate, do not reject). `name` is
    trimmed on import; a name that is empty after trimming (missing,
    `""`, or spaces only) imports as the importer's default theme name
    ("Imported theme" on the page).

## Top-level fields

| Field | Type | Meaning |
|---|---|---|
| `format` | string | Always `"lipik-theme"`. Reject if present and different. |
| `schemaVersion` | number | `1`. Reject any other value. |
| `generator` | string | Attribution, always `"Made with Lipik Studio"` when written by Lipik Studio. Optional on import (older files may lack it); if present it must be a string ≤ 80 chars, otherwise reject. Importers ignore its value; re-export from Lipik Studio writes it again, so export → import → export keeps it. |
| `name` | string | Theme name shown in the app theme list. |
| `author` | string | Creator name, may be empty. Non-string rejects the file; longer than 40 chars truncates. Shown in the import preview and theme list ("by <author>") when non-empty. |
| `font` | string | Letter font, shared by both variants (see Font). |
| `numberRow` | boolean | Show the 1–0 row above the letters (see Number row). |
| `fontScale` | number | Always `1` when written by Lipik Studio (see Font). Letter size is app-controlled, never theme-controlled. |
| `showHints` | boolean | Show small corner hints on keys (see Font). |
| `uppercase` | boolean | English letters in capitals (see Font). |
| `snowCap` | boolean | White snow cap band on every key face (see Font). |
| `iconStyle` | string | One of `material`, `holo`, `rounded` — the app's exact icon sets (see Icon style). |
| `suggestedStyle` | string | One of `flat`, `bordered`, `rounded`, `mechanical`. **Information only** — import must never change the user's style, key shape/size, keyboard height, or any setting. Mechanical themes are **built-in only** in the app (no import option for that style), so Lipik Studio offers no Download while Mechanical is the selected style; files it exports carry `flat`, `bordered` or `rounded` here. Older files may still say `mechanical`. |
| `colors` | object | Day variant colours (mirror of `variants.day.colors`, for simple readers). |
| `gradient` | boolean | Day variant gradient on/off (mirror). |
| `angle` | number 0–360 | Day variant gradient angle (mirror). |
| `painted` | object | Day variant per-key colours (mirror). |
| `special` | object | Day variant special-key colours (mirror, see Variant). |
| `textExplicit` | boolean | Day variant label-ink mode (mirror, see Variant). |
| `hintExplicit` | boolean | Day variant hint-ink mode (mirror, see Variant). |
| `labelPainted` | object | Day variant per-key label colours (mirror, see Variant). |
| `pattern` | object \| null | Day variant board pattern (mirror, see Variant). |
| `blur` | number 0–80 | Blur under keys (see Blur & glass). |
| `glass` | number 0–100 | Key glass sheen + backdrop blur (see Blur & glass). |
| `keyRoundness` | number 0–300 | Key corner radius scale, 100 = style default (see Key roundness). |
| `specialOpacity` | object | Per-special-key opacity `{space, enter, symbols, shift, backspace}`, each 0–100 or `null` (see Key opacity). **App support needed** for the per-key values; older apps ignore it and use `specialKeyOpacity`/`keyOpacity`. |
| `styleSliders` | object | Per-key-style slider values `{flat, bordered, rounded, mechanical}` (see Per-style sliders). **App support needed**; older apps ignore it and use the top-level values. |
| `boardOpacity` | number 0–100 | Whole board background opacity, literal alpha (see Board opacity). **App support needed**; older apps ignore it. |
| `stripBrightness` | number 0–100 | Strip area brightness vs board when a background photo shows through, 50 = half as bright (see Strip brightness). **App support needed**; older apps ignore it. |
| `spacebar` | object \| null | Spacebar photo, shared by both variants. |
| `stripPhoto` | object \| null | Suggestion strip photo, shared by both variants (see Strip photo). **App support needed**; older apps ignore it. |
| `variants` | object | `{ "day": Variant, "night": Variant \| null }`. |
| `background` | object \| null | Shared by both variants. |

Unknown fields: ignore. Missing optional fields: use defaults below.
A file with no `variants` is a day-only theme built from the top-level
`colors`/`gradient`/`angle`/`painted`.

## Variant object

```json
{
  "colors": {
    "board":  "#rrggbb",
    "board2": "#rrggbb",
    "strip":  "#rrggbb",
    "key":    "#rrggbb",
    "func":   "#rrggbb",
    "text":   "#rrggbb",
    "hint":   "#rrggbb",
    "accent": "#rrggbb",
    "shadow": "#rrggbb",
    "border": "#rrggbb",
    "stripText": "#rrggbb"
  },
  "gradient": true,
  "angle": 135,
  "painted": { "<keyId>": "#rrggbb" },
  "special": { "space": null, "enter": "#rrggbb", "symbols": null, "shift": null, "backspace": null },
  "textExplicit": false,
  "hintExplicit": false,
  "labelPainted": { "<keyId>": "#rrggbb" },
  "pattern": { "kind": "crescent", "color": "#rrggbb", "opacity": 34 }
}
```

- All colour fields except `strip`, `stripText` are required in a variant; each
  present field must match `^#[0-9a-fA-F]{6}$`. Any invalid colour
  rejects the whole file. Missing `strip` (older files) = the app's adjusted board colour
  (HSL lightness −0.06, or +0.06/+0.09 when the board is very dark).
- `board` = keyboard background, `board2` = gradient other end,
  `strip` = suggestion strip background (transparent over a
  background photo; in the Bordered style the strip is always the
  `board` colour, as in the app, and `strip` is ignored there),
  `key` = letter keys, `func` = function keys (shift, delete, …),
  `text` = letter colour, `hint` = corner hint colour,
  `accent` = Enter key, `shadow` = Mechanical shadow only,
  `border` = Mechanical key outline only, `stripText` = suggestion
  strip text (optional; missing = text/contrast rule as before),
  **App support needed** for stripText; older apps ignore it.
  (Flat/Rounded/Bordered
  draw no outline; Bordered's bottom bevel is the face colour
  multiplied by 169/255, never the `border` colour).
- `gradient` default `false`; `angle` default `135`, range 0–360.
  Any non-number `angle` (string, `null`, boolean, …) rejects the
  whole file — numeric fields are never coerced from strings.
- `painted` default `{}`. Keys are app key ids; unknown ids are ignored
  by the app but must be preserved on re-export if possible.
- `special` default all `null`. Optional per-variant overrides for five
  keys only: `space` (spacebar), `enter` (Enter key), `symbols` (the
  ?123 / ?১২৩ key that opens the symbols board — not the ABC/কখগ return
  key), `shift` (Shift key), `backspace` (Backspace key). Each value is
  `null` (use the usual colour: `key` for space, `accent` for enter,
  `func` for symbols/shift/backspace) or `#rrggbb`. **App support
  needed** for `shift`/`backspace`; older apps ignore those two keys. Any other value
  rejects the whole file. A special colour wins over `painted` for that
  key, in every style; shape, size and label ink rules stay as they are
  (label ink follows the same contrast rule as painted keys; Enter ink
  follows the accent-brightness rule applied to the effective colour).
  Enter and ?123 take a colour only — no image.
- `pattern` default `null`. Optional clear repeating motif (noksha)
  drawn over the board colour/gradient, background photo, suggestion
  strip and keys (labels included), clipped to the keyboard rect, so
  the motif reads at a glance. It never changes key size, shape, label or any setting. `kind` is one of
  `crescent` (Eid crescent + star), `lantern` (Ramadan lantern),
  `alpana` (paisley + dots), `rain`, `snow`, `flower`, `bolt`,
  `wave`, `kash` (kash grass plumes), `wheat`, `sun`, `mist`.
  `color` must match `^#[0-9a-fA-F]{6}$`; `opacity` is 0–60
  (default 30), drawn at alpha opacity/100. Any other kind, colour or
  opacity rejects the whole file. Tile geometry: the motif repeats on
  a square tile of boardWidth/4.5 (240 units on the 1080-wide board),
  anchored at the keyboard rect's top-left, motif centred in the tile
  as drawn by the page's `patternMotif()` in `index.html`, which is
  the reference implementation both sides must match. It is an
  **overlay above keys and strip** (not baked into the background,
  where opaque faces would hide it): pre-render one tile at apply
  time and draw it tiled after the keys, never per frame/keystroke
  beyond that single tiled draw. It does not cover popup keys,
  emoji/clipboard panels or the toolbar.
- `textExplicit` default `false`. Label ink rule, both modes:
  - `false` (preset/generated themes): on a `painted` or `special` key
    face, the label is `text` when contrast(text, face) ≥ 3, otherwise
    `#101318` on a light face / `#efe7e5` on a dark face (face
    brightness (0.3R + 0.6G + 0.1B) > 140 counts as light). The
    suggestion strip follows the same rule against the effective
    strip colour (`board` over a photo or in Bordered). Enter ink
    is `#444444` when the effective Enter colour brightness
    sqrt(0.241R² + 0.691G² + 0.068B²) ≥ 210, else `#ffffff` — the
    app's exact formula, applied to special > painted > `accent`.
    Spacebar label ink is `hint` (unless `textExplicit`); globe ink
    is `text`. Pressed faces: Flat shows the `key` colour unadjusted
    (square corners; bottom pills adjusted), Rounded/Bordered/
    Mechanical show the adjusted colour of the effective face, all
    at the same key-opacity alpha as the resting face.
  - `true` (the user picked the Text colour themselves): **every**
    key label/icon, the Enter ink, the globe ink and the suggestion
    strip use `text` exactly, whatever the key face colour — painted
    and special backgrounds are unchanged, only the ink follows
    `text`. No contrast fallback anywhere.
  - Hint ink: `hint` when contrast(hint, face) ≥ 2.5, else the
    light/dark ink above — unless `hintExplicit` is `true` (the user
    picked the Hint colour themselves), when every corner hint uses
    `hint` exactly, no fallback. Same validation/default as
    `textExplicit`.
  Any non-boolean value rejects the whole file. Older files without
  it import as `false`; older readers ignore it.
- `labelPainted` default `{}`. Optional per-key label (letter/icon)
  colours, same key ids and caps as `painted` (≤ 200 entries, key
  ≤ 60 chars, `#rrggbb` values; anything else rejects the file). A
  `labelPainted` colour wins over every other label-ink rule for that
  key — including `textExplicit` and the Enter/globe ink rules — in
  every style. It never changes the key face, hint ink, shape or size.
  Unknown ids are ignored by the app but preserved on re-export if
  possible. Older files without it import as `{}`; older readers
  ignore it.
- Night variant: when `night` is null, the day variant is used always.
  When present, the app uses it exactly where it would use its
  Colour (night) choice. Importing never changes the day/night setting.

## Font

`font` default `"default"`. Optional letter font for key labels, hints
and the suggestion strip, shared by both variants. One of exactly:
"default"`, `"Hind Siliguri"`, `"Baloo Da 2"`, `"Tiro Bangla"`,
`"Galada"`, `"Atma"`, `"Poppins"`, `"Press Start 2P"`, `"Doto"`,
`"Hadi Rounded"`, `"Hadi Matra"`, `"Hadi 3D"`, `"Hadi Sketch"`,
`"SolaimanLipi"`.
Removed near-duplicate names (`"Mina"`, `"Comfortaa"`, `"Hadi"`,
`"Hadi Rough"`, `"FN Rakib Bornomala"`, `"Anek Bangla"`,
`"Noto Serif Bengali"`, `"Alkatra"`) import as `"default"`.
Any other value (including non-strings) rejects the whole file.
Missing/`null` imports as `"default"`; older readers ignore it.

- The app bundles these fonts; no font file travels in the theme.
  Hadi family: SIL OFL 1.1 (Codepotro). SolaimanLipi: SIL OFL 1.0
  (Ekushey).
- Apply the chosen font first, then fall back per glyph to the app's
  usual stack (`Roboto`, `Noto Sans Bengali`, `Hind Siliguri`).
  `Poppins`, `Press Start 2P` (pixel/arcade Latin) and `Doto` (fine round dot-matrix Latin, SIL OFL 1.1, wght 550 / ROND 100 instance — the variable default wght 900 is far too heavy; older files naming `DotGothic16` open as `Doto`)
have no Bangla glyphs, so Bangla letters
  fall back while Latin letters use the chosen font — exactly as the
  page preview shows.
- Font choice never changes key size, shape, height or any setting.
  Load once at apply time, never per keystroke.
- `fontScale` is **always written as `1`** by Lipik Studio (user
  decision 2026-12-24: the page has no Letter size slider; letter
  and suggestion size change only from the app's own sliders, and
  are the same for every theme). On import an older file's value
  (valid range 0.4–1.6) is validated, then **ignored and
  normalized to `1`** — in the app (v473, vc4552: the app's own
  key-letter size and suggestion size settings always win) and in
  the Studio preview alike. Only the font face and its intrinsic
  scale below apply, on top of the app setting. Any non-number
  or out-of-range value rejects the whole file. It never changes
  key size or shape.
- Intrinsic font scale (wide display fonts render far larger than a
  normal font at the same px size; the importer and the Studio
  preview MUST both multiply by exactly this, so preview letters
  and suggestion text match the app at its default size): `Press Start 2P` 0.58, `Doto` 0.95, `Hadi Rounded` 0.82, `Hadi Matra` 0.80, `Hadi 3D` 0.80,
  `Hadi Sketch` 0.80, `Galada` 0.88, `Baloo Da 2` 0.92, `Atma`
  0.95, `Poppins` 0.95, every other font 1.
- `showHints` default `true`: when `false`, corner hints are hidden
  while this theme is active. `uppercase` default `false`: when
  `true`, English/Phonetic single letters and the spacebar language
  label draw in capitals. Any non-boolean value rejects the whole
  file. Removing the theme restores the user's own settings.
- `snowCap` default `false`: when `true`, every key face draws a
  white snow cap band across its top 26% (gradient `#ffffff` →
  `#eef5fb`, rounded lower edge), under the label, exactly as the
  page preview shows. Any non-boolean value rejects the whole file.

## Icon style

`iconStyle` default `"material"` (older files without it import as
Material, the app default). One of exactly `"material"`, `"holo"`,
`"rounded"` — the app's three `KeyboardIconsSet` sets (Material =
the `*_lxx` drawables, Holo = `*_holo`, Rounded = `*_rounded`;
globe and numpad reuse the Material drawable in Rounded, exactly
as the app table does). Any other value (including non-strings)
is ignored and imports as `"material"` - never a crash, never a
rejection. Shared by both variants.

While this theme is active the app draws shift / shifted /
caps-lock, delete, Enter, globe, numpad and number-layout space
icons from the named set, at each drawable's intrinsic size, in
the theme's label ink exactly as the page preview shows (the page
embeds the same vector paths). The user's per-icon Customise-icons
choices still win over the set, as in the app today. Removing the
theme restores the app's own icon style. Icon style never changes
key size, shape, height, style or any other setting, and adds no
typing-path cost (icons load once at apply).

## Number row

`numberRow` default `false`. **The app setting comes first**
(v473, vc4552): the theme's `numberRow` request never overrides
the user's number-row on/off in the app - the app number-row
button is always effective, in the preview and applied. The
field is validated and preserved on round-trip. Any non-boolean
value rejects the whole file. Number-key colours come from `painted` keys `symbols:0:1` …
`symbols:0:0` (the same entries as the symbols board digit row),
falling back to the normal key colour; label colours from the same
`labelPainted` keys. A theme never changes key size, shape, height or any other
setting, and adds no typing-path cost.

## Gradient angle convention

CSS `linear-gradient(<angle>deg, …)` semantics:
`0deg` = gradient runs bottom → top, `90deg` = left → right,
increasing clockwise. The ramp is deliberately stronger than a plain
`board → board2` (the two colours are often near-identical, which made
the angle almost invisible): four stops — `board` darkened by 0.11
HSL lightness at 0%, `board` at 38%, `board2` at 62%, `board2`
lightened by 0.11 at 100% — so rotating the angle is clearly visible
while the original colours still own the middle of the board.
Android importer: convert to a `LinearGradient` over the keyboard rect
`(0,0,W,H)` with direction vector `(sin θ, −cos θ)` where θ is the angle
in radians; gradient-line length L = |W·sin θ| + |H·cos θ| (CSS semantics);
start point = centre − dir × (L/2), end point = centre + dir × (L/2),
the four stops above at positions 0 / 0.38 / 0.62 / 1, over the whole
keyboard rect incl. strip.

## Background object

```json
{
  "dataUrl": "data:image/jpeg;base64,…",
  "opacity": 55,
  "keyOpacity": 88,
  "letterOpacity": 100,
  "blur": 12,
  "glass": 40,
  "zoom": 100,
  "posX": 50,
  "posY": 50
}
```

- `dataUrl`: `data:image/(jpeg|png|webp);base64,…` only. Decoded ≤ 500 KB.
  Page rule: a photo already ≤ 500 KB is stored as the untouched original
  bytes; a larger photo is re-encoded at the highest JPEG quality that
  lands just under 500 KB (binary search on quality, max dimension
  3600×2700, dimensions shrink only if low quality still cannot fit).
- `opacity` 10–100 (default 55): background image alpha = opacity/100,
  composited over the board colour/gradient.
- `keyOpacity` inside `background` mirrors the top-level value below
  for older readers; the top-level value wins when both are present.
- `specialKeyOpacity` inside `background` likewise mirrors top-level.
- `letterOpacity` inside `background` likewise mirrors top-level.
- `zoom` 100–300 (default 100), `posX`/`posY` 0–100 (default 50):
  CSS background mapping against the real keyboard rect `(W,H)`:
  - `zoom == 100`: image scaled to **cover** the rect (fill both axes,
    crop overflow, keep aspect).
  - `zoom > 100`: image width = `W × zoom/100`, height keeps aspect.
  - Position: CSS percentage positioning — the `posX%` point of the image
    aligns with the `posX%` point of the rect; same for `posY`.
    Offset = `(rectSize − imageSize) × pos/100` per axis.
- Decode and scale the image **once** at import/apply time, never per
  frame or per keystroke (typing must stay exactly as fast).
- `blur`/`glass` inside `background` mirror the top-level values below;
  top level wins when both are present.
- Every numeric field in `background`/`spacebar` (`opacity`,
  `keyOpacity`, `letterOpacity`, `specialKeyOpacity`, `blur`, `glass`,
  `zoom`, `posX`, `posY`) must be a JSON number in range when present;
  a string/`null`/boolean value rejects the whole file
  (`specialKeyOpacity: null` alone stays allowed = follow keyOpacity).

## Blur & glass (top level)

```json
{ "blur": 12, "glass": 40 }
```

- `blur` 0–80 (default 0): blur radius **under the key faces only**,
  `blur × 2` board units on a 1080-wide board (the effect is doubled:
  80 = the old 160; scale linearly with the real keyboard width). Only meaningful with a background photo: the photo
  behind each key face is blurred, the gaps between keys and the strip
  stay sharp. Flat's bare keys (no face) and Rounded's bare bottom
  keys get no blur rectangle — same no-face rule as key opacity.
  **App implementation: pre-render once.** At import/apply (and on
  keyboard-size change) decode/scale the photo, produce ONE blurred
  copy of the composited background bitmap, and draw each key face by
  clipping that pre-blurred bitmap to the key shape under the face
  colour/alpha. Never blur per frame or per keystroke; typing cost
  must be zero. Page preview uses CSS `backdrop-filter` with the same
  radius scaling for WYSIWYG.
- `glass` 0–100 (default 0): strong glass on every key face, with or
  without a photo. Inner top highlight
  `rgba(255,255,255, min(1, glass/100 × 1.4 × keyAlpha))`, softer inner
  bottom glow at 0.55× and top glow at 0.35× that alpha (page:
  `inset 0 1px 0` + `inset 0 -14px 22px` + `inset 0 10px 18px` at board
  scale), over the face colour, under the label, PLUS backdrop blur
  `glass/100 × 12px` at 390px board width (scale linearly) with
  saturate 1.7 behind the face. Mechanical keeps its hard shadow and
  Bordered keeps its bottom bevel in addition. Flat bare keys have no
  face and get no sheen. **App: precompute once at apply** (blurred
  background copy clipped to key shape, like `blur`); never per frame.
- Any non-number or out-of-range `blur`/`glass`/`keyRoundness` rejects the whole
  file. Older files without them import as `blur: 0, glass: 0`
  (falling back to `background.blur`/`background.glass` when present).
  Page export always writes both top-level fields and mirrors them
  into `background` when a photo exists.

## Key roundness (top level)

```json
{ "keyRoundness": 150 }
```

- `keyRoundness` 0–300 (default 100): key corner radius multiplier,
  `radius = styleDefaultRadius × keyRoundness/100` (Flat 0.85cqw,
  Bordered/default 1.27cqw, Mechanical 1.17cqw, Rounded 42.8%/32.2%).
  Bottom pill keys (symbols/space/enter in Flat/Rounded) stay pills.
  **App support needed:** scale the key background corner radius;
  visual only, never key size/gap/height.
- Older files without it import as `keyRoundness: 100`.
  Page export always writes the top-level field. Board blur slider
  writes the existing `blur` field; Gradient angle writes `angle`
  — no new fields for those. There is no Letter size slider;
  `fontScale` is always exported as `1` (see Font).

## Strip brightness (top level)

```json
{ "stripBrightness": 50 }
```

- `styleSliders` (default absent): every slider keeps its own value
  per key style. Each present style entry carries `keyOpacity`,
  `letterOpacity`, `glass`, `blur`, `fontScale` (always `1`; an
  older file's per-style value is ignored and normalized to `1`,
  never a rejection), `keyRoundness`,
  `stripBrightness`, `boardOpacity`, `angle`, `specialKeyOpacity`, `specialOpacity`,
  `bgOpacity`/`bgZoom`/`bgPosX`/`bgPosY`,
  `spaceOpacity`/`spaceZoom`/`spacePosX`/`spacePosY` and
  `stripOpacity`/`stripZoom`/`stripPosX`/`stripPosY`, each in the
  same range as its top-level field. Switching style restores that
  style's values; a style with no entry starts from the current
  values. Top-level fields always mirror the current style, so
  older apps ignore this field and behave as before. Any other
  value rejects the file.
- `stripBrightness` 0–100 (default 50): when a background photo shows
  through the suggestion strip (no explicit strip colour, no strip
  photo), the strip area is dimmed to this percentage of the board's
  brightness — overlay alpha `1 - stripBrightness/100`. 100 = same as
  board, 0 = black. Explicit strip colour / strip photo win and are
  never dimmed. **App support needed:** draw the dim overlay over the
  strip area only; visual only.
- Older files without it import as `stripBrightness: 50`.
  Page export always writes the top-level field.

## Board opacity (top level)

```json
{ "boardOpacity": 100 }
```

- `boardOpacity` 0–100 (default 100): opacity of the whole board
  background, literal alpha with no curve (20 = alpha 0.20, 0 =
  fully transparent). It fades the board colour/gradient, the
  background photo (multiplied with `background.opacity`), the board
  pattern and the strip background (strip colour, strip photo and
  strip dim overlay). Keys and letters are NOT faded — they keep
  `keyOpacity` / `letterOpacity`. **App support needed:** apply the
  alpha to the board background layers only; visual only, never key
  size/gap/height or typing.
- Older files without it import as `boardOpacity: 100`.
  Page export always writes the top-level field, and the per-style
  value rides in `styleSliders` like every other slider.

## Key opacity & letter opacity (top level, with or without a photo)

```json
{ "keyOpacity": 72, "letterOpacity": 100, "specialKeyOpacity": null }
```

The two opacities are fully separate: **key opacity touches only the
key face, its border, its shadow** (and the face-attached bevel,
snow cap and glass sheen); **letter opacity touches only letters and
icons** (key labels, hints, shift/delete/Enter/globe icons, spacebar
label and suggestion-strip text/icons). Neither ever affects the
other's surfaces: lowering key opacity to 0 leaves every letter at
full strength, and lowering letter opacity leaves every face, border
and shadow untouched. The board, strip background, pattern and the
spacebar photo artwork are affected by neither.

- `letterOpacity` 0–100 (default 100): letter/icon alpha, literal
  (`letterOpacity/100`, no curve; 20 = 0.20, 0 = invisible),
  composited over the key face/board.
  Applies to every label colour source equally — theme `text`/`hint`,
  contrast-derived ink, `labelPainted`, Flat painted-to-label colour
  and the Enter ink. Any non-number or out-of-range value rejects the
  whole file. Older files without it fall back to
  `background.letterOpacity`, else 100.
- `keyOpacity` 0–100 (default 100): key face alpha, composited over
  the board colour/gradient and any background photo — including
  `painted` preset/hand-painted faces and with no photo at all.
  **With a background photo** the alpha is literal (`keyOpacity/100`)
  so the photo shows through exactly as chosen. **Without a photo**
  the alpha follows a square-root curve, `sqrt(keyOpacity/100)`
  (6 → 24%, 20 → 45%, 55 → 74%, 100 → 100%): literal alpha at low
  values washes every preset colour into the board until the whole
  board is one colour, and the curve preserves the relative colour
  differences between keys while still softening them. 0 = faces
  invisible (labels still draw). Any non-number or out-of-range
  value rejects the whole file. Older files without it fall back to
  `background.keyOpacity`, else 100.
- `specialKeyOpacity` 0–100 or `null` (default `null`): when set, the
  spacebar/Enter/?123 faces use this value instead of `keyOpacity`
  (same literal-with-photo / sqrt-without-photo alpha rule)
  (e.g. Bijoy71 keys at 10 with solid special keys at 100),
  with or without a photo. Older files fall back to
  `background.specialKeyOpacity`, else `null`. Any other value
  rejects the whole file.
- `specialOpacity` `{space, enter, symbols, shift, backspace}` (default all `null`):
  each special key's own opacity/strength 0–100, overriding
  `specialKeyOpacity` for that key only. The full strength range is
  compressed into 0–100: 0–50 is **literal alpha x2** (`value/50`,
  photo or not — no sqrt curve; the curve made these sliders feel
  too weak), so 50 is normal opaque. 50–100 keeps alpha at 1 and
  pushes the colour itself stronger (saturation up, slightly
  deeper) with a stronger, more visible border/shadow/bevel, so
  100 is the hardest reading of that key's colour. (Files written
  during the brief 0–200 scale import with values over 100 halved.) The key's whole face stack
  (border, bevel, shadow, glass sheen, snow cap, spacebar photo)
  fades with it, so 0 leaves only the label. `null` follows
  `specialKeyOpacity`, else `keyOpacity`, with the usual
  literal-with-photo / sqrt-without-photo rule. Older files
  without it import as all-`null`. Any other value rejects the file.
- Page export always writes all three top-level fields and mirrors
  them into `background` when a photo exists, so export → import →
  export is identical. Alpha is applied once at theme apply/draw
  setup, never per keystroke.
- Flat style matches the app: **no key face at all** on letter /
  function / comma / globe / period keys — no rectangle, border,
  bevel or shadow, painted or not. A `painted` colour instead
  becomes that key's **label colour**: keep its hue, push lightness
  away from the board colour until contrast ≥ 2.1 (hue contrast counts — a saturated red on
  green must stay red, not wash to pink). Key opacity never softens
  this label colour (it is a letter, so only `letterOpacity` fades
  it), so preset colours stay distinguishable at every key opacity.
  Only the bottom-row stadium pills (?123 / spacebar / Enter) keep a
  face, drawn with the alpha rule above. An explicit user Text colour
  (`textExplicit`) or `labelPainted` still wins over the painted
  label colour. Rounded's bottom keys (comma / globe / period) are
  bare only while unpainted: a `painted` colour there draws a pill
  face in that colour (same shape/alpha as Rounded letter keys, label
  ink by the painted contrast rule), so paint is always visible;
  Rounded shift/delete painted colour fills the circle face only.
  Bordered/Mechanical keep their own face and edge rules with the
  alpha rule above.

## Spacebar photo object

```json
{
  "dataUrl": "data:image/jpeg;base64,…",
  "opacity": 100,
  "zoom": 100,
  "posX": 50,
  "posY": 50
}
```

- Shared by both variants, like `background`. `null`/absent = no photo.
- `dataUrl`: `data:image/(jpeg|png|webp);base64,…` only, decoded
  ≤ 100 KB, must actually decode or the file is rejected. Same page rule
  as the background at the 100 KB cap: ≤ 100 KB untouched original,
  larger re-encoded at max quality just under 100 KB (max 2400×720).
- Drawn clipped to the spacebar key face only, over its special/usual
  colour, under the spacebar label. `opacity` 10–100 (default 100;
  absent in old files = 100) is the photo strength, like the
  background photo strength: the photo layer's alpha over the key
  face, so lower lets the face colour show through. It is faded by
  neither `keyOpacity` nor `letterOpacity`; only the label over it
  follows `letterOpacity`. `zoom` 100–300 (default 100),
  `posX`/`posY` 0–100 (default 50), same CSS cover/percentage mapping
  as the background, against the spacebar rect instead of the keyboard
  rect. Decode/scale once at import/apply, never per frame/keystroke.

## Strip photo object

Same shape and rules as the spacebar photo object above
(`dataUrl`/`opacity`/`zoom`/`posX`/`posY`, decoded ≤ 100 KB, same
page cap rule, max 2400×360 on re-encode), shared by both variants,
`null`/absent = no photo. Drawn clipped to the suggestion strip rect
only, over the strip colour (and over a background photo), under the
strip text/icons. `opacity` 10–100 is the photo strength over the
strip colour; `zoom` 100–300, `posX`/`posY` 0–100, same CSS
cover/percentage mapping against the strip rect. Decode/scale once at
import/apply, never per frame/keystroke. **App support needed** —
older apps ignore `stripPhoto` and show the plain strip.

## Import rules (app)

1. Validate everything before applying anything. On any failure: show a
   friendly error, keep the current theme untouched. Never crash,
   never half-apply. The file must be the sealed binary above (magic
   `LPKT1`, version byte `1`): plain JSON, a wrong magic/version, or a
   failed AES-256-GCM decryption/tag check rejects the file.
2. Import changes **colours, background, letter font face, hints,
   capitals and icon style only**. Style, key shape/size, keyboard height,
   number row, letter/suggestion size and every app setting stay
   100% as they were (app settings win over `numberRow` and
   `fontScale`).
3. **Preview before apply.** After validation (and image decode), show
   a full keyboard preview of the theme — name, author ("by <author>"
   when present), day variant, suggested style for the preview only —
   with a **Key borders** toggle that switches the preview to the
   Bordered style; when the user changed it, Apply also writes
   that choice to the app key-style setting (on = Bordered,
   off = Flat), so the applied keyboard matches the preview.
   It is never stored in the theme file. Apply / Cancel. Nothing changes until Apply; Cancel leaves the
   current theme 100% untouched. The page implements the same flow.
4. Imported themes join the theme list with a delete icon; deleting one
   returns everything exactly to before. Maximum 10 imported themes.
   Re-importing a theme with the same name replaces the old one -
   the name never appears twice in the list.
5. Signature designs (Ivory Crimson/Mint, Midnight Teal/Crimson/Navy)
   never export from the app and never appear on the page.
6. No network, no tracking: the file is read on-device only.

## Export rules (page and app)

- Always write the sealed binary above — never a plain JSON file.
  The JSON inside always carries `format`, `schemaVersion: 1`,
  `variants.day`, and mirrors the
  day variant into the top-level `colors`/`gradient`/`angle`/`painted`/`special`/`pattern`/`textExplicit`/`hintExplicit`/`labelPainted`.
  `special`, `spacebar`, `stripPhoto`, `pattern`, `textExplicit`, `hintExplicit`, `labelPainted`, `font`, `numberRow`, `fontScale`, `showHints`, `uppercase`, `snowCap`, `keyOpacity`, `letterOpacity`, `specialKeyOpacity`, `blur`, `glass`, `colors.strip` and `background.specialKeyOpacity` are optional additions within
  schemaVersion 1: older readers ignore them, older files without them
  import with all special colours automatic, no spacebar photo, no
  board pattern, `textExplicit`/`hintExplicit: false`, no `labelPainted`
  `font: "default"`, `numberRow: false`, `fontScale: 1`, `showHints: true`, `uppercase: false`, `snowCap: false`, `keyOpacity: 100` (or the old `background.keyOpacity`), `letterOpacity: 100` (or `background.letterOpacity`), `blur: 0`, `glass: 0`, strip = adjusted board colour and special keys following `keyOpacity`.
- Colours lowercase `#rrggbb`. Angle as a plain number.
- Round-trip: export → import → export must produce an identical theme
  (the sealed bytes differ each time — fresh nonce — the theme inside
  is identical).

## Importer precedence and surfaces

- An imported theme wins over the user's custom background image and
  custom font file while it is active (removing it restores both);
  a theme without a photo shows its board colour/gradient, never the
  user's photo underneath.
- Theme colours apply to: letter/function/special keys, suggestion
  strip (background + ink + expand/more icons), popup keys and key
  preview (same face/ink rules), toolbar icons (`text`), gesture
  trail (`accent`). Emoji/clipboard panels keep the board/strip/key
  colours; pattern and snow caps do not draw there.
- Photo decode: honour EXIF orientation, reject animated images,
  sample down to at most 2× the keyboard rect before compositing
  (a ≤500 KB file can still be huge in pixels); zoom/position map
  against that sampled bitmap exactly as CSS cover/percentage.
- Fonts: bundle each named font at the weights the page ships
  (label weight and hint weight); fallback for missing glyphs is
  Roboto → Noto Sans Bengali → Hind Siliguri, in that order.
- Pressed painted/special faces show the adjusted colour at the
  same alpha, like every other faced key.

Contrast warning is page-only (no file field): the page warns when
letter/hint contrast is low, download is never blocked.
