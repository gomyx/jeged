# totab

totab is a TypeScript utility that inspects dates and durations for business diff issues and returns a precise exit code.

totab - business diff for dates and durations, in TypeScript

## Links

- [Releases](https://github.com/gomyx/jeged/releases) and [wiki](https://github.com/gomyx/jeged/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx totab sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/jeged
```

Single file, standard library only. Works on Node 20 or newer.
