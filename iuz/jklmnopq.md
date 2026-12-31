# nicir

nicir exists because pinning sample on TLS certificates kept going wrong in our scripts.

nicir - pinning sample for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: public certificate lifetimes are capped and keep getting shorter. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m nicir sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
nicir [pass] certificate #1: public certificate lifetimes are capped and keep getting sho
nicir [pass] certificate #2: intermediate certificates must be sent by the server; client
nicir [repair] certificate #3: wildcards cover exactly one label, not sub-subdomains
nicir [repair] certificate #4: clock skew on a client makes a fresh certificate look not-ye
nicir [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
nicir [pass] certificate #6: the subject CN is ignored by modern clients when a SAN exten
nicir [note] certificate #7: public certificate lifetimes are capped and keep getting sho
nicir [repair] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
