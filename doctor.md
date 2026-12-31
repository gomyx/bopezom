# rojab

I wrote rojab after the third time chroma map in color values broke a release; it is one Python file.

rojab - chroma map for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m rojab sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
rojab [repair] color #1: named CSS colors differ slightly from X11 names with the sam
rojab [pass] color #2: alpha may be written as 0-1 or as a percentage
rojab [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
rojab [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
rojab [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
rojab [repair] color #6: sRGB values are gamma-encoded, so averaging them darkens the
rojab [repair] color #7: named CSS colors differ slightly from X11 names with the sam
rojab [pass] color #8: alpha may be written as 0-1 or as a percentage
rojab [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rojab only handles chroma map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
