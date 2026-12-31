# cacaf

cacaf checks measured quantities for milli sample problems and prints a short, stable report you can diff in CI.

cacaf - milli sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/u/releases) and [wiki](https://github.com/tahuq/u/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/u
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cacaf sample.units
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
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
cacaf [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
cacaf [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
cacaf [note] quantity #3: US customary and imperial gallons differ by about 20 percent
cacaf [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
cacaf [pass] quantity #5: dimensionless ratios still need a stated base to compare
cacaf [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cacaf only handles milli sample for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
