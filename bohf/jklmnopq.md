# zufol

I wrote zufol after the third time metadata overview in version strings broke a release; it is one TypeScript file.

zufol - metadata overview for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Running it

```sh
npx zufol sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/u
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence.

## Sample output

```
zufol [repair] version #1: pre-release versions sort before the release with the same c
zufol [repair] version #2: caret ranges treat 0.x versions differently from 1.x and abo
zufol [note] version #3: a leading v is common in tags but not part of the semver gra
zufol [repair] version #4: leading zeros in numeric fields are invalid
zufol [repair] version #5: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zufol only handles metadata overview for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
