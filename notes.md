# liwog

liwog checks environment files for flag fix problems and prints a short, stable report you can diff in CI.

liwog: compact env utility for flag fix (typescript)


## Links

- [Releases](https://github.com/fehoz/vosac/releases) and [wiki](https://github.com/fehoz/vosac/wiki)

## Install

```sh
npm install github:fehoz/vosac
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx liwog input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, export prefixes are accepted by some loaders and not others.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed.

## Example report

```
liwog: variable 1: warn - variable expansion like ${VAR} is loader-specific
liwog: variable 2: warn - export prefixes are accepted by some loaders and not others
liwog: variable 3: fix - multi-line values need quotes and are often mishandled
liwog: variable 4: ok - duplicate keys silently override earlier ones
liwog: variable 5: ok - .env files have no single standard for quoting or escaping
liwog: variable 6: ok - secrets end up in .env files that get committed
liwog: variable 7: warn - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
