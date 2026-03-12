# actions-manifest-stage

Composite GitHub Action that creates and pushes a multi-arch Docker manifest from platform-specific images (amd64 + arm64) stored in AWS ECR.

Replaces the repeated manifest creation logic in `ci-pull` and `ci-main` pipelines.

## Usage

Pull request manifest:

```yaml
- name: Create Multi-Arch Manifest
  uses: devops-looplava/actions-manifest-stage@main
  with:
    ECR_USERNAME: ${{ secrets.ECR_USERNAME }}
    REPO: ${{ github.repository }}
    IMAGE_PREFIX: pull
    VERSION: ${{ github.sha }}
```

Production manifest:

```yaml
- name: Create Multi-Arch Manifest
  uses: devops-looplava/actions-manifest-stage@main
  with:
    ECR_USERNAME: ${{ secrets.ECR_USERNAME }}
    REPO: ${{ github.repository }}
    IMAGE_PREFIX: prod
    VERSION: ${{ needs.build-artifact-and-scan.outputs.version }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `ECR_USERNAME` | Yes | - | AWS ECR registry URL |
| `ECR_REGION` | No | `us-west-2` | AWS region for ECR |
| `REPO` | Yes | - | Full GitHub repository (`owner/name`) |
| `IMAGE_PREFIX` | Yes | - | Image tag prefix (e.g. `pull`, `prod`) |
| `VERSION` | Yes | - | Version or SHA used in image tags |

## Expects

Platform-specific images must already exist in ECR with the naming convention:
- `<registry>/<repo>:<prefix>-amd-<version>` (amd64)
- `<registry>/<repo>:<prefix>-arm-<version>` (arm64)

The action creates a manifest at:
- `<registry>/<repo>:<prefix>-<version>`

## What it does

1. Installs `jq` (if not present)
2. Logs into AWS ECR
3. Pulls both platform-specific images (amd64 + arm64)
4. Inspects manifests to get platform-specific digests
5. Creates a multi-arch manifest list from the digests
6. Annotates each image with correct OS and architecture
7. Pushes the combined manifest to ECR
