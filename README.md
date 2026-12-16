# varat

varat validates archives for gzip fix and reports problems in a stable, sortable format.

Gzip fix checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/varat/releases) and [wiki](https://github.com/tahuq/varat/wiki)

## Quick start

```sh
python -m varat sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

The central directory at the end of a zip is the authoritative index. That alone justifies a check. Add the fact that timestamps in zip have two-second resolution and no time zone.

## Setup

```sh
pip install git+https://github.com/tahuq/varat
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- A small archive can expand to a huge size (decompression bombs).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N entrys |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] varat entry=1 the central directory at the end of a zip is the authoritati
[WARN] varat entry=2 timestamps in zip have two-second resolution and no time zon
[FIXABLE] varat entry=3 tar stores Unix permissions and owners that zip usually does
[WARN] varat entry=4 a small archive can expand to a huge size (decompression bom
[WARN] varat entry=5 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] varat entry=6 entries with ../ in the name can write outside the target di
[FIXABLE] varat entry=7 the central directory at the end of a zip is the authoritati
[WARN] varat entry=8 timestamps in zip have two-second resolution and no time zon
[WARN] varat entry=9 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
