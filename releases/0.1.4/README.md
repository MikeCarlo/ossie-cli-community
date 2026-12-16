# ossie-cli 0.1.4 (historical; renamed to `semi-cli` in 0.1.5)

Released **2026-12-15**. This is the first entry in the public community
release history, originally published under the package name `ossie-cli` before
the project was renamed to [`semi-cli`](https://pypi.org/project/semi-cli/).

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
- The [public guide](https://semi-cli.tips/) and agent skills now live in
  the community repository. The import guidance covers safe preview,
  overwrite protection, validation, and reviewing conversion reports.

## Release process

The release was published from the matching `v0.1.4` tag after the build and
cross-platform smoke tests passed. Commits to `main` run package tests and
build artifacts only; pushing a `v<version>` tag matching
`cli/pyproject.toml` triggers the release and PyPI publication.
