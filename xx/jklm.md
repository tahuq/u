# sakim

sakim is a Python utility that inspects email addresses and headers for arc checkup issues and returns a precise exit code.

sakim - arc checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sakim sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
sakim [note] address #1: plus addressing (user+tag) is supported by many providers bu
sakim [note] address #2: a valid syntax says nothing about whether the mailbox exists
sakim [repair] address #3: display names with commas must be quoted
sakim [pass] address #4: the local part is case-sensitive by spec but almost never in
sakim [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
sakim [repair] address #6: header lines must be folded under 998 characters
sakim [note] address #7: plus addressing (user+tag) is supported by many providers bu
sakim [pass] address #8: a valid syntax says nothing about whether the mailbox exists
sakim [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
