# KSYS Life Insurance – Centralized CI

Reusable GitHub Actions workflows that every KSYS Life service uses. Services call one workflow;
the build, tests, SonarQube analysis, dependency scan and container scan are defined once, here.

| Workflow | What it does |
|----------|--------------|
| `reusable-java-ci.yml` | Maven build, tests with JaCoCo coverage, SonarQube, OWASP Dependency-Check |
| `reusable-dotnet-ci.yml` | .NET restore, build, tests with Coverlet coverage, SonarQube, NuGet vulnerability scan |
| `reusable-nodejs-ci.yml` | npm install, lint, build, tests, SonarQube, npm audit |
| `reusable-python-ci.yml` | pip install, pytest with coverage, SonarQube, pip-audit |
| `reusable-go-ci.yml` | go vet, build, tests with race detector and coverage, SonarQube, govulncheck |
| `reusable-rust-ci.yml` | rustfmt, clippy, build, tests, optional SonarQube, cargo-audit |
| `reusable-container-security.yml` | Docker build, Trivy image scan, Trivy Dockerfile check, optional push |
| `reusable-full-ci.yml` | Runs the right language workflow, then the container scan |
| `reusable-gitops-pr.yml` | Opens a pull request in `ksys-life-insurance-app-gitops` that changes one service's image tag in dev (after a build) or prod (promotion); see [docs/gitops-pr.md](docs/gitops-pr.md) |
| `lint-workflows.yml` | Checks this repository's own workflows on every pull request |

Go and Rust are included because the Payment Service (Go) and Notification Service (Rust) need them.

## How it fits together

```
service repo                                  this repo
.github/workflows/ci-<service>.yml  ──▶  reusable-full-ci.yml
                                           ├─ plan (validate language, SonarQube key)
                                           ├─ reusable-<language>-ci.yml
                                           │    ├─ build-test: build, tests, coverage, SonarQube
                                           │    └─ dependency-scan  (runs in parallel)
                                           └─ reusable-container-security.yml  (after the language CI passes)
                                                build image → Trivy image scan → Dockerfile check → push to ECR or GHCR (main only)
```

## KSYS services

| Service | Folder | `language` |
|---------|--------|------------|
| Customer | `customer-service` | `java` |
| Policy | `policy-service` | `dotnet` |
| Premium | `premium-service` | `python` |
| Payment | `payment-service` | `go` |
| Claims | `claims-service` | `nodejs` |
| Notification | `notification-service` | `rust` |

The `ksys-life-insurance` repository already has a caller for each one in `.github/workflows/`.

## Set up (once)

1. **Create this repository** in your GitHub organization as `ksys-Life-insurance-Centralized-CI`
   and push these files.
2. **Allow other repositories to use it.** If this repository is private or internal:
   Settings › Actions › General › Access › *Accessible from repositories in the organization*.
3. **Tag a release:** `git tag v1 && git push origin v1`. Services call `@v1`.
4. **Add organization secrets** (Organization settings › Secrets and variables › Actions):

   | Secret | Needed for | Without it |
   |--------|-----------|------------|
   | `SONAR_HOST_URL` | SonarQube, such as `https://sonarqube.example.com` | SonarQube is skipped with a warning |
   | `SONAR_TOKEN` | SonarQube analysis token | SonarQube is skipped with a warning |
   | `NVD_API_KEY` | OWASP Dependency-Check (Java). Free from nvd.nist.gov | Java scan still runs, but the first run can take over 30 minutes |

   For **Amazon ECR**, the ECR repositories and the IAM role are created by Terraform; add the
   organization **variables** `AWS_REGION` and `AWS_ROLE_ARN` from its outputs (see
   [docs/ecr.md](docs/ecr.md)). No AWS keys are stored.
   `REGISTRY_USERNAME` and `REGISTRY_PASSWORD` are only needed to push to a registry other than
   `ghcr.io` or ECR.
5. **Create the `platform-team` team** in the `Ksys-solution-arc` organization (or change the team
   name in `.github/CODEOWNERS`), so pipeline changes are reviewed.
6. **Protect `main` in each service repository:** require the `ci` checks to pass before merging.

## Use it from a service

```yaml
permissions:
  contents: read
  security-events: write # Trivy findings in the Security tab
  packages: write # only used if registry-type is ghcr
  id-token: write # GitHub OIDC sign-in to AWS for the ECR push

jobs:
  ci:
    uses: Ksys-solution-arc/ksys-Life-insurance-Centralized-CI/.github/workflows/reusable-full-ci.yml@v1
    with:
      language: java
      service-name: customer-service
      working-directory: customer-service # "." when the service has its own repository
      push-image: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
      registry-type: ecr # or ghcr
      aws-region: ${{ vars.AWS_REGION }}
      aws-role-arn: ${{ vars.AWS_ROLE_ARN }}
    secrets: inherit
```

