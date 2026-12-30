# Axium — installing on Google Cloud

Official documentation: https://doc.axium-lab.com/

Three scripts, all meant to be run from Cloud Shell in your project:

| Script                | What it does                                                                 |
| --------------------- | ---------------------------------------------------------------------------- |
| `gcp.sh`              | Installs everything: Cloud SQL, both services on Cloud Run and the final check. Re-runnable. |
| `gcp-environments.sh` | The same installer, asking first for an environment prefix (`dev`, `test`, `pre`…). |
| `update.sh`           | Upgrades the core, the ui or both on an installation that is already running. |

## Install

```bash
wget https://raw.githubusercontent.com/axium-lab/infrastructure-documentation/refs/heads/main/deploy/gcp/gcp.sh && chmod +x gcp.sh && ./gcp.sh
```

Pin a version with `TAG=v0.1.0 bash gcp.sh` (recommended). The script asks for your Axium
license, or takes it from `AXIUM_LICENSE=`.

## Upgrade

```bash
wget https://raw.githubusercontent.com/axium-lab/infrastructure-documentation/refs/heads/main/deploy/gcp/update.sh && chmod +x update.sh && ./update.sh
```

```bash
bash update.sh                 # asks what to upgrade
bash update.sh core            # only the core
bash update.sh ui              # only the ui
TAG=v0.2.0 bash update.sh both # both, on a specific version (recommended)
```

It copies the image from Quay into Artifact Registry and redeploys the Cloud Run services.
The deploy only passes `--image`, so the database, the master key and the environment
variables stay exactly as they were. **Take a database backup first**: if the new version
ships a newer schema, the core migrates the database at startup, and that migration only
goes forward.

When the core is part of the upgrade it also re-applies the APIs and IAM roles that the core
needs to run —Cloud SQL, Cloud Storage and Vertex AI—, the same ones `gcp.sh` grants. An
installation created by an older version of the installer does not have them, and without
them the new core starts but answers 403 as soon as it touches a bucket or a Google model.
Every binding is idempotent, and none of them aborts the upgrade: if you have no IAM
permission on the project the script warns and prints the command whoever does can run.

`update.sh` expects an installation that is already running: if a service or the Artifact
Registry repository is missing, it stops and points you at `gcp.sh`.

## Options

| Variable          | Applies to | What it's for                                         |
| ----------------- | ---------- | ----------------------------------------------------- |
| `TAG`             | all        | Image version to deploy. Default `latest`.            |
| `REGION`          | all        | If you do not deploy to `europe-west1`.               |
| `VERTEX_PROJECT`  | all        | If Vertex AI lives in another project.                |
| `DEBUG=1`         | all        | Network diagnostics.                                  |
| `AXIUM_LICENSE`   | installers | Skips the license question.                           |
| `AXIUM_ENV`       | `gcp-environments.sh` | Environment prefix, without asking (for pipelines). |
| `SKIP_IAM=1`      | `update.sh` | Does not touch APIs or IAM roles.                    |
