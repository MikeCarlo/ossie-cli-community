# ossie-cli 0.1.4

**Status: Unreleased.** This is the first entry in the public community
release history. Check [PyPI](https://pypi.org/project/ossie-cli/) for the
latest installable version.

## CLI improvements

- On Windows, `load` now detects path-length failures and suggests retrying
  with a short `--converters-dir`, such as `C:\ossie`.
- The `to-ossie` summary shows the single YAML document, whether separate
  item files were extracted, conversion warnings, and the report path. It
  calls out skipped validation and reminds users that schema validity does
  not mean lossless conversion.

## Documentation

- Agent guidance now defines **serialize the files** as running
  `ossie-cli extract` to produce a root YAML file plus separate item files.
  Use `compile` to merge them back into one document.
- The [public guide](https://ossie-cli.tips/) and agent skills now live in
  the community repository. The import guidance covers safe preview,
  overwrite protection, validation, and reviewing conversion reports.
