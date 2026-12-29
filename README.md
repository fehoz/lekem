# lekem

This repository holds lekem, a dependency-free TypeScript helper that makes lease score on cron schedules predictable.

lekem: compact cron utility for lease score (typescript)


## Links

- [Releases](https://github.com/fehoz/lekem/releases) and [wiki](https://github.com/fehoz/lekem/wiki)

## Usage

```sh
npx lekem input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because time zones must be explicit or the host clock decides. A related trap is that some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:fehoz/lekem
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers.

## Example report

```
lekem: expression 1: warn - time zones must be explicit or the host clock decides
lekem: expression 2: ok - some implementations accept seconds as a sixth field and oth
lekem: expression 3: warn - daylight-saving transitions can skip or repeat a scheduled h
lekem: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
lekem: expression 5: warn - quiet hours spanning midnight need wrap-around logic
lekem: expression 6: warn - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
