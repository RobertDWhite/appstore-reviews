# appstore-reviews

Extracted from the `whitehouse-rke2` monorepo. Kubernetes manifests remain
there and deploy the images this repo builds (multi-arch amd64+arm64, ghcr,
on push to main). The GitOps repo pins specific digests.

Components: - app -> ghcr.io/robertdwhite/appstore-app
- ui -> ghcr.io/robertdwhite/appstore-ui
