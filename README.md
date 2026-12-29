# vecid

vecid grew out of a script I kept copying between projects to handle next stats in cron schedules.

vecid: compact cron utility for next stats (typescript)


## Links

- [Releases](https://github.com/fehoz/vosac/releases) and [wiki](https://github.com/fehoz/vosac/wiki)

## Install

```sh
npm install github:fehoz/vosac
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vecid input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because quiet hours spanning midnight need wrap-around logic. A related trap is that @reboot and other macros are not portable across schedulers.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides.

## Example report

```
vecid: expression 1: fix - quiet hours spanning midnight need wrap-around logic
vecid: expression 2: warn - @reboot and other macros are not portable across schedulers
vecid: expression 3: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
vecid: expression 4: fix - some implementations accept seconds as a sixth field and oth
vecid: expression 5: ok - daylight-saving transitions can skip or repeat a scheduled h
vecid: expression 6: fix - time zones must be explicit or the host clock decides
vecid: expression 7: ok - quiet hours spanning midnight need wrap-around logic
vecid: expression 8: ok - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
