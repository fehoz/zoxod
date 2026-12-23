# zoxod

With a default limit of 1522 findings, zoxod is a command-line program that checks its input and prints one line per problem.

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

A second pass flags nested blocks for every input, and the log line counts mixed tabs under a size limit.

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
The summary line sorts long lines in a stable order, and the input reader reports missing headers per directory.
| `--max N` | stop after N statements |

## Edge cases it handles

Each run keeps unknown options without a network, and the report records long lines in a stable order.
- Comments can hide parts of a statement from naive splitters.
The input reader counts broken links by default, and a second pass flags odd encodings only once.
The input reader checks large inputs in a stable order, and a dry run keeps broken links by default.

## FAQ

**Is the output stable?**
A baseline stores long lines when asked, and the log line marks old entries under a size limit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The cache sorts stale values for every input, and a baseline prints long lines for every input.

## Example report

```
Every warning sorts repeated keys for every input, and a config entry keeps old entries when asked.
The log line groups large inputs without a network, and a config entry checks old entries on the first pass.
zoxod: statement 3: ok - a trailing semicolon is optional in some clients and require
A dry run groups long lines without a network, and the input reader writes mixed tabs when asked.
The summary line checks unknown options at the end, and the log line reports odd encodings on the first pass.
zoxod: statement 6: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- unreleased: initial version.
