---
name: semi-edit
description: Use Semantic Interchange CLI (semi-cli) extract to serialize Apache Ossie™ (incubating) YAML into separate item files when asked to "serialize the files" or produce "serialized files". Also use to edit datasets, metrics or relationships and compile and verify the model.
---

# Edit Apache Ossie YAML safely

**Serialize** means run `semi-cli extract` on a single Ossie YAML document.
The serialized output is a folder with a root YAML file and separate item
YAML files. Use `extract` even when no edits are requested. For a
serialization-only request, return the extracted folder as the deliverable;
do not replace it with a single compiled YAML file.

Use `semi-cli` in the workspace. If it is missing, install it from
[PyPI](https://pypi.org/project/semi-cli/) with `pipx install semi-cli`.
To test unreleased code from the repository root, use
`uv run --project cli semi-cli` instead. Replace the sample path in the
examples with the path to your own model or downloaded sample.

1. Confirm the original file or existing extraction and the requested change.
   Choose **new** working and output paths. Keep the original. For an existing
   split folder skip extraction; never regenerate it over edits.
2. For one document, check it first, then split it:

   ```text
   semi-cli validate -i docs/site/orders.ossie.yaml --format json
   semi-cli extract -i docs/site/orders.ossie.yaml -o work/orders
   ```

3. Inspect the single `*.ossie.yaml` root. Its ordered lists reference
   `datasets/`, `relationships/`, `metrics/` and `nonportable_extensions/`
   when present. Edit only the requested items. Fields stay with their
   dataset. Preserve vendor extensions. Update root paths and references
   when renaming, adding or removing items. Do not use `--force` or
   `to-ossie --extract` without explicit replacement approval.
4. Check the split source, compile to a **new file** and verify it:

   ```text
   semi-cli validate -i work/orders --format json
   semi-cli compile work/orders -o out/orders.ossie.yaml
   semi-cli validate -i out/orders.ossie.yaml --format json
   ```

Stop on failures. Check item-file locations and any "added, not listed"
messages: unlisted section files can reappear in the model. `compile` writes
before validation; a file alone does not prove success. Compare the resulting
model with the original for unintended changes. Report edited items, output
path, validation result and remaining warnings.
