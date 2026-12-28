# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- Release notes are generated automatically by release-please. Do not edit by hand. -->

## [1.1.1](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/compare/v1.1.0...v1.1.1) (2026-12-28)


### Bug Fixes

* **submission:** handle expected http 409 on concurrent submission ([#17](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/issues/17)) ([22fd1cd](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/commit/22fd1cddc860fd4de2ec499fea103f560ea485f1)), refs [#16](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/issues/16)

## [1.1.0](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/compare/v1.0.1...v1.1.0) (2026-11-19)


### Features

* add floating version tags ([#13](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/issues/13)) ([281a7aa](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/commit/281a7aaf5a280fd923779503c695801e75c0710a))

## [1.0.1](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/compare/v1.0.0...v1.0.1) (2026-11-02)


### Bug Fixes

* trigger SBOM generation first, then fetch ([#7](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/issues/7)) ([432e41e](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/commit/432e41ec49744a1cd14e326a799f68f5985e8de5))

## 1.0.0 (2026-02-28)

### Bug Fixes

- append route to default api url
  ([923023c](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/commit/923023c0b1afbc3d6c34a2b625d812c5bdc0cca4))
- separate base url and endpoint path
  ([4abc573](https://github.com/SCF-Public-Goods-Maintenance/pg-atlas-sbom-action/commit/4abc573461467267b7a6be691d279a4293a32227))

## Pre-release history

### Added

- Initial composite action: fetches SBOM from GitHub Dependency Graph API and submits to PG Atlas via
  GitHub OIDC authentication.
- `api-url` input with production default (current dev API).
- `dry-run` input for testing setup without submitting.
- Clear early-failure messages for missing `id-token: write` permission and disabled dependency
  graph.
- Self-test CI workflow (`.github/workflows/ci.yml`).
