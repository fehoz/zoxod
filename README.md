# zoxod

zoxod is a small Python tool for page freelist on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

zoxod: compact sql utility for page freelist (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/zoxod/releases)
- [Wiki](https://github.com/fehoz/zoxod/wiki)

## Why

Two details cause most bugs here. First, NULL comparisons need IS NULL, not =. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/zoxod
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zoxod input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N statements |

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
zoxod: statement 1: fix - NULL comparisons need IS NULL, not =
zoxod: statement 2: ok - keywords are case-insensitive but identifiers may not be
zoxod: statement 3: ok - a trailing semicolon is optional in some clients and require
zoxod: statement 4: fix - comments can hide parts of a statement from naive splitters
zoxod: statement 5: warn - string literals may contain semicolons
zoxod: statement 6: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- unreleased: initial version.
