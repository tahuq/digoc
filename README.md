# digoc

digoc validates monetary amounts for discount trace and reports problems in a stable, sortable format.

Discount trace checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about discount trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/digoc/releases) and [wiki](https://github.com/tahuq/digoc/wiki)

## The problem

What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, splitting an amount three ways must place the leftover cent somewhere.

## Quick start

```sh
python -m digoc sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- A symbol like $ is shared by many currencies.
- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/digoc
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[FIXABLE] digoc amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] digoc amount=2 splitting an amount three ways must place the leftover cent 
[FIXABLE] digoc amount=3 currencies have different minor units: JPY has none, KWD has
[FIXABLE] digoc amount=4 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

digoc only handles discount trace for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
