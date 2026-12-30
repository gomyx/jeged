# hujod

I wrote hujod after the third time precision summary in measured quantities broke a release; it is one TypeScript file.

hujod - precision summary for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/jeged/releases) and [wiki](https://github.com/gomyx/jeged/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx hujod sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/jeged
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
hujod [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
hujod [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
hujod [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
hujod [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
hujod [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
hujod [note] quantity #6: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hujod only handles precision summary for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
