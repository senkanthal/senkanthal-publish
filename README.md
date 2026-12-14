# Senkanthal publish workflows

Public reusable GitHub Actions workflows for publishing Senkanthal artifacts
through the private `senkanthal-dist` publisher API.

Call `.github/workflows/publish.yml` from an organization repository after
uploading a build artifact. The workflow uses GitHub OIDC and contains no R2
credentials or private publishing policy.
