# cufah

cufah is a Python utility that inspects color values for triad watch issues and returns a precise exit code.

cufah - triad watch for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cufah sample.color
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
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, named CSS colors differ slightly from X11 names with the same spelling.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
cufah [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
cufah [repair] color #2: named CSS colors differ slightly from X11 names with the sam
cufah [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
cufah [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
cufah [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
cufah [repair] color #6: alpha may be written as 0-1 or as a percentage
cufah [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
cufah [pass] color #8: named CSS colors differ slightly from X11 names with the sam
cufah [pass] color #9: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
