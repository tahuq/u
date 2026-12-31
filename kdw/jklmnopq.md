# hazid

hazid checks TOML files for dupkey hotspot problems and prints a short, stable report you can diff in CI.

hazid - dupkey hotspot for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m hazid sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
hazid [pass] table #1: dotted keys and table headers can define the same table in c
hazid [note] table #2: local date-times carry no offset and are easy to misread as 
hazid [pass] table #3: a table cannot be defined twice, even with the same keys
hazid [repair] table #4: integers are 64-bit, so larger values must be strings
hazid [pass] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
hazid [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
hazid [repair] table #7: dotted keys and table headers can define the same table in c
hazid [repair] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hazid only handles dupkey hotspot for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
