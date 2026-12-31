# pazog

pazog is a Python utility that inspects email addresses and headers for mbox lint issues and returns a precise exit code.

pazog - mbox lint for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pazog sample.email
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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
pazog [note] address #1: internationalized addresses need SMTPUTF8 support end to end
pazog [pass] address #2: plus addressing (user+tag) is supported by many providers bu
pazog [pass] address #3: the local part is case-sensitive by spec but almost never in
pazog [note] address #4: display names with commas must be quoted
pazog [pass] address #5: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pazog only handles mbox lint for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
