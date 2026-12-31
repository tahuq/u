# zuhob

zuhob checks geographic coordinates for dem sample problems and prints a short, stable report you can diff in CI.

zuhob - dem sample for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m zuhob sample.geo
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
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
zuhob [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
zuhob [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
zuhob [pass] point #3: ring winding order matters in GeoJSON RFC 7946
zuhob [repair] point #4: polygons that cross the antimeridian need special handling
zuhob [note] point #5: WGS84 and web mercator coordinates look alike but are not in
zuhob [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
zuhob [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
zuhob [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zuhob only handles dem sample for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
