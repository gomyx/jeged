# wapep

I wrote wapep after the third time doc stats in YAML documents broke a release; it is one TypeScript file.

wapep - doc stats for YAML documents, in TypeScript

## Links

- [Releases](https://github.com/gomyx/jeged/releases) and [wiki](https://github.com/gomyx/jeged/wiki)

## Getting it

```sh
npm install github:gomyx/jeged
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wapep sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
