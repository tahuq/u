# bolir

I wrote bolir after the third time tebi hygiene in measured quantities broke a release; it is one TypeScript file.

bolir - tebi hygiene for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Getting it

```sh
npm install github:tahuq/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bolir sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, the abbreviation m can mean metre or minute depending on context.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
bolir [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
bolir [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
bolir [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
bolir [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
bolir [note] quantity #5: floating-point rounding makes repeated unit conversion drift
bolir [pass] quantity #6: dimensionless ratios still need a stated base to compare
bolir [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
bolir [note] quantity #8: the abbreviation m can mean metre or minute depending on con
bolir [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
