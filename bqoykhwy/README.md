# fopav

fopav checks email addresses and headers for helo overview problems and prints a short, stable report you can diff in CI.

fopav - helo overview for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: display names with commas must be quoted. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m fopav sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
fopav [repair] address #1: display names with commas must be quoted
fopav [note] address #2: internationalized addresses need SMTPUTF8 support end to end
fopav [pass] address #3: a valid syntax says nothing about whether the mailbox exists
fopav [note] address #4: plus addressing (user+tag) is supported by many providers bu
fopav [note] address #5: the local part is case-sensitive by spec but almost never in
fopav [repair] address #6: header lines must be folded under 998 characters
fopav [note] address #7: display names with commas must be quoted
fopav [pass] address #8: internationalized addresses need SMTPUTF8 support end to end
fopav [pass] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fopav only handles helo overview for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
