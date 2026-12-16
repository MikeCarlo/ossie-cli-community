# semi-cli 0.1.5

Released **2026-12-16**. Install
[semi-cli 0.1.5 from PyPI](https://pypi.org/project/semi-cli/0.1.5/).

## Rename to `semi-cli` and Apache trademark compliance

- Renamed the package, CLI command, and Python module from `ossie-cli` to
  **`semi-cli`** (**Semantic Interchange CLI**) for independent third-party
  branding aligned with [Apache Software Foundation](https://www.apache.org/)
  trademark guidelines.
- Moved the documentation site to [semi-cli.tips](https://semi-cli.tips/) and
  updated agent skills to `semi-convert`, `semi-edit`, and `semi-validate`.
- Added explicit non-affiliation notices, Apache trademark attributions, and
  direct links to [Apache Ossie (incubating)](https://ossie.apache.org/) across
  the PyPI package metadata, website, and documentation.

## Upgrading from `ossie-cli`

Install `semi-cli` with `pipx` and remove the old package:

```text
pipx install semi-cli
pipx uninstall ossie-cli
semi-cli --version
```

Existing workspaces continue working without reloading converters: `semi-cli`
uses `semi-cli.toml` and `.semi-cli.json` by default, and automatically falls
back to reading existing `ossie-cli.toml` config files and `.ossie-cli.json`
converter manifests.
