# civag

I wrote civag after the third time munsell scan in color values broke a release; it is one Python file.

civag - munsell scan for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m civag sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
civag [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
civag [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
civag [repair] color #3: alpha may be written as 0-1 or as a percentage
civag [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
civag [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
civag [pass] color #6: named CSS colors differ slightly from X11 names with the sam
civag [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
civag [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
civag [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

civag only handles munsell scan for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
