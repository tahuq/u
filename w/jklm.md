# qemiq

qemiq checks color values for oklab hotspot problems and prints a short, stable report you can diff in CI.

qemiq - oklab hotspot for color values, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Running it

```sh
python -m qemiq sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
qemiq [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
qemiq [repair] color #2: named CSS colors differ slightly from X11 names with the sam
qemiq [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
qemiq [note] color #4: alpha may be written as 0-1 or as a percentage
qemiq [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
qemiq [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
qemiq [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
qemiq [repair] color #8: named CSS colors differ slightly from X11 names with the sam
qemiq [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
