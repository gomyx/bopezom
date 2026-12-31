# zacaf

zacaf is a Python utility that inspects TOML files for roundtrip map issues and returns a precise exit code.

zacaf - roundtrip map for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m zacaf sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
zacaf [pass] table #1: local date-times carry no offset and are easy to misread as 
zacaf [pass] table #2: integers are 64-bit, so larger values must be strings
zacaf [repair] table #3: a table cannot be defined twice, even with the same keys
zacaf [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
zacaf [note] table #5: dotted keys and table headers can define the same table in c
zacaf [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
zacaf [repair] table #7: local date-times carry no offset and are easy to misread as 
zacaf [pass] table #8: integers are 64-bit, so larger values must be strings
zacaf [repair] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zacaf only handles roundtrip map for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
