# soron

soron is a small Python tool for json stats on log files: it reads input, reports what it finds, and exits with a clear status code.

soron: compact log utility for json stats (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about json stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/soron/releases) and [wiki](https://github.com/fehoz/soron/wiki)

## Usage

```sh
python -m soron input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/soron
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
soron: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
soron: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
soron: line 3: warn - time zones are often implied rather than written
soron: line 4: ok - log rotation can split one event across two files
soron: line 5: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
