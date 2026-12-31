# huzaz

huzaz is a Python utility that inspects email addresses and headers for footer overview issues and returns a precise exit code.

huzaz - footer overview for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m huzaz sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
huzaz [repair] address #1: a valid syntax says nothing about whether the mailbox exists
huzaz [pass] address #2: header lines must be folded under 998 characters
huzaz [pass] address #3: display names with commas must be quoted
huzaz [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
huzaz [pass] address #5: the local part is case-sensitive by spec but almost never in
huzaz [repair] address #6: plus addressing (user+tag) is supported by many providers bu
huzaz [pass] address #7: a valid syntax says nothing about whether the mailbox exists
huzaz [pass] address #8: header lines must be folded under 998 characters
huzaz [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

huzaz only handles footer overview for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
