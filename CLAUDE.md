# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation repository** containing a root template that creates an AWS Secrets Manager secret (`AWS::SecretsManager::Secret`). The template is deployed as a stack by CI, and the CI config is read from `cloudformation/stack-config.json`.

**Key characteristics:**

- Single root template: `cloudformation/template.yaml`
- Secret name derived from parameters: `{ProjectName}/{Environment}/{SecretBaseName}[-{CiSuffix}]`
- Optional customer KMS key for encryption (`KmsKey`), otherwise the AWS managed key
- Secret value is either a caller-supplied `SecretString`, a generated password, or empty
- Automated semantic versioning and releases
- AWS OIDC authentication for CI/CD deployments

## Project Structure

```text
cloudformation/
├── template.yaml                     # Root template: AWS::SecretsManager::Secret (AppSecret)
├── parameters.json                   # Parameter values for deployment (no secret values)
└── stack-config.json                 # Stack name, template file, and parameter file used by CI

.github/workflows/
├── ci.yaml                           # Loads stack config, validates and deploys cloudformation/**
├── release.yaml                      # Semantic release on push to main
├── create-branch.yaml                # Auto-create feature branches from issues
├── setup-environments.yaml           # Environment setup
├── claude.yaml                       # Claude Code workflow
├── claude-code-review.yaml           # Claude Code review workflow
└── notify.yaml                       # Notifications

scripts/plugins/
├── release.config.js                 # Semantic-release configuration
└── (other release plugins)           # Commit analysis, notes generation, publish, verification

.claude/
└── .skills/                          # Project skill notes

.devcontainer/
└── devcontainer.json                 # Dev container setup (Node.js 20)

package.json                          # Dependencies: semantic-release, commitizen
README.md                             # Template documentation and usage
```

## Development Commands

### Install dependencies

```bash
npm ci
```

### Trigger semantic release (usually automatic on main)

```bash
npm run release
```

### Commit with conventional commit format

```bash
npx cz commit
```

Select `feat`, `fix`, or `chore` type. Only `feat` and `fix` trigger releases.

## Key Architecture Concepts

### Root Stack, Not Nested

The template is a root stack. It is not designed to be referenced via `TemplateURL` from another stack. The earlier nested S3 bucket stack has been removed.

### Secret Naming Convention

```text
{ProjectName}/{Environment}/{SecretBaseName}[-{CiSuffix}]
```

Example: `cfn-nested/devl/app-secret`, or `cfn-nested/devl/app-secret-ci42` when `CiSuffix=ci42`.

### Secret Value Modes

| `SecretString` | `GeneratePassword` | Stored value |
| ---------------- | -------------------- | -------------- |
| Set | Any | The provided `SecretString` (`GenerateSecretString` is not used) |
| Empty | `true` | `{"username": "app-user", "password": "<32 random chars>"}` |
| Empty | `false` (default) | No value; the secret is created empty |

`SecretString` and `GenerateSecretString` are mutually exclusive in CloudFormation, so the template selects one with `Fn::If`.

### KMS Key Handling

`KmsKey` accepts a key name, an alias, or an ARN:

- Empty → `KmsKeyId` is omitted (AWS managed key)
- Starts with `alias/` or `arn:` → passed through unchanged
- Otherwise → converted to `alias/<name>`

### Parameter Handling

- `SecretString` is `NoEcho` and must never be committed to `cloudformation/parameters.json`. Pass it at deploy time.
- `GeneratePassword` defaults to `"false"`.

## Key Files to Understand

### `cloudformation/template.yaml`

**Purpose:** Creates one secret, `AppSecret`, with the naming, value, and KMS behaviour above.

**Key inputs:**

- `ProjectName` (default `ztc-etl`): name prefix, lowercase letters, numbers, hyphens
- `Environment` (default `devl`): environment segment of the name
- `SecretBaseName` (default `app-secret`): base name
- `KmsKey` (default empty): optional KMS key
- `CiSuffix` (default empty): optional suffix for CI deployments
- `SecretString` (default empty, `NoEcho`): optional secret value
- `GeneratePassword` (default `false`): generate a password when `SecretString` is empty

**Key outputs:**

- `SecretArn`: ARN of the secret

**Metadata:** `AppSecret` has a `com.aws.cloudformation.Context` block describing its purpose.

### `cloudformation/stack-config.json`

Read by CI to get the stack name, template file, and parameter file. Keys: `stackName`, `templateFile`, `parameterFile`.

### `cloudformation/parameters.json`

Non-secret parameter values used for deployment.

### `.github/workflows/ci.yaml`

**Triggered on:**

- Manual `workflow_dispatch`
- Pushes to `feature/**` and `bug/**` branches that change `cloudformation/**` or `ci.yaml`
- Pull requests targeting `main` that change `cloudformation/**`

**Jobs:**

1. **Load Stack Configuration:** reads `cloudformation/stack-config.json` with `jq`
2. **Deployment:** calls a reusable workflow with the stack name, template file, and parameter file
3. **Changelog and release:** generates the changelog and creates a release

**Environment setup:**

- Uses AWS OIDC for keyless authentication
- Requires GitHub environment `ci` (and `devl`, per `.env/environments.yaml`) with OIDC trust configured

### `.github/workflows/release.yaml`

**Triggered:** On push to main

**Process:**

1. Analyze commits (conventional format: `feat:`, `fix:`, `BREAKING CHANGE:`)
2. Generate release notes
3. Update CHANGELOG.md
4. Create GitHub release and tag
5. Commit version bump

**Release rules:**

- `feat:` → MINOR bump (0.1.0 → 0.2.0)
- `fix:` → PATCH bump (0.1.0 → 0.1.1)
- `BREAKING CHANGE:` → MAJOR bump (0.1.0 → 1.0.0)
- Other commits → no release

## Testing & Validation

**Lint and validate the template:**

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml --region us-east-1
```

**Manual stack deployment:**

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-secrets-manager-stack \
  --parameter-overrides ProjectName=cfn-nested Environment=devl KmsKey=SB-KMS \
  --region us-east-1
```

To set a secret value, add `SecretString=...` to `--parameter-overrides`. Do not write it to a file in the repo.

**Read the secret after deployment:**

```bash
aws secretsmanager get-secret-value \
  --secret-id cfn-nested/devl/app-secret \
  --query SecretString --output text
```

## Conventional Commits & Release Flow

This repo enforces conventional commits to drive semantic versioning:

```bash
npx cz commit
```

Commit types:

- `feat: add support for X` → triggers MINOR release
- `fix: correct behavior of Y` → triggers PATCH release
- `chore: update deps` → no release
- `docs: clarify README` → no release

Only commits to `main` trigger releases. Feature branches use this format but releases happen on merge to main.

## When Modifying the Template

1. **Edit** `cloudformation/template.yaml`
2. **Update** `cloudformation/parameters.json` if a new parameter needs a non-default, non-secret value
3. **Lint and validate** with `cfn-lint` and `aws cloudformation validate-template`
4. **Update README.md** (the "Secrets Manager Stack" section) if parameters, outputs, or behaviour change
5. **Create a PR** with a conventional commit message (e.g., `feat: add rotation to the app secret`)
6. **CI validates and deploys** the stack for the branch
7. **Merge to main** → release workflow creates the version tag and GitHub release

## Dev Container

Pre-configured with:

- Node.js 20
- GitHub Copilot extension

Use via VS Code: `code --remote-container-url <repo-url>`

## Current Branch

Main branch is the release branch. Feature work branches from here and merges back via PR. Branch naming follows: `{type}/CFN-{issue-number}-{slug}` (e.g., `feature/CFN-42-add-encryption`).
