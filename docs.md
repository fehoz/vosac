# nivur

nivur checks log files for ansi lint problems and prints a short, stable report you can diff in CI.

nivur: compact log utility for ansi lint (python)


## Links

- [Releases](https://github.com/fehoz/vosac/releases) and [wiki](https://github.com/fehoz/vosac/wiki)

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m nivur input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/vosac
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
nivur: line 1: fix - time zones are often implied rather than written
nivur: line 2: warn - multi-line stack traces break line-oriented tools
nivur: line 3: warn - log rotation can split one event across two files
nivur: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
nivur: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
nivur: line 6: warn - timestamps come in several formats in the same file once ser
nivur: line 7: ok - time zones are often implied rather than written
nivur: line 8: fix - multi-line stack traces break line-oriented tools
nivur: line 9: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

nivur only handles ansi lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
