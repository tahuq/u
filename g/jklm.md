# gobut

gobut checks geographic coordinates for raster layout problems and prints a short, stable report you can diff in CI.

gobut - raster layout for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m gobut sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
gobut [repair] point #1: polygons that cross the antimeridian need special handling
gobut [note] point #2: WGS84 and web mercator coordinates look alike but are not in
gobut [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
gobut [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
gobut [note] point #5: ring winding order matters in GeoJSON RFC 7946
gobut [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
gobut [note] point #7: polygons that cross the antimeridian need special handling
gobut [repair] point #8: WGS84 and web mercator coordinates look alike but are not in
gobut [repair] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gobut only handles raster layout for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
