# release-workflows

Reusable GitHub Actions workflows shared by my repositories.

## Container release

`.github/workflows/container-release.yml` turns a version tag into a tested,
signed release:

1. Checks the tag is `vX.Y.Z` (or `-rc.N`) on a commit of `main` that passed CI.
2. Builds the image, or images.
3. Runs the caller's smoke test against them together.
4. Publishes those same images to `ghcr.io/<owner>/<repository>`.
5. Signs each image with its build provenance and SBOM.
6. Creates a GitHub Release with the digests, SBOMs and checksums.

A version that is already published is never overwritten. If signing or the
release step fails, "Re-run failed jobs" finishes it. If publishing fails after
one of several images was pushed, delete that package version before retrying.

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

For more than one image, replace `target` with `images`. Each is published as
`ghcr.io/<owner>/<repository>-<name>`:

```yaml
    with:
      images: |
        [
          {"name": "backend", "context": "backend"},
          {"name": "frontend", "context": "frontend"}
        ]
```

The smoke test (default `.github/scripts/smoke-test.sh`) is an executable that
takes the images, in order, as its arguments, starts whatever the app needs, and
exits non-zero if the app does not work.

| Input | Default | Meaning |
| --- | --- | --- |
| `images` | one image | JSON array of `name`, `context`, `dockerfile`, `target` |
| `context` | `.` | Docker build context |
| `dockerfile` | `Dockerfile` | Dockerfile path |
| `target` | last stage | Stage to build |
| `smoke-test` | `.github/scripts/smoke-test.sh` | Smoke test to run |
| `ci-workflow` | `ci.yml` | Workflow that must have passed on `main` |

### Verify a release

The image is signed by the shared workflow, so name it as the signer:

```
gh attestation verify oci://ghcr.io/<owner>/<repository>@<digest> \
  --repo <owner>/<repository> --signer-repo yaeouk-rajab/release-workflows
```
