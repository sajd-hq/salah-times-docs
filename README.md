# Salah Times Core Docs

Public documentation site for Salah Times Core.

The implementation source is private. This repository intentionally contains no library source code.


## Pages deployment runner

Deployments from `main` use the isolated Linux/x64 `sajd-linux-pages` self-hosted
runner group. This is a public repository: enable public access only on that
group, select only this repository, and restrict workflow access to
`sajd-hq/salah-times-docs/.github/workflows/pages.yml@refs/heads/main`.
Do not share the runner with private CI or production releases. The routine Mac mini runner is not eligible; this isolated lane is not provisioned as part of the Mac-first migration. Retain the
existing `github-pages` environment's main-only deployment branch rule.
An unavailable runner leaves the deployment queued; no job falls back to
GitHub-hosted execution.
