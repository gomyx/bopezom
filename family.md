# ficew

ficew is a Python utility that inspects color values for tint count issues and returns a precise exit code.

ficew - tint count for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m ficew sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
ficew [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
ficew [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
ficew [note] color #3: alpha may be written as 0-1 or as a percentage
ficew [note] color #4: named CSS colors differ slightly from X11 names with the sam
ficew [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
ficew [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
ficew [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
ficew [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ficew only handles tint count for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

ficew only handles tint count for color values. Anything else is left to other tools.
