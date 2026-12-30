# cilaj

I wrote cilaj after the third time srv report in DNS records broke a release; it is one TypeScript file.

cilaj - srv report for DNS records, in TypeScript

## Links

- [Releases](https://github.com/gomyx/jeged/releases) and [wiki](https://github.com/gomyx/jeged/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx cilaj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:gomyx/jeged
```

Single file, standard library only. Works on Node 20 or newer.
