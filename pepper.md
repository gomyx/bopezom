# coril

I wrote coril after the third time loopback sort in URLs broke a release; it is one Python file.

coril - loopback sort for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m coril sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
coril [repair] URL #1: query parameter order is not significant to most servers but
coril [repair] URL #2: internationalized domain names are compared in punycode form
coril [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
coril [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
coril [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
coril [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
coril [repair] URL #7: query parameter order is not significant to most servers but
coril [pass] URL #8: internationalized domain names are compared in punycode form
coril [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

coril only handles loopback sort for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
