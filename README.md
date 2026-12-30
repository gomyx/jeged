# kakak

I wrote kakak after the third time fold count in dates and durations broke a release; it is one TypeScript file.

kakak - fold count for dates and durations, in TypeScript

## Links

- [Releases](https://github.com/gomyx/jeged/releases) and [wiki](https://github.com/gomyx/jeged/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/jeged
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kakak sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
