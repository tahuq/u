# bepal

bepal is a Python utility that inspects TLS certificates for ed25519 leak issues and returns a precise exit code.

bepal - ed25519 leak for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m bepal sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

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
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
bepal [repair] certificate #1: intermediate certificates must be sent by the server; client
bepal [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
bepal [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
bepal [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
bepal [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
bepal [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
bepal [note] certificate #7: intermediate certificates must be sent by the server; client
bepal [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
bepal [pass] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
