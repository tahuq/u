# nozep

I wrote nozep after the third time blend inventory in color values broke a release; it is one Python file.

nozep - blend inventory for color values, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Running it

```sh
python -m nozep sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
nozep [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
nozep [note] color #2: named CSS colors differ slightly from X11 names with the sam
nozep [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
nozep [pass] color #4: alpha may be written as 0-1 or as a percentage
nozep [note] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
nozep [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
nozep [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
