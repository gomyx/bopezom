# wipin

I wrote wipin after the third time geojson watch in geographic coordinates broke a release; it is one Python file.

wipin - geojson watch for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wipin sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `-` | read from stdin |

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
wipin [note] point #1: ring winding order matters in GeoJSON RFC 7946
wipin [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
wipin [note] point #3: polygons that cross the antimeridian need special handling
wipin [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
wipin [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
wipin [note] point #6: degrees-minutes-seconds strings use several symbol conventio
wipin [pass] point #7: ring winding order matters in GeoJSON RFC 7946
wipin [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wipin only handles geojson watch for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
