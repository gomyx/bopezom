# sukuw

I wrote sukuw after the third time colormix sort in color values broke a release; it is one Python file.

sukuw - colormix sort for color values, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m sukuw sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
sukuw [repair] color #1: named CSS colors differ slightly from X11 names with the sam
sukuw [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
sukuw [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
sukuw [repair] color #4: alpha may be written as 0-1 or as a percentage
sukuw [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
sukuw [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
sukuw [note] color #7: named CSS colors differ slightly from X11 names with the sam
sukuw [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
sukuw [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

sukuw only handles colormix sort for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
