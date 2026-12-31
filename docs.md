# zuric

zuric is a Python utility that inspects Dockerfiles for alpine catalog issues and returns a precise exit code.

zuric - alpine catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m zuric sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
zuric [note] instruction #1: the latest tag is mutable and breaks reproducible builds
zuric [note] instruction #2: build arguments declared before FROM are only visible to FRO
zuric [repair] instruction #3: a .dockerignore file controls what reaches the build context
zuric [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
zuric [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
zuric [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
zuric [note] instruction #7: the latest tag is mutable and breaks reproducible builds
zuric [pass] instruction #8: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zuric only handles alpine catalog for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
