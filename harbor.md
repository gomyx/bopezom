# bacuk

I wrote bacuk after the third time zoom stats in geographic coordinates broke a release; it is one Python file.

bacuk - zoom stats for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Running it

```sh
python -m bacuk sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, ring winding order matters in GeoJSON RFC 7946.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
bacuk [note] point #1: WGS84 and web mercator coordinates look alike but are not in
bacuk [pass] point #2: ring winding order matters in GeoJSON RFC 7946
bacuk [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
bacuk [repair] point #4: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bacuk only handles zoom stats for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
