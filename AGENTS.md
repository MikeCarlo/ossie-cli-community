# Agents start here: Semantic Interchange CLI (semi-cli)

Use this local CLI to move **semantic metadata**, not rows of data. It runs
selected [Apache Ossie™ (incubating)](https://ossie.apache.org/) converters
and uses the [Apache Ossie spec](https://github.com/apache/ossie) to check
the YAML they exchange. This repository supplies the runner, adapters, file
editing tools and reports. It is not the upstream converter project. semi-cli
is an independent community project and is not affiliated with or endorsed
by the [Apache Software Foundation](https://www.apache.org/).

## Install and choose a workspace

Use Python 3.11.4+. Check `semi-cli --version` first. If the command is
missing, install [semi-cli from PyPI](https://pypi.org/project/semi-cli/)
with `pipx`. No clone, GitHub sign-in, or separate `uv` install is needed.

```text
pipx install semi-cli
semi-cli --version
```

Pin the package version in reproducible jobs, for example
`pipx install semi-cli==0.1.5`.

Converters then load into `cli/converters` under the current folder unless
`semi-cli.toml` sets `converters_dir`.

```text
semi-cli loaded
semi-cli list --json
```

`loaded` reads local versions. `list` consults GitHub or its one-hour cache;
use `supported` to choose `yes` (import), `export`, or `yes + export`.
An adapter is not a guarantee that a newer upstream command still matches.
Run `semi-cli COMMAND --help` for exact arguments.

Work from the nearest parent with `semi-cli.toml` or `cli/converters`.
Elsewhere put `--converters-dir PATH` **after** each command except `extract`.
Use explicit input and output paths. Quote paths containing spaces.

## Choose a task

| User needs | Skill | What to run |
| --- | --- | --- |
| Import a vendor model or export Apache Ossie | [semi-convert](.github/skills/semi-convert/SKILL.md) | `load`, `to-ossie` (`run`), `from-ossie` (`export`) |
| Serialize an Ossie YAML model into separate files, or edit individual items | [semi-edit](.github/skills/semi-edit/SKILL.md) | `extract` to serialize; `validate` and `compile` to verify |
| Check YAML or diagnose errors | [semi-validate](.github/skills/semi-validate/SKILL.md) | `validate -i PATH --format json` |

In an Ossie workflow, **"serialize the files"** or a request for **"serialized
files"** means run `semi-cli extract -i MODEL.ossie.yaml -o NEW_FOLDER`. This
keeps the original and writes a root YAML file plus separate YAML files for
items such as datasets, metrics, and relationships. `compile` does the reverse.

For imports choose `microsoft` (BIM, PBIP or TMDL folder), `dbt`
(`semantic_manifest.json`), `cube` or `omni` (model path), or register
`snowflake_table` for a folder of DESCRIBE JSON. `snowflake` is an **export**
adapter for Cortex Analyst YAML. The `databricks` adapter expects a version
with Metric View `import` and `export` verbs. Check compatibility before use.

Load only a missing, trusted converter with `semi-cli load NAME`. This uses
the network, installs dependencies and can change the workspace's shared
spec revision. `--local PATH` registers a Python project in place and does
not fetch the spec. Select a loaded version with `NAME@VERSION`; the newest
upstream commit wins by default, not the most recent install.
After loading, run `semi-cli loaded` again to confirm the version. On Windows,
if `load` reports a path-length error, retry with a short directory you can
write to, such as `semi-cli load NAME --converters-dir C:\ossie`. Use that
directory for subsequent converter and validation commands. Microsoft PBIP
and TMDL conversion requires the .NET 10 SDK for a full load. The Microsoft
converter handles semantic models, **not report visuals**.

## Example: validate and export the included model

Run the load step if needed. Use a fresh output path. Stop on a nonzero exit.
Use `orders.ossie.yaml` from the documentation site's Quickstart, or
`docs/site/orders.ossie.yaml` in a clone. Use the actual path to the model.

```text
semi-cli load snowflake
semi-cli validate -i orders.ossie.yaml --format json
semi-cli from-ossie snowflake -i orders.ossie.yaml -o out/orders.yml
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

## Trademarks

Apache®, [Apache Ossie (incubating)](https://ossie.apache.org/), and Ossie™
are either registered trademarks or trademarks of the
[Apache Software Foundation](https://www.apache.org/) in the United States
and/or other countries.
