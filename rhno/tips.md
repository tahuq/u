# bajud

bajud checks email addresses and headers for xmailer breakdown problems and prints a short, stable report you can diff in CI.

bajud - xmailer breakdown for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m bajud sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
bajud [pass] address #1: header lines must be folded under 998 characters
bajud [note] address #2: internationalized addresses need SMTPUTF8 support end to end
bajud [repair] address #3: a valid syntax says nothing about whether the mailbox exists
bajud [note] address #4: display names with commas must be quoted
bajud [pass] address #5: plus addressing (user+tag) is supported by many providers bu
bajud [pass] address #6: the local part is case-sensitive by spec but almost never in
bajud [note] address #7: header lines must be folded under 998 characters
bajud [note] address #8: internationalized addresses need SMTPUTF8 support end to end
bajud [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bajud only handles xmailer breakdown for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
