# ossie-cli Project

**ossie-cli** imports vendor semantic models into
[Apache Ossie YAML](https://github.com/apache/ossie) and exports Ossie models
to supported vendor formats. It moves model metadata, not data rows. This
repository hosts the [documentation site](https://ossie-cli.tips/), public
[release notes](releases/README.md), and community feedback, not the CLI source.

## Get started

Install from [PyPI](https://pypi.org/project/ossie-cli/) with
[pipx](https://pipx.pypa.io/stable/installation/) and Python 3.11.4 or newer
on Windows, macOS, or Linux. No source checkout, GitHub sign-in, or separate
`uv` installation is required.

Follow these steps in order:

1. **Install the CLI.**

   ```text
   pipx install ossie-cli
   ossie-cli --version
   ```

2. **Download the sample model.** Save
   [`orders.ossie.yaml`](https://ossie-cli.tips/orders.ossie.yaml) in your
   working folder. Validate won't work without this file.

   ```text
   curl -LO https://ossie-cli.tips/orders.ossie.yaml
   ```

3. **Load a converter, then validate.** Loading also fetches the Ossie spec.

   ```text
   ossie-cli load snowflake
   ossie-cli validate -i orders.ossie.yaml
   ```

   You should see `PASSED: orders.ossie.yaml (0 error(s), 0 warning(s))`.

4. **Export to Snowflake Cortex Analyst YAML (optional).** No Snowflake account
   needed.

   ```text
   ossie-cli from-ossie snowflake -i orders.ossie.yaml -o out/orders.yml
   ```

   Open `out/orders.yml` and look for the `orders` table and `revenue` metric.

To upgrade an existing PyPI install, run `pipx upgrade ossie-cli`.

## Converters and agent workflows

- **Import adapters:** Microsoft, dbt, Cube, Omni, and Databricks.
  **Export adapters:** Snowflake and Databricks. Run `ossie-cli list --json`
  to check direction support and `ossie-cli loaded` to confirm local
  versions. Adapter compatibility can vary with the upstream revision.
- **Microsoft:** BIM imports can use `load microsoft --no-tom`. PBIP and
  TMDL imports need a full load and the .NET 10 SDK. Conversion handles
  semantic models, not report visuals.
- **Validate and review:** Run `validate --format json` and read each
  conversion report. Schema validity does not guarantee a lossless conversion.
  To serialize one model into separate item YAML files, use `ossie-cli extract`.

See the [command reference](https://ossie-cli.tips/#commands) and
[agent instructions](https://ossie-cli.tips/AGENTS.md) for the full workflows.

## Join the community

We want your feedback. It decides what gets fixed and built next, and we
review it every week.

- **Ask questions and discuss ideas:** Visit
  [GitHub Discussions](https://github.com/MikeCarlo/ossie-cli-community/discussions)
  to share your experience or talk through a feature idea.
- **Report a bug or request a feature:** Check
  [existing issues](https://github.com/MikeCarlo/ossie-cli-community/issues)
  first, then [open an issue](https://github.com/MikeCarlo/ossie-cli-community/issues/new)
  if needed.

You'll need a GitHub account to participate. When reporting a problem, include
your operating system, ossie-cli version, steps to reproduce it, and what you
expected and observed. Remove credentials and other sensitive information
from anything you share.

## Maintain the site

Edit the [guide](docs/site/index.html), the [agent instructions](AGENTS.md),
or the [agent skills](.github/skills/). Open the HTML file locally to preview
the guide; the [Pages workflow](.github/workflows/pages.yml) stages the
linked downloads alongside it.

GitHub Pages uses **GitHub Actions** as its source. Site changes on `main`
deploy automatically, or you can run **Publish documentation** from the
Actions tab. The Pages custom domain is `ossie-cli.tips`.
