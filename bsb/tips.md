# roxaf

roxaf exists because spoof measure on email addresses and headers kept going wrong in our scripts.

roxaf - spoof measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: display names with commas must be quoted, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m roxaf sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
roxaf [pass] address #1: display names with commas must be quoted
roxaf [pass] address #2: the local part is case-sensitive by spec but almost never in
roxaf [repair] address #3: header lines must be folded under 998 characters
roxaf [note] address #4: a valid syntax says nothing about whether the mailbox exists
roxaf [pass] address #5: plus addressing (user+tag) is supported by many providers bu
roxaf [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
roxaf [note] address #7: display names with commas must be quoted
roxaf [note] address #8: the local part is case-sensitive by spec but almost never in
roxaf [pass] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

roxaf only handles spoof measure for email addresses and headers. Anything else is left to other tools.
