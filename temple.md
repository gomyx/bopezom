# doqup

doqup is a Python utility that inspects TOML files for hexint lint issues and returns a precise exit code.

doqup - hexint lint for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m doqup sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: dotted keys and table headers can define the same table in conflicting ways, while integers are 64-bit, so larger values must be strings.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
doqup [pass] table #1: dotted keys and table headers can define the same table in c
doqup [pass] table #2: integers are 64-bit, so larger values must be strings
doqup [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
doqup [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
doqup [repair] table #5: a table cannot be defined twice, even with the same keys
doqup [pass] table #6: local date-times carry no offset and are easy to misread as 
doqup [note] table #7: dotted keys and table headers can define the same table in c
doqup [note] table #8: integers are 64-bit, so larger values must be strings
doqup [pass] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
