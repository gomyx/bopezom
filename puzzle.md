# wuxin

I wrote wuxin after the third time hashbang watch in URLs broke a release; it is one Python file.

wuxin - hashbang watch for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m wuxin sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
wuxin [repair] URL #1: query parameter order is not significant to most servers but
wuxin [note] URL #2: internationalized domain names are compared in punycode form
wuxin [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
wuxin [note] URL #4: default ports (80, 443) are usually dropped in canonical for
wuxin [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wuxin [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
wuxin [repair] URL #7: query parameter order is not significant to most servers but
wuxin [pass] URL #8: internationalized domain names are compared in punycode form
wuxin [repair] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wuxin only handles hashbang watch for URLs. Anything else is left to other tools.
