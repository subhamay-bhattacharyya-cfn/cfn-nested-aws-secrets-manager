# CloudFormation Nested Stack Template : AWS Secret

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/actions/workflows/release.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-Python%20%7C%20YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-secrets-manager/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/d23237206d7383a93bae2f46a0bc84df/raw/cfn-nested-aws-secrets-manager.json)](https://gist.github.com/subhamay-bhattacharyya/d23237206d7383a93bae2f46a0bc84df)

---

## Overview

A root CloudFormation stack, `cloudformation/template.yaml`, that creates one AWS Secrets Manager secret. The secret value is either a caller-supplied `SecretString`, a generated password, or empty. The secret can be encrypted with a customer-managed KMS key.

The template is deployed directly as a stack. It is not designed to be referenced as a nested stack via `TemplateURL`.

## Repository Layout

```text
cloudformation/
├── template.yaml        # Root template: AWS::SecretsManager::Secret (AppSecret)
├── parameters.json      # Non-secret parameter values for deployment
└── stack-config.json    # Stack name, template file, and parameter file used by CI
```

## Resources

- `AppSecret` (`AWS::SecretsManager::Secret`)

## Secret Name

```text
{ProjectName}-{SecretBaseName}-{Environment}-{Region}[-{CiSuffix}]
```

Example: `cfn-nested-app-secret-devl-us-east-1`, or `cfn-nested-app-secret-devl-us-east-1-ci42` when `CiSuffix` is `ci42`.

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `ProjectName` | String | `ztc-etl` | Prefix used in the secret name. 1–20 characters; lowercase letters, numbers, and hyphens |
| `Environment` | String | `devl` | Environment segment of the secret name |
| `SecretBaseName` | String | `app-secret` | Base name for the secret. 1–100 characters; letters, numbers, and `/_+=.@-` |
| `SecretDescription` | String | `Application secret managed by CloudFormation` | Description on the secret. Max 2048 characters |
| `KmsKey` | String | `""` | Optional KMS key for encryption. Accepts a key name (`my-key`, converted to `alias/my-key`), an alias (`alias/my-key`), or a key ARN. Empty uses the AWS managed key |
| `CiSuffix` | String | `""` | Optional suffix appended to the secret name |
| `SecretString` | String (`NoEcho`) | `{"key":"value"}` | Optional secret value (JSON or plain text). When set, it is stored as-is and no password is generated |
| `GeneratePassword` | String (`true` / `false`) | `false` | When `true` and `SecretString` is empty, generates a random password |

Do not commit `SecretString` to `cloudformation/parameters.json`. Pass it at deploy time.

## Secret Value

| `SecretString` | `GeneratePassword` | Stored value |
| --- | --- | --- |
| Set | Any | The provided `SecretString` |
| Empty | `true` | `{"username": "app-user", "password": "<32 random characters>"}` |
| Empty | `false` | No value. The secret is created empty |

Because `SecretString` defaults to `{"key":"value"}`, you must pass `SecretString=` explicitly (empty) to get a generated password.

## KMS Key Handling

- Empty: `KmsKeyId` is omitted, so the AWS managed key is used
- Starts with `alias/` or `arn:`: used as-is
- Otherwise: converted to `alias/<name>`

## Tags

Applied to the secret: `ManagedBy=RootStack`, `Environment={Environment}`, `Project={ProjectName}`.

## Lifecycle

`DeletionPolicy` and `UpdateReplacePolicy` are both `Delete`. Deleting the stack deletes the secret, subject to the Secrets Manager recovery window.

## Outputs

- `SecretArn`: ARN of the secret

## Deploy

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-secrets-manager-stack \
  --parameter-overrides ProjectName=cfn-nested Environment=devl KmsKey=SB-KMS GeneratePassword=true SecretString= \
  --region us-east-1
```

To store your own value instead, replace `SecretString=` with `SecretString='{"api_key":"..."}'`.

## Read the Secret

```bash
aws secretsmanager get-secret-value \
  --secret-id cfn-nested-app-secret-devl-us-east-1 \
  --query SecretString --output text
```

## Validate

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template \
  --template-body file://cloudformation/template.yaml \
  --region us-east-1
```

## CI

`.github/workflows/ci.yaml` reads `cloudformation/stack-config.json` and deploys the stack using `cloudformation/template.yaml` and `cloudformation/parameters.json`.

## License

MIT
