# mubuh

I wrote mubuh after the third time kml audit in geographic coordinates broke a release; it is one Python file.

mubuh - kml audit for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m mubuh sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/bopezom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
mubuh [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
mubuh [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
mubuh [repair] point #3: ring winding order matters in GeoJSON RFC 7946
mubuh [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
mubuh [pass] point #5: polygons that cross the antimeridian need special handling
mubuh [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
mubuh [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
mubuh [note] point #8: WGS84 and web mercator coordinates look alike but are not in
mubuh [repair] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mubuh only handles kml audit for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
