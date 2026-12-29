# vosac

Need skew diff for cron schedules without pulling in a framework? vosac does that one job in plain TypeScript.

vosac: compact cron utility for skew diff (typescript)


## Links

- [Releases](https://github.com/fehoz/vosac/releases) and [wiki](https://github.com/fehoz/vosac/wiki)

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, time zones must be explicit or the host clock decides.

## Usage

```sh
npx vosac input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/vosac
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
vosac: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
vosac: expression 2: fix - time zones must be explicit or the host clock decides
vosac: expression 3: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
vosac: expression 4: warn - some implementations accept seconds as a sixth field and oth
vosac: expression 5: ok - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

vosac only handles skew diff for cron schedules. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
