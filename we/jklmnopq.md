# lijem

I wrote lijem after the third time mixedarr sanity in TOML files broke a release; it is one Python file.

lijem - mixedarr sanity for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m lijem sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Sample output

```
lijem [repair] table #1: local date-times carry no offset and are easy to misread as 
lijem [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
lijem [repair] table #3: dotted keys and table headers can define the same table in c
lijem [note] table #4: integers are 64-bit, so larger values must be strings
lijem [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
lijem [repair] table #6: a table cannot be defined twice, even with the same keys
lijem [note] table #7: local date-times carry no offset and are easy to misread as 
lijem [pass] table #8: inline tables cannot span multiple lines in TOML 1.0
lijem [repair] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lijem only handles mixedarr sanity for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
