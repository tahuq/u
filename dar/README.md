# kedab

kedab checks version strings for advisory findings problems and prints a short, stable report you can diff in CI.

kedab - advisory findings for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kedab sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
kedab [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
kedab [repair] version #2: numeric pre-release identifiers compare numerically, others 
kedab [note] version #3: pre-release versions sort before the release with the same c
kedab [repair] version #4: a leading v is common in tags but not part of the semver gra
kedab [pass] version #5: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kedab only handles advisory findings for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

kedab only handles advisory findings for version strings. Anything else is left to other tools.
