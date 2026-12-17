# kupub

Use kupub when you want quote scan on INI and config files to fail loudly in CI instead of quietly in production.

Quote scan checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about quote scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kupub/releases) and [wiki](https://github.com/tahuq/kupub/wiki)

## The problem

What goes wrong in practice: inline comments after a value are part of the value for some parsers; and separately, keys outside any section are accepted by some parsers and rejected by others.

## Quick start

```sh
python -m kupub sample.ini
```

From code:

```python
from main import run

code = run(["--stop", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Repeated keys either override, append or raise, depending on the library.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.
- Line continuation with leading whitespace is a Python configparser feature.

## Setup

```sh
pip install git+https://github.com/tahuq/kupub
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N settings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[FIXABLE] kupub setting=1 inline comments after a value are part of the value for some
[FIXABLE] kupub setting=2 keys outside any section are accepted by some parsers and re
[OK] kupub setting=3 repeated keys either override, append or raise, depending on
[WARN] kupub setting=4 there is no INI standard; every parser picks its own comment
[WARN] kupub setting=5 section names may or may not be case-sensitive
[FIXABLE] kupub setting=6 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
