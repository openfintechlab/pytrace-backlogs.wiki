# Developer Guidelines

This page defines shared developer guidelines for PayTrace projects. Individual
repositories may add project-specific details, but they should follow this
baseline unless a documented exception is approved.

## 1. Repository Model

Each `paytrace-*` folder is treated as an independently buildable project.

Common expectations:

- Keep project changes scoped to the affected repository.
- Update the project `README.md` when behavior, setup, environment variables,
  Docker usage, or workflow behavior changes.
- Keep generated files, local virtual environments, caches, and secrets out of
  source control.
- Use Python 3.11+ and `uv` for Python dependency and command execution.
- Run commands from the affected project root when the project has its own
  `pyproject.toml`, `uv.lock`, `.venv`, or `.github` directory.

## 2. Branching Guidelines

PayTrace projects use these branch patterns:

```text
main
develop
dev/*
feature/*
release/*
```

General rules:

- `main` should remain production-ready.
- `develop` is used for integration before release.
- `feature/*` is used for feature work.
- `dev/*` is used for development or experiment branches.
- `release/*` is used for release preparation.
- Pull requests should pass CI before merge.

## 3. Docker Build GitHub Action Strategy

PayTrace projects should use a consistent Docker build workflow strategy. The
first implementation of this strategy is in `paytrace-orchestrator` at:

```text
.github/workflows/docker-build.yml
```

The same strategy should be applied to other PayTrace projects as Docker
workflows are added or updated.

### Workflow Triggers

The Docker build workflow should be triggered for these events:

- `push` to `main`
- `push` to `develop`
- `push` to `dev/*`
- `push` to `feature/*`
- `push` to `release/*`
- `pull_request` targeting `main`
- `pull_request` targeting `develop`
- `pull_request` targeting `dev/*`
- `pull_request` targeting `feature/*`
- `pull_request` targeting `release/*`

The workflow should separate build and push decisions into explicit outputs,
for example:

```text
should_build
should_push
```

The Docker build job should run when either `should_build=true` or
`should_push=true`.

## 4. Commit Message Controls for Docker Builds

Developers can control Docker build behavior by including one of these markers
in the commit message.

### Build Only

```text
[build docker]
```

Expected behavior:

- Builds the Docker image.
- Does not force a Docker Hub push.
- Useful for validating the Dockerfile on non-release branches.

### Build and Push

```text
[buildandpush docker]
```

Expected behavior:

- Builds the Docker image.
- Pushes the image to Docker Hub.
- Can be used on a supported push branch when a developer intentionally wants a
  Docker Hub image published.

The markers are case-sensitive in the current implementation and should be
written exactly as shown.

## 5. Docker Push Rules

Docker images should be pushed only for intentional publish scenarios.

The Docker image should be pushed when any of these conditions are true:

- The event is a `push` to `main`.
- The event is a `push` to `develop`.
- The event is a `push` to `release/*`.
- The event is a `push` and the commit message contains
  `[buildandpush docker]`.

Pull requests should build for validation, but they must not push Docker images.

Pushes to `feature/*` and `dev/*` should not publish by default. They should
publish only when the commit message contains `[buildandpush docker]`.

## 6. Docker Hub Repository Naming

Docker images should be published under the OpenFinTechLab Docker Hub
organization.

Repository naming format:

```text
openfintechlab/<project-name>
```

Examples:

```text
openfintechlab/paytrace-orchestrator
openfintechlab/paytrace-file-ingest
openfintechlab/paytrace-payment-processor
```

Repository naming exceptions:

- `paytrace-file-ingest-csv` publishes to `openfintechlab/paytrace-file-ingest`.

For `paytrace-orchestrator`, the current published repository is:

```text
openfintechlab/paytrace-orchestrator
```

## 7. Docker Image Tags

Each project workflow should publish deterministic tags. At minimum, workflows
should include:

```text
openfintechlab/<project-name>:latest
openfintechlab/<project-name>:<commit-sha>
```

Branch tags may also be used when useful, but branch names must be converted to
valid Docker tag values before publishing. For example, `feature/my-change`
should be normalized before it is used as an image tag.

Do not rely on `latest` for production deployments. Production deployments
should use an immutable version tag, release tag, or commit SHA tag.

## 8. Docker Hub Credentials

Docker Hub authentication must use GitHub Actions secrets.

Required secret names:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

Rules:

- Store Docker Hub credentials as GitHub Actions secrets, not plain repository
  variables.
- Never commit Docker Hub tokens or passwords.
- Do not print tokens in workflow logs.
- The workflow should log in to Docker Hub only when `should_push=true`.

## 9. Workflow Permission Baseline

Docker Hub publishing does not require GitHub Packages write permission.

For Docker Hub workflows, the baseline permission should be:

```yaml
permissions:
  contents: read
```

Add broader permissions only when a workflow step has a documented need.

## 10. Implementation Checklist for Each Project

When adding this strategy to another PayTrace project:

1. Add or update `.github/workflows/docker-build.yml`.
2. Use the standard branch and pull request triggers.
3. Add `should_build` and `should_push` decision outputs.
4. Support `[build docker]` for build-only runs.
5. Support `[buildandpush docker]` for build-and-push runs.
6. Push to `openfintechlab/<project-name>`.
7. Use `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` secrets.
8. Keep pull request runs build-only.
9. Document the workflow behavior in the project `README.md`.
10. Verify that any branch-derived image tags are valid Docker tag values.

## 11. Current Reference Implementation

Current reference project:

```text
paytrace-orchestrator
```

Reference workflow:

```text
paytrace-orchestrator/.github/workflows/docker-build.yml
```

Reference Docker Hub repository:

```text
openfintechlab/paytrace-orchestrator
```
