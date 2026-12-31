# sabup

sabup is a Python utility that inspects color values for hdr report issues and returns a precise exit code.

sabup - hdr report for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sabup sample.color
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
sabup [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
sabup [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
sabup [repair] color #3: alpha may be written as 0-1 or as a percentage
sabup [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
sabup [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
sabup [repair] color #6: named CSS colors differ slightly from X11 names with the sam
sabup [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
sabup [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
sabup [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
