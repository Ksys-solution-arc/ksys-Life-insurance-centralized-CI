# Pushing images to Amazon ECR

When a caller sets `registry-type: ecr`, the container workflow pushes each service image to
Amazon ECR after the Trivy scan passes. It signs in to AWS with **GitHub OIDC**: GitHub hands the
job a short-lived token, AWS swaps it for temporary credentials of one IAM role, and no AWS
access keys are stored in GitHub.

```
push to main ─► CI passes ─► Trivy scan passes ─► OIDC sign-in ─► check repo exists ─► docker push
```

**CI does not create anything in AWS.** The ECR repositories, the OIDC provider and the IAM role
are owned by Terraform. If a repository is missing, the job fails with
`ECR repository missing … add it there and apply`.

## What Terraform must provide

| Resource | Requirement |
|---|---|
| ECR repositories | One per service, named `ksys-life/<service>`: `customer-service`, `policy-service`, `premium-service`, `payment-service`, `claims-service`, `notification-service`. Tags must be **MUTABLE** (CI moves `:latest`). |
| IAM OIDC provider | URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com` (one per AWS account) |
| IAM role | Trust: `sts:AssumeRoleWithWebIdentity` from that provider, `aud = sts.amazonaws.com`, `sub = repo:Ksys-solution-arc/ksys-Life-insurance-app-code:ref:refs/heads/main` (case-sensitive) |
| Role permissions | `ecr:GetAuthorizationToken` on `*`; on the `ksys-life/*` repositories: `BatchCheckLayerAvailability`, `BatchGetImage`, `GetDownloadUrlForLayer`, `InitiateLayerUpload`, `UploadLayerPart`, `CompleteLayerUpload`, `PutImage`, `DescribeRepositories` |
| Outputs | Region and role ARN, to set as GitHub organization variables |

### Reference HCL

For comparison with your Terraform code (AWS provider v5):

```hcl
locals {
  services    = ["customer-service", "policy-service", "premium-service",
                 "payment-service", "claims-service", "notification-service"]
  github_repo = "Ksys-solution-arc/ksys-Life-insurance-app-code"
}

resource "aws_ecr_repository" "service" {
  for_each             = toset(local.services)
  name                 = "ksys-life/${each.key}"
  image_tag_mutability = "MUTABLE"
  image_scanning_configuration { scan_on_push = true }
  encryption_configuration { encryption_type = "AES256" }
}

resource "aws_ecr_lifecycle_policy" "service" {
  for_each   = aws_ecr_repository.service
  repository = each.value.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep the newest 30 images"
      selection    = { tagStatus = "any", countType = "imageCountMoreThan", countNumber = 30 }
      action       = { type = "expire" }
    }]
  })
}

# One per AWS account: if it already exists, reference it with a data source instead.
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

data "aws_iam_policy_document" "github_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:${local.github_repo}:ref:refs/heads/main"]
    }
  }
}

resource "aws_iam_role" "github_ecr_push" {
  name               = "ksys-github-ecr-push"
  assume_role_policy = data.aws_iam_policy_document.github_trust.json
}

data "aws_iam_policy_document" "ecr_push" {
  statement {
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]
  }
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability", "ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer",
      "ecr:InitiateLayerUpload", "ecr:UploadLayerPart", "ecr:CompleteLayerUpload",
      "ecr:PutImage", "ecr:DescribeRepositories",
    ]
    resources = [for r in aws_ecr_repository.service : r.arn]
  }
}

resource "aws_iam_role_policy" "ecr_push" {
  name   = "ecr-push"
  role   = aws_iam_role.github_ecr_push.id
  policy = data.aws_iam_policy_document.ecr_push.json
}

output "github_ecr_push_role_arn" {
  value = aws_iam_role.github_ecr_push.arn
}
```

Adding a 7th service means adding it to `local.services` and running `terraform apply` before
its first push to `main`.

## GitHub organization variables

After `terraform apply`, add these under
**Ksys-solution-arc › Settings › Secrets and variables › Actions › Variables**. They are
variables, not secrets: a role ARN is not a password, and only the app repository's `main`
branch can assume the role.

| Name | Value |
|---|---|
| `AWS_REGION` | Region of the ECR repositories, such as `ap-south-1` |
| `AWS_ROLE_ARN` | Terraform output `github_ecr_push_role_arn` |

```bash
gh variable set AWS_REGION   --org Ksys-solution-arc --visibility all --body ap-south-1
gh variable set AWS_ROLE_ARN --org Ksys-solution-arc --visibility all --body "$(terraform output -raw github_ecr_push_role_arn)"
```

## Callers

Each `ci-<service>.yml` grants `id-token: write` and passes:

```yaml
      registry-type: ecr
      aws-region: ${{ vars.AWS_REGION }}
      aws-role-arn: ${{ vars.AWS_ROLE_ARN }}
```

Images are pushed as
`<account-id>.dkr.ecr.<region>.amazonaws.com/ksys-life/<service>:<short-sha>` and `:latest`.

## Troubleshooting

| Error | Cause |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy `sub` doesn't match exactly (case-sensitive), or the run is not on `main` |
| `The nested job ... is requesting 'id-token: write', but is only allowed 'none'` | Caller is missing `id-token: write` in `permissions` |
| `ECR settings missing` | `AWS_REGION` or `AWS_ROLE_ARN` organization variable not set, or not visible to the repo |
| `ECR repository missing` | Repository not in Terraform yet, or a different region |
| `tag invalid: The image tag 'latest' already exists ... cannot be overwritten` | Repository was created with `IMMUTABLE` tags: set `MUTABLE` in Terraform |
