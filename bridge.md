# noqev

noqev is a Python utility that inspects email addresses and headers for dnsbl diff issues and returns a precise exit code.

noqev - dnsbl diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m noqev sample.email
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, header lines must be folded under 998 characters.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted.

## Sample output

```
noqev [note] address #1: internationalized addresses need SMTPUTF8 support end to end
noqev [repair] address #2: header lines must be folded under 998 characters
noqev [note] address #3: the local part is case-sensitive by spec but almost never in
noqev [note] address #4: plus addressing (user+tag) is supported by many providers bu
noqev [pass] address #5: a valid syntax says nothing about whether the mailbox exists
noqev [pass] address #6: display names with commas must be quoted
noqev [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
noqev [repair] address #8: header lines must be folded under 998 characters
noqev [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
