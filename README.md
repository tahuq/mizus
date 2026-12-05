# mizus

Use mizus when you want sec diff on INI and config files to fail loudly in CI instead of quietly in production.

Sec diff checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sec diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mizus/releases) and [wiki](https://github.com/tahuq/mizus/wiki)

## The problem

Edge cases drive this project. Example one: line continuation with leading whitespace is a Python configparser feature. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Setup

```sh
pip install git+https://github.com/tahuq/mizus
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mizus sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N settings |

## Checks

- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Section names may or may not be case-sensitive.

## Example run

```
[FIXABLE] mizus setting=1 line continuation with leading whitespace is a Python config
[FIXABLE] mizus setting=2 keys outside any section are accepted by some parsers and re
[FIXABLE] mizus setting=3 repeated keys either override, append or raise, depending on
[WARN] mizus setting=4 there is no INI standard; every parser picks its own comment
[WARN] mizus setting=5 inline comments after a value are part of the value for some
[OK] mizus setting=6 section names may or may not be case-sensitive
[WARN] mizus setting=7 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
