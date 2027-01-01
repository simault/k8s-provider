# Simault Kubernetes Provider

Delivers secrets from Simault to Kubernetes workloads, in one of three ways: as a provider for the Secrets Store CSI Driver, as a sidecar that keeps files up to date, or as a webhook for the External Secrets Operator.

**Image:** `ghcr.io/simault/k8s-provider:1.0.1` for linux/amd64 and linux/arm64. It runs as a non-root user and has no shell.

## Use it

```bash
docker run --rm ghcr.io/simault/k8s-provider:1.0.1 --help
```

| Mode | What it does |
| :--- | :--- |
| `--mode csi-daemon` | Secrets Store CSI Driver provider. Each pod signs in as itself |
| `--mode csi` | Init container or sidecar that writes secrets to files |
| `--mode eso` (default) | Webhook for the External Secrets Operator |

It needs a Simault server. Start one with the [quickstart](https://github.com/simault/releases#readme).

## Verify it

You need [cosign](https://github.com/sigstore/cosign) 3 or later.

```bash
cosign verify ghcr.io/simault/k8s-provider:1.0.1 \
  --certificate-identity-regexp='^https://github.com/simault/releases/.github/workflows/publish-image.yml@' \
  --certificate-oidc-issuer='https://token.actions.githubusercontent.com'
```

## Without access to ghcr.io

Each [release](https://github.com/simault/k8s-provider/releases) has the same image as a file:

```bash
skopeo copy --all oci-archive:simault-k8s-provider-1.0.1-image.oci.tar docker://registry.example.com/simault/k8s-provider:1.0.1
```

## About this repository

It holds the releases of this image, not its source code. Releases, known gaps, security reports and licence information are in [simault/releases](https://github.com/simault/releases). The licence text is also in the image, under `/usr/share/licenses/simault/`.
