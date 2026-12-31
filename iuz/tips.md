# jetop

I wrote jetop after the third time fragid measure in URLs broke a release; it is one Python file.

jetop - fragid measure for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m jetop sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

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

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
jetop [pass] URL #1: internationalized domain names are compared in punycode form
jetop [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jetop [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
jetop [note] URL #4: query parameter order is not significant to most servers but
jetop [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
jetop [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
jetop [note] URL #7: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jetop only handles fragid measure for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
