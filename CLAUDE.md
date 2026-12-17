# Project Instructions for AI Agents

This file provides instructions and context for AI coding agents working on this project.


## Build & Test

```bash
go build ./...
go vet ./...
go test ./... -v
golangci-lint run ./...
hadolint Dockerfile
kubeconform -strict kubernetes/*.yaml
goreleaser build --single-target --snapshot --clean -o busyhttp
docker build -t busyhttp:dev .
```

## Architecture Overview

busyhttp is a Go rewrite of [jpetazzo/busyhttp](https://github.com/jpetazzo/busyhttp):
an HTTP server that busy-spins the CPU for a configurable duration on every
request, used as a Kubernetes HPA/autoscaling demo tool in Platform Fix's
workshops (a controlled replacement for the upstream `registry.k8s.io/hpa-example`
image). Packaged to the same engineering standard as
[platformfix/colour](https://github.com/platformfix/colour), minus a Helm chart.

- `cmd/busyhttp/main.go`: wiring. Reads `PORT`/`BUSY_SECONDS` env vars, sets
  up the `http.ServeMux`, handles graceful shutdown.
- `internal/busyhttp/handler.go`: `NewHandler(duration time.Duration) http.HandlerFunc`
  (the busy-spin handler) and `Healthz` (liveness/readiness).
- `Dockerfile`: distroless nonroot base image.
- `kubernetes/`: raw `Deployment`/`Service` manifests (no Helm chart, deliberately).
- `.goreleaser.yaml` + `.github/workflows/release.yml`: tagged releases
  (`vX.Y.Z`) build multi-arch (amd64/arm64) cosign-signed images with SBOM
  and SLSA provenance, published to `ghcr.io/platformfix/busyhttp` under
  both the version tag and `:latest`. The two tags reference the identical
  multi-arch manifest, so a versioned release always produces a versioned
  image.

Full history: the original design and implementation plan (now superseded,
since the design spec was deleted once v0.1.0 shipped) are at
`docs/superpowers/plans/2026-09-07-busyhttp-build.md`.

## Conventions & Patterns

- **Never use `time.Sleep` in the handler.** The busy-spin (`for
  time.Now().Before(deadline) {}`) is the entire point of this tool: it has
  to show up as real CPU load an HPA can react to. `.github/workflows/e2e.yml`
  verifies this empirically by sampling `docker stats` CPU% during a request,
  not just checking elapsed wall-clock time.
- **`main` is branch-protected**: PRs required (enforced for admins too),
  squash-merge only, no force-pushes/deletions, signed commits required.
  Required status checks: `build, vet, test`, `golangci-lint`, `hadolint`,
  `kubeconform`, `pr-lint`, `commit-lint`, `govulncheck`, `DCO`.
- **Every commit needs `git commit -s`** (DCO sign-off), enforced by both
  the `commit-lint` job and the org's DCO GitHub App.
- **No Helm chart.** Deliberately excluded; `kubernetes/` ships raw manifests
  only.
- Repo-level security hardening is on: secret scanning, push protection,
  private vulnerability reporting, Dependabot security updates, and required
  SHA-pinning for GitHub Actions.
