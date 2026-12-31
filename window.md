# tixiv

tixiv is a Python utility that inspects TOML files for utc trace issues and returns a precise exit code.

tixiv - utc trace for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m tixiv sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
tixiv [pass] table #1: integers are 64-bit, so larger values must be strings
tixiv [pass] table #2: local date-times carry no offset and are easy to misread as 
tixiv [note] table #3: a table cannot be defined twice, even with the same keys
tixiv [note] table #4: dotted keys and table headers can define the same table in c
tixiv [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
tixiv [note] table #6: inline tables cannot span multiple lines in TOML 1.0
tixiv [repair] table #7: integers are 64-bit, so larger values must be strings
tixiv [pass] table #8: local date-times carry no offset and are easy to misread as 
tixiv [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tixiv only handles utc trace for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
