# tipad

tipad is a Python utility that inspects email addresses and headers for smarthost sweep issues and returns a precise exit code.

tipad - smarthost sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tipad sample.email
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
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
tipad [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
tipad [note] address #2: plus addressing (user+tag) is supported by many providers bu
tipad [note] address #3: header lines must be folded under 998 characters
tipad [repair] address #4: a valid syntax says nothing about whether the mailbox exists
tipad [repair] address #5: display names with commas must be quoted
tipad [note] address #6: the local part is case-sensitive by spec but almost never in
tipad [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
tipad [pass] address #8: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
