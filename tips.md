# foxen

Need dup guard for JSON documents without pulling in a framework? foxen does that one job in plain TypeScript.

foxen: compact json utility for dup guard (typescript)


## Links

- [Releases](https://github.com/fehoz/vosac/releases) and [wiki](https://github.com/fehoz/vosac/wiki)

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Usage

```sh
npx foxen input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:fehoz/vosac
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N documents |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
foxen: document 1: fix - deeply nested arrays can exhaust a recursive parser's stack
foxen: document 2: ok - a UTF-8 byte order mark before the first brace breaks many s
foxen: document 3: warn - NaN and Infinity are not valid JSON even though JavaScript c
foxen: document 4: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
foxen: document 5: ok - duplicate object keys are legal per RFC 8259 but most parser
foxen: document 6: warn - key order is not significant, so canonical output needs an e
foxen: document 7: fix - deeply nested arrays can exhaust a recursive parser's stack
foxen: document 8: warn - a UTF-8 byte order mark before the first brace breaks many s
foxen: document 9: ok - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
