# kabow

kabow is a Python utility that inspects color values for clut lint issues and returns a precise exit code.

kabow - clut lint for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kabow sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
kabow [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
kabow [repair] color #2: named CSS colors differ slightly from X11 names with the sam
kabow [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
kabow [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
kabow [pass] color #5: alpha may be written as 0-1 or as a percentage
kabow [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
kabow [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
kabow [note] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kabow only handles clut lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
