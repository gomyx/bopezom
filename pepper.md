# vifiz

I wrote vifiz after the third time unescape scan in URLs broke a release; it is one Python file.

vifiz - unescape scan for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vifiz sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
vifiz [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
vifiz [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
vifiz [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vifiz [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
vifiz [note] URL #5: query parameter order is not significant to most servers but
vifiz [note] URL #6: internationalized domain names are compared in punycode form
vifiz [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
vifiz [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
