# rucot

rucot checks email addresses and headers for ehlohost findings problems and prints a short, stable report you can diff in CI.

rucot - ehlohost findings for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rucot sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
rucot [note] address #1: a valid syntax says nothing about whether the mailbox exists
rucot [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
rucot [note] address #3: display names with commas must be quoted
rucot [note] address #4: the local part is case-sensitive by spec but almost never in
rucot [repair] address #5: header lines must be folded under 998 characters
rucot [pass] address #6: plus addressing (user+tag) is supported by many providers bu
rucot [pass] address #7: a valid syntax says nothing about whether the mailbox exists
rucot [pass] address #8: internationalized addresses need SMTPUTF8 support end to end
rucot [pass] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
