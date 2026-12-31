# wumok

wumok is a Python utility that inspects email addresses and headers for ehlohost stats issues and returns a precise exit code.

wumok - ehlohost stats for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m wumok sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
wumok [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
wumok [repair] address #2: plus addressing (user+tag) is supported by many providers bu
wumok [note] address #3: the local part is case-sensitive by spec but almost never in
wumok [repair] address #4: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

wumok only handles ehlohost stats for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest address that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
