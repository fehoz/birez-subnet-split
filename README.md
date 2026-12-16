# birez-subnet-split

birez-subnet-split is a small Python tool for subnet split on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

birez-subnet-split: compact net utility for subnet split (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about subnet split
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/birez-subnet-split/releases) and [wiki](https://github.com/fehoz/birez-subnet-split/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and IPv6 addresses have several valid textual forms for the same value.

## Usage

```sh
python -m birez-subnet-split input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/birez-subnet-split
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
birez-subnet-split: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
birez-subnet-split: record 2: ok - IPv6 addresses have several valid textual forms for the same
birez-subnet-split: record 3: warn - private and reserved ranges change slowly but do change (RFC
birez-subnet-split: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
birez-subnet-split: record 5: ok - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
