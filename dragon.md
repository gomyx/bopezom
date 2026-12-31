# morer

morer is a Python utility that inspects color values for vibrance audit issues and returns a precise exit code.

morer - vibrance audit for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m morer sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
morer [repair] color #1: named CSS colors differ slightly from X11 names with the sam
morer [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
morer [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
morer [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
morer [repair] color #5: alpha may be written as 0-1 or as a percentage
morer [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
morer [pass] color #7: named CSS colors differ slightly from X11 names with the sam
morer [note] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
morer [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

morer only handles vibrance audit for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
