# gobil

gobil is a TypeScript utility that inspects YAML documents for newline leak issues and returns a precise exit code.

gobil - newline leak for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Running it

```sh
npx gobil sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:tahuq/u
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
gobil [pass] document #1: the Norway problem: unquoted NO, off and y become booleans u
gobil [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gobil [note] document #3: a document can hold several streams separated by ---
gobil [pass] document #4: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gobil only handles newline leak for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
