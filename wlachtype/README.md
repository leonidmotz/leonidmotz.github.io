# wlachtype

On-screen keyboard for Wallachian Cyrillic: superscript letters, diacritics and the extra letters, with Alt + letter and number-key shortcuts.

```
index.html                           page markup only
css/style.css                        styles
js/app.js                            keyboard logic; builds the keys from the CSV
data/keys.csv                        the keys: edit this to add, remove or reorder keys
fonts/noto-sans-400.woff2            Noto Sans regular (keys, labels)
fonts/noto-sans-700.woff2            Noto Sans bold (the text field)
fonts/OFL.txt                        the fonts' licence (SIL Open Font License)
```

## Fonts

Noto Sans is hosted here, one file per weight, instead of loading from Google Fonts.
Google splits the font into separate files by script, so a superscript letter or titlo
(Cyrillic Extended) and the letter under it (basic Cyrillic) came from different files,
and the browser could not place the mark over the letter. In one file it can.

The files are trimmed to Latin (with Romanian ș ț), all Cyrillic blocks, all combining
marks (U+0300–036F, U+0483–0489, U+2DE0–2DFF, U+A66F–A67F) and the dotted circle ◌.
A character outside that set falls back to another font. To rebuild them from the full
Noto Sans TTFs (needs `pip install fonttools brotli`):

```
pyftsubset NotoSans-Bold.ttf --layout-features='*' --flavor=woff2 \
  --unicodes="U+0020-007E,U+00A0-017F,U+0218-021B,U+02BC,U+02C6-02C7,U+02D8-02DD,U+0300-036F,U+0400-052F,U+1C80-1C8A,U+2010-2027,U+2030-203A,U+20AC,U+2116,U+2122,U+25CC,U+2DE0-2DFF,U+A640-A69F,U+FE2E-FE2F" \
  --output-file=fonts/noto-sans-700.woff2
```

(the same with NotoSans-Regular.ttf for `noto-sans-400.woff2`)

## Editing the keys

Each line of `data/keys.csv` is one key; keys appear in file order within their row. Columns:

| column   | meaning |
|----------|---------|
| row      | `sup` (superscripts), `dia` (diacritics) or `let` (letters) |
| char     | the character, or its code point such as `U+2DE0` |
| capital  | `let` only: the uppercase form (typed when Shift is on) |
| name     | shown in the bar above the keys. For `let`, just the short name (`zemlya`); "cyrillic small/capital letter" is added automatically |
| shortcut | `sup`: the letter that types it with Alt (e.g. `б`). `dia`: a digit 0–9. Leave empty for no shortcut |

Examples:

```
let,ꙁ,Ꙁ,zemlya,
dia,U+A67D,,combining cyrillic kavyka,9
sup,U+2DF5,,combining cyrillic letter es-te,
```

- Write combining marks as code points (`U+0483`). Typed directly, they fuse with the comma before them and are hard to see in an editor. A sequence also works: `U+0430 U+0301`.
- Combining marks are detected automatically and shown on a dotted circle.
- A field containing a comma needs double quotes. Save as UTF-8.
- Each shortcut should be used once; if two keys share one, the later line wins.

## Running it

Push the folder to the GitHub Pages repository. Opening `index.html` by double-click won't load the keys, because browsers block a page on disk from reading files. To preview locally, run this inside the folder:

```
python3 -m http.server
```

then open http://localhost:8000.
