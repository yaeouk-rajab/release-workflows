# release-workflows

Reusable GitHub Actions workflows shared by my repositories.

## Container release

`.github/workflows/container-release.yml` turns a version tag into a tested,
signed release:

1. Checks the tag is `vX.Y.Z` (or `-rc.N`) on a commit of `main` that passed CI.
2. Builds the image.
3. Runs the caller's smoke test against it.
4. Publishes that same image to `ghcr.io/<owner>/<repository>`.
5. Creates a GitHub Release with the digest, an SBOM and build provenance.

A version that is already published is never overwritten.

### Use it

Add `.github/workflows/release.yml` to your repository, pinned to a commit:

```yaml
name: Release

on:
  push:
    tags: ['v*']

permissions:
  contents: read

concurrency:
  group: release
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: write
      actions: read
      packages: write
      attestations: write
      id-token: write
    uses: yaeouk-rajab/release-workflows/.github/workflows/container-release.yml@<commit-sha>
    with:
      target: runtime
```

The smoke test (default `.github/scripts/smoke-test.sh`) is an executable that
takes the image as its only argument, starts whatever the app needs, and exits
non-zero if the app does not work.

| Input | Default | Meaning |
| --- | --- | --- |
| `context` | `.` | Docker build context |
| `dockerfile` | `Dockerfile` | Dockerfile path |
| `target` | last stage | Stage to build |
| `smoke-test` | `.github/scripts/smoke-test.sh` | Smoke test to run |
| `ci-workflow` | `ci.yml` | Workflow that must have passed on `main` |

### Verify a release

The image is signed by the shared workflow, so name it as the signer:

```
gh attestation verify oci://ghcr.io/<owner>/<repository>@<digest> \\
  --repo <owner>/<repository> --signer-repo yaeouk-rajab/release-workflows
```
