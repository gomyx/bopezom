# pehaw

pehaw is a Python utility that inspects URLs for maxlen diff issues and returns a precise exit code.

pehaw - maxlen diff for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Running it

```sh
python -m pehaw sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
pehaw [repair] URL #1: query parameter order is not significant to most servers but
pehaw [note] URL #2: default ports (80, 443) are usually dropped in canonical for
pehaw [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
pehaw [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
pehaw [pass] URL #5: internationalized domain names are compared in punycode form
pehaw [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
pehaw [pass] URL #7: query parameter order is not significant to most servers but
pehaw [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
