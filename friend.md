# pogeg

I wrote pogeg after the third time pfs stats in TLS certificates broke a release; it is one Python file.

pogeg - pfs stats for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m pogeg sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
pogeg [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
pogeg [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
pogeg [pass] certificate #3: the subject CN is ignored by modern clients when a SAN exten
pogeg [pass] certificate #4: intermediate certificates must be sent by the server; client
pogeg [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
pogeg [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
pogeg [pass] certificate #7: public certificate lifetimes are capped and keep getting sho
pogeg [repair] certificate #8: wildcards cover exactly one label, not sub-subdomains
pogeg [note] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
