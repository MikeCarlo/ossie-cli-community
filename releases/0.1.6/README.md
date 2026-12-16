# semi-cli 0.1.6

Released **2026-12-16**. Install
[semi-cli 0.1.6 from PyPI](https://pypi.org/project/semi-cli/0.1.6/).
See the [GitHub release](https://github.com/MikeCarlo/semi-cli/releases/tag/v0.1.6).

## What's changed

- View a loaded converter's import or export options with
  `semi-cli <converter> --help` (or `-h`).
- Pass an extracted folder to `semi-cli compile` with `-i` / `--input` or as a
  positional argument.
- `to-ossie --extract` keeps the extracted folder and conversion report without
  retaining a duplicate full YAML file. The folder's root YAML is still needed
  for `compile`. Validation findings point to extracted item files when
  available.
- `--extract --no-overwrite` skips an existing extracted folder rather than
  replacing it.

The standalone `extract` command still keeps its original input file.
`--extract` can replace an earlier extraction, including hand edits, unless
`--no-overwrite` is used. As before, validation may be skipped if the
validator is unavailable or `--no-validate` is specified; review the report.