The caller must grant the four permissions above: a called workflow can never have more
permissions than its caller. `secrets: inherit` passes the organization secrets through.

See `examples/` for a one-service-per-repository caller and for calling a single language
workflow with custom settings.

## What fails a build

| Check | Fails when | Change it with |
|-------|-----------|----------------|
| Build and tests | Compilation or any test fails | — |
| SonarQube | The quality gate fails | `sonar-quality-gate: false` reports without blocking |
| Java dependencies | A dependency has CVSS ≥ 7 | `fail-on-cvss` |
| .NET dependencies | A package is `high` or `critical` | `fail-on-severity` |
| Node.js dependencies | npm audit finds `high` or `critical` (runtime dependencies) | `audit-level` |
| Python dependencies | pip-audit finds any known vulnerability | `pip-audit-args: --ignore-vuln <id>` |
| Go dependencies | govulncheck finds a vulnerability your code can reach | — |
| Rust dependencies | cargo-audit finds a vulnerability | Service's `.cargo/audit.toml` ignore list, with a reason |
| Rust style | rustfmt or clippy warnings | `check-format`, `clippy-deny-warnings` |
| Container image | Trivy finds a fixable CRITICAL or HIGH vulnerability | `severity`, `ignore-unfixed`, `fail-on-vulnerabilities` |
| Dockerfile | Trivy finds a CRITICAL or HIGH misconfiguration, such as running as root | `scan-dockerfile` |

Every scan also writes its findings to the job summary and keeps the full report as a run artifact
for 14 days. Container findings also go to the repository's Security tab when GitHub code scanning
is available.

## Settings

`reusable-full-ci.yml` exposes the settings most services need:

| Input | Default | Meaning |
|-------|---------|---------|
| `language` | required | `java`, `dotnet`, `nodejs`, `python`, `go` or `rust` |
| `service-name` | required | Image name and default SonarQube key |
| `working-directory` | `.` | Service folder in a monorepo |
| `run-sonar` | `true` | SonarQube analysis (Rust stays off) |
| `sonar-project-key` | `<owner>_<service-name>` | SonarQube project key |
| `run-dependency-scan` | `true` | Language dependency scan |
| `run-container-scan` | `true` | Image build and Trivy scans |
| `push-image` | `false` | Push after a passing scan |
| `registry-type` | `ghcr` | `ecr` (Amazon ECR) or `ghcr` (GitHub Container Registry) |
| `registry` | `ghcr.io` | Registry host when `registry-type` is `ghcr` |
| `aws-region` | | ECR region, such as `ap-south-1` (pass `vars.AWS_REGION`) |
| `aws-role-arn` | | IAM role for the OIDC sign-in (pass `vars.AWS_ROLE_ARN`) |
| `ecr-repository-prefix` | `ksys-life` | ECR repositories are `<prefix>/<service-name>` (created by Terraform) |

For anything else, call a language workflow directly. Every workflow lists its inputs, with a
description and default, at the top of the file. The most useful ones:

| Workflow | Inputs |
|----------|--------|
| Java | `java-version` (21), `maven-args`, `fail-on-cvss` (7), `jacoco-version`, `dependency-check-version` |
| .NET | `dotnet-version` (8.0.x), `project`, `test-project`, `configuration` (Release), `fail-on-severity` (high) |
| Node.js | `node-version` (22), `install-command`, `lint-command`, `build-command`, `test-command`, `coverage-report`, `audit-level` (high) |
| Python | `python-version` (3.12), `requirements-file`, `extra-packages`, `test-command`, `coverage-report`, `pip-audit-args` |
| Go | `go-version` (from go.mod), `govulncheck-version` |
| Rust | `toolchain` (stable), `check-format`, `clippy-deny-warnings`, `run-sonar` (false) |
| Container | `dockerfile`, `severity` (CRITICAL,HIGH), `ignore-unfixed` (true), `fail-on-vulnerabilities`, `scan-dockerfile`, `upload-sarif`, `push`, `registry-type`, `registry`, `aws-region`, `aws-role-arn`, `ecr-repository-prefix` |

## Changing the pipelines

- Work on a branch and open a pull request. `lint-workflows.yml` checks every workflow, and
  CODEOWNERS asks the platform team for a review.
- Try a change on one service before releasing it: point that service's caller at your branch
  (`@my-branch`) and run it.
- **Compatible changes** (new optional inputs, fixes): move the `v1` tag
  (`git tag -f v1 && git push -f origin v1`). Every service picks them up on its next run.
- **Breaking changes** (renamed or removed inputs, stricter defaults): tag `v2`, and move services
  over one by one.
- Dependabot opens weekly pull requests to update the actions used here. For the strongest supply
  chain protection, pin third-party actions to a full commit SHA instead of a tag.
