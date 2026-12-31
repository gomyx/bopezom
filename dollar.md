# tiviz

tiviz is a Python utility that inspects URLs for ftp count issues and returns a precise exit code.

tiviz - ftp count for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tiviz sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while default ports (80, 443) are usually dropped in canonical form.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
tiviz [pass] URL #1: internationalized domain names are compared in punycode form
tiviz [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
tiviz [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
tiviz [repair] URL #4: query parameter order is not significant to most servers but
tiviz [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tiviz [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
tiviz [repair] URL #7: internationalized domain names are compared in punycode form
tiviz [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
tiviz [pass] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
