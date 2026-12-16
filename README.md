
# AWS OIDC Secrets Handling - No Long-Lived Keys

Securely fetch secrets from AWS SSM Parameter Store in GitHub Actions using OpenID Connect (OIDC). No static AWS Access Keys are stored in GitHub.

## What This Project Proves

- GitHub Actions assumes an AWS IAM Role via `sts:AssumeRoleWithWebIdentity`
- Secret is stored as SSM `SecureString` (encrypted)
- Secret value is never printed in logs, only its length
- Wrong branch is denied by IAM Trust Policy
- IAM Role has least-privilege: only `ssm:GetParameter` on one path

## Architecture

GitHub Actions (main branch)

OIDC Token (token.actions.githubusercontent.com)
v
AWS IAM Role: gda-oidc-secrets-reader-role

ssm:GetParameter (only)
v
SSM Parameter: /gda/oidc-demo/api-key (SecureString)

## IAM Setup

**Role:** `gda-oidc-secrets-reader-role`

**Trust Policy Condition:**
- `token.actions.githubusercontent.com:sub` = `repo:sherazgondal5212/aws-oidc-secrets-handling:ref:refs/heads/main`
- `token.actions.githubusercontent.com:aud` = `sts.amazonaws.com`

**Attached Policy:** `gda-oidc-demo-ssm-read`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadDemoSecretOnly",
      "Effect": "Allow",
      "Action": ["ssm:GetParameter"],
      "Resource": "arn:aws:ssm:us-east-1:734702670621:parameter/gda/oidc-demo/*"
    }
  ]
}
## Workflow

File: `.github/workflows/fetch-secret.yml`

1. Configure AWS Credentials via OIDC
2. Prove Identity - `aws sts get-caller-identity`
3. Fetch Secret - `aws ssm get-parameter --with-decryption`
4. Print only `Length: N`, never the value

## Verified Evidence

### 1. Positive Test - Green Run on `main`
- Workflow: `Fetch secret via OIDC #2`
- Result: *Success ✅*
- Log: `arn:aws:sts::734702670621:assumed-role/gda-oidc-secrets-reader-role/GitHubActions`
- Log: `Secret retrieved. Length: 33 characters (value not printed)`

> *Verified:* OIDC via `sts:AssumeRoleWithWebIdentity` with no long-lived keys. Green run on `main` retrieved secret with `Length: 33` (value not printed).

### 2. Negative Test - Wrong Branch Denied
- Workflow: `Fetch secret via OIDC #4`
- Branch: `test-wrong-branch`
- Result: *Failure ❌*
- Error: `Not authorized to perform sts:AssumeRoleWithWebIdentity`

> *Verified:* Trust Policy allows only `main` branch. Wrong branch is blocked at AssumeRole step.

### 3. Least-Privilege Proof
- Policy allows only `ssm:GetParameter`
- Resource is only `parameter/gda/oidc-demo/*`
- `parameter/gda/other/secret` = `implicitDeny`

> *Verified:* Role cannot read any other parameter outside `gda/oidc-demo/`.

### 4. Secret Scan
- Workflow: `Secret scan`
- Tool: Trivy / Gitleaks
- Result: *Success ✅* - No secrets in repo

## How To Reproduce
# 1. Create SecureString
aws ssm put-parameter \
  --name /gda/oidc-demo/api-key \
  --type SecureString \
  --value "demo-secret-value"

# 2. Push to main -> Workflow runs green

# 3. Create test branch and run workflow manually
# Expected: Red - Not authorized
## Cleanup
aws ssm delete-parameter --name /gda/oidc-demo/api-key

aws iam detach-role-policy \
  --role-name gda-oidc-secrets-reader-role \
  --policy-arn arn:aws:iam::734702670621:policy/gda-oidc-demo-ssm-read

aws iam delete-role --role-name gda-oidc-secrets-reader-role

aws iam delete-policy \
  --policy-arn arn:aws:iam::734702670621:policy/gda-oidc-demo-ssm-read
Delete branch `test-wrong-branch` from GitHub:
`Code > Branches > test-wrong-branch > Delete`

## Status

*Project 5.3 - Completed ✅*

Ye paste kar ke **Commit** kar do.

Batao, HTML case study bhi bana dun 5.2 jaisa?
