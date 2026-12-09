# Release pull requests (reusable-gitops-pr.yml)

Deployments happen in `ksys-life-insurance-app-gitops`: Argo CD runs whatever image tags its
`environments/<env>/values.yaml` files name. This workflow changes one tag there through a pull
request, so every deployment is reviewed and recorded.

| Called by | Environment | Tag | Approved by |
| --- | --- | --- | --- |
| Each service's CI, after the image was pushed on `main` | `dev` | that commit's short SHA (the tag CI pushed) | a developer |
| The app repository's **Promote to prod** workflow | `prod` | the tag **dev runs now**; anything else is refused | a release manager |

Approvals are enforced in the GitOps repository (CODEOWNERS + ruleset on `main`), not here.

## Inputs

| Input | Required | Meaning |
| --- | --- | --- |
| `environment` | yes | `dev` or `prod` |
| `service` | yes | key under `services:` in the values file, such as `claims-service` |
| `app-id` | yes | App ID of the GitHub App, from the organization variable `GITOPS_APP_ID` |
| `tag` | no | override the tag (dev only in practice; prod must equal dev's) |
| `deploy-repository` | no | default `ksys-life-insurance-app-gitops` |
| `auto-merge` | no | dev only: merge automatically once approved (needs "Allow auto-merge") |

Secret: `GITOPS_APP_PRIVATE_KEY`, the GitHub App's private key (organization secret).

## Behaviour

- Branch `deploy/<env>/<service>-<tag>`, one commit by `ksys-gitops-bot[bot]`, one changed line.
- Nothing to do when the environment already runs that tag (safe to re-run).
- An open PR for the same change is reused, not duplicated.
- prod refuses any tag that is not the one running in dev, and any tag that is not a commit SHA
  (so `latest` never reaches prod).

## Using it

```yaml
  deploy-dev:
    needs: ci
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: Ksys-solution-arc/ksys-Life-insurance-Centralized-CI/.github/workflows/reusable-gitops-pr.yml@v1
    with:
      environment: dev
      service: claims-service
      app-id: ${{ vars.GITOPS_APP_ID }}
    secrets:
      GITOPS_APP_PRIVATE_KEY: ${{ secrets.GITOPS_APP_PRIVATE_KEY }}
```

GitHub App and approval setup: README of `ksys-life-insurance-app-gitops`, section *Approvals*.
