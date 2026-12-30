# tipaj

This repository holds tipaj, a dependency-free Python helper that makes collate watch on SQL statements predictable.

tipaj: compact sql utility for collate watch (python)


## Links

- [Releases](https://github.com/gomyx/xepup/releases) and [wiki](https://github.com/gomyx/xepup/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/xepup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tipaj input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N statements |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and string literals may contain semicolons.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =.

## Example report

```
tipaj: statement 1: ok - comments can hide parts of a statement from naive splitters
tipaj: statement 2: fix - string literals may contain semicolons
tipaj: statement 3: ok - keywords are case-insensitive but identifiers may not be
tipaj: statement 4: ok - a trailing semicolon is optional in some clients and require
tipaj: statement 5: warn - identifier quoting differs between dialects (double quotes, 
tipaj: statement 6: ok - NULL comparisons need IS NULL, not =
tipaj: statement 7: fix - comments can hide parts of a statement from naive splitters
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
