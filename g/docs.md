# vukup

vukup is a Python utility that inspects geographic coordinates for bearing roster issues and returns a precise exit code.

vukup - bearing roster for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m vukup sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
vukup [repair] point #1: ring winding order matters in GeoJSON RFC 7946
vukup [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
vukup [pass] point #3: degrees-minutes-seconds strings use several symbol conventio
vukup [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
vukup [repair] point #5: polygons that cross the antimeridian need special handling
vukup [note] point #6: WGS84 and web mercator coordinates look alike but are not in
vukup [pass] point #7: ring winding order matters in GeoJSON RFC 7946
vukup [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

vukup only handles bearing roster for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
