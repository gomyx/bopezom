# cewot

I wrote cewot after the third time alignment watch in email addresses and headers broke a release; it is one Python file.

cewot - alignment watch for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cewot sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
cewot [pass] address #1: a valid syntax says nothing about whether the mailbox exists
cewot [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
cewot [repair] address #3: display names with commas must be quoted
cewot [note] address #4: plus addressing (user+tag) is supported by many providers bu
cewot [pass] address #5: the local part is case-sensitive by spec but almost never in
cewot [repair] address #6: header lines must be folded under 998 characters
cewot [repair] address #7: a valid syntax says nothing about whether the mailbox exists
cewot [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
cewot [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
