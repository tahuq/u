# mojag

I wrote mojag after the third time seccomp scorecard in Dockerfiles broke a release; it is one Python file.

mojag - seccomp scorecard for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/u
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mojag sample.docker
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
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
mojag [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
mojag [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
mojag [note] instruction #3: build arguments declared before FROM are only visible to FRO
mojag [pass] instruction #4: a .dockerignore file controls what reaches the build context
mojag [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
mojag [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
mojag [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
