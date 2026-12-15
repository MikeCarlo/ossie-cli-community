# Agents start here: ossie-cli

Use this local CLI to move **semantic metadata**, not rows of data. It runs
selected [Apache Ossie converters](https://github.com/apache/ossie-converters)
and uses the [Apache Ossie spec](https://github.com/apache/ossie) to check
the YAML they exchange. This repository supplies the runner, adapters, file
editing tools and reports. It is not the upstream converter project.

## Install and choose a workspace

Use Python 3.11.4+. Check `ossie-cli --version` first. If the command is
missing, install [ossie-cli from PyPI](https://pypi.org/project/ossie-cli/)
with `pipx`. No clone, GitHub sign-in, or separate `uv` install is needed.

```text
pipx install ossie-cli
ossie-cli --version
```

Pin the package version in reproducible jobs, for example
`pipx install ossie-cli==0.1.3`.

Converters then load into `cli/converters` under the current folder unless
`ossie-cli.toml` sets `converters_dir`. Developers who run and build the CLI
locally use a clone instead: `git clone https://github.com/MikeCarlo/ossie-cli.git`,
`cd ossie-cli`, `uv tool install ./cli` (or prefix commands with
`uv run --project cli` from the repository root).

```text
ossie-cli loaded
ossie-cli list --json
```

`loaded` reads local versions. `list` consults GitHub or its one-hour cache;
use `supported` to choose `yes` (import), `export`, or `yes + export`.
An adapter is not a guarantee that a newer upstream command still matches.
Run `ossie-cli COMMAND --help` for exact arguments.

Work from the nearest parent with `ossie-cli.toml` or `cli/converters`.
Elsewhere put `--converters-dir PATH` **after** each command except `extract`.
Use explicit input and output paths. Quote paths containing spaces.

## Choose a task

| User needs | Skill | What to run |
| --- | --- | --- |
| Import a vendor model or export Ossie | [ossie-convert](.github/skills/ossie-convert/SKILL.md) | `load`, `to-ossie` (`run`), `from-ossie` (`export`) |
| Serialize an Ossie YAML model into separate files, or edit individual items | [ossie-edit](.github/skills/ossie-edit/SKILL.md) | `extract` to serialize; `validate` and `compile` to verify |
| Check YAML or diagnose errors | [ossie-validate](.github/skills/ossie-validate/SKILL.md) | `validate -i PATH --format json` |

In an Ossie workflow, **"serialize the files"** or a request for **"serialized
files"** means run `ossie-cli extract -i MODEL.ossie.yaml -o NEW_FOLDER`. This
keeps the original and writes a root YAML file plus separate YAML files for
items such as datasets, metrics, and relationships. `compile` does the reverse.

For imports choose `microsoft` (BIM, PBIP or TMDL folder), `dbt`
(`semantic_manifest.json`), `cube` or `omni` (model path), or register
`snowflake_table` for a folder of DESCRIBE JSON. `snowflake` is an **export**
adapter for Cortex Analyst YAML. The `databricks` adapter expects a version
with Metric View `import` and `export` verbs. Check compatibility before use.

Load only a missing, trusted converter with `ossie-cli load NAME`. This uses
the network, installs dependencies and can change the workspace's shared
spec revision. `--local PATH` registers a Python project in place and does
not fetch the spec. Select a loaded version with `NAME@VERSION`; the newest
upstream commit wins by default, not the most recent install.
After loading, run `ossie-cli loaded` again to confirm the version. On Windows,
if `load` reports a path-length error, retry with a short directory you can
write to, such as `ossie-cli load NAME --converters-dir C:\ossie`. Use that
directory for subsequent converter and validation commands. Microsoft PBIP
and TMDL conversion requires the .NET 10 SDK for a full load. The Microsoft
converter handles semantic models, **not report visuals**.

## Example: validate and export the included model

Run the load step if needed. Use a fresh output path. Stop on a nonzero exit.
Use `orders.ossie.yaml` from the documentation site's Quickstart, or
`docs/site/orders.ossie.yaml` in a clone. Use the actual path to the model.

```text
ossie-cli load snowflake
ossie-cli validate -i orders.ossie.yaml --format json
ossie-cli from-ossie snowflake -i orders.ossie.yaml -o out/orders.yml
```

## Guardrails and handoff

- Respect existing edits. Get explicit approval before `drop`, `--force`,
  replacing files or `to-ossie --extract` (it replaces prior extractions).
  `drop NAME` removes **all** managed versions and forks of that exact name.
- `to-ossie` writes to a **folder**; `from-ossie` writes one **file**.
  Preview imports with `--dry-run`, then use `--no-overwrite`. Check for
  skipped models. A normal import writes one YAML document per model. If
  separate item files are requested, run `extract` on the generated YAML into
  a fresh folder. Ask before replacing an extraction or using `--force`.
- `to-ossie` and `compile` can leave files after failure or skip validation
  if dependencies are missing. Run `validate -i PATH --format json` and read
  the conversion report before claiming conformance. Do not validate vendor
  output as Ossie. To verify an extraction, compile it with `-o` to a new
  temporary file and compare the parsed YAML with the original document
  (not the raw text). This verifies extract/compile, not vendor fidelity.
- Exit `0` means command success, `1` means processing or validation failure,
  `2` means usage or unsupported operation. Report the selected version,
  outputs, reports, warnings, skipped checks and first actionable error with
  its file and line when available. Never claim lossless conversion based
  only on schema validity.
