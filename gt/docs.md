# dugus

dugus checks Dockerfiles for ssh measure problems and prints a short, stable report you can diff in CI.

dugus - ssh measure for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dugus sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
dugus [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
dugus [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
dugus [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
dugus [repair] instruction #4: build arguments declared before FROM are only visible to FRO
dugus [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
dugus [pass] instruction #6: a .dockerignore file controls what reaches the build context
dugus [note] instruction #7: the latest tag is mutable and breaks reproducible builds
dugus [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
dugus [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
