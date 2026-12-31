# dasab

I wrote dasab after the third time loxodrome hotspot in geographic coordinates broke a release; it is one Python file.

dasab - loxodrome hotspot for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dasab sample.geo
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
dasab [note] point #1: polygons that cross the antimeridian need special handling
dasab [pass] point #2: ring winding order matters in GeoJSON RFC 7946
dasab [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
dasab [note] point #4: WGS84 and web mercator coordinates look alike but are not in
dasab [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
dasab [note] point #6: degrees-minutes-seconds strings use several symbol conventio
dasab [pass] point #7: polygons that cross the antimeridian need special handling
dasab [repair] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dasab only handles loxodrome hotspot for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
