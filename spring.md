# wadak

wadak is a Python utility that inspects TOML files for tablehdr count issues and returns a precise exit code.

wadak - tablehdr count for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m wadak sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
wadak [pass] table #1: integers are 64-bit, so larger values must be strings
wadak [note] table #2: inline tables cannot span multiple lines in TOML 1.0
wadak [pass] table #3: local date-times carry no offset and are easy to misread as 
wadak [repair] table #4: a table cannot be defined twice, even with the same keys
wadak [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
wadak [pass] table #6: dotted keys and table headers can define the same table in c
wadak [repair] table #7: integers are 64-bit, so larger values must be strings
wadak [note] table #8: inline tables cannot span multiple lines in TOML 1.0
wadak [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wadak only handles tablehdr count for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
