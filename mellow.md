# vacig

vacig is a Python utility that inspects email addresses and headers for ehlohost score issues and returns a precise exit code.

vacig - ehlohost score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vacig sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
vacig [pass] address #1: a valid syntax says nothing about whether the mailbox exists
vacig [repair] address #2: the local part is case-sensitive by spec but almost never in
vacig [pass] address #3: plus addressing (user+tag) is supported by many providers bu
vacig [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
vacig [repair] address #5: header lines must be folded under 998 characters
vacig [repair] address #6: display names with commas must be quoted
vacig [repair] address #7: a valid syntax says nothing about whether the mailbox exists
vacig [pass] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
