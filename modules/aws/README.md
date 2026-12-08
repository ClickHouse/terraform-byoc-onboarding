# ClickHouse BYOC AWS Onboarding — Management Role

> [!WARNING]
> **Deprecated.** This module moved to
> [ClickHouse/terraform-aws-byoc-onboarding](https://github.com/ClickHouse/terraform-aws-byoc-onboarding)
> and is published on the Terraform Registry as
> [`ClickHouse/byoc-onboarding/aws`](https://registry.terraform.io/modules/ClickHouse/byoc-onboarding/aws).
> `v2.5.1` is the last release from this repository. See
> [Migrating](../../README.md#migrating).

> **GENERATED MODULE — do not edit.**
> This module is generated and published automatically by ClickHouse.
> Manual edits will be overwritten by the next sync.

This Terraform module provisions the `ClickHouseManagementRole` IAM role and its
policies in your AWS account. ClickHouse Cloud assumes this role to manage the
BYOC (Bring Your Own Cloud) infrastructure on your behalf. It grants the same
permission set as the CloudFormation onboarding template.

> [!IMPORTANT]
> Keep `byoc_env = "production"` (this is the default). Do **not** change it.
> `production` is the only supported value for customer onboarding. Setting any
> other value points the trust policy at a non-production ClickHouse account and
> will break onboarding.

## Usage

```hcl
module "clickhouse_onboarding" {
  source = "github.com/ClickHouse/terraform-byoc-onboarding.git//modules/aws?ref=<version>"

  # Required — provided by ClickHouse during BYOC onboarding
  external_id = "<external-id-provided-by-clickhouse>"
}

output "clickhouse_management_role_arn" {
  value = module.clickhouse_onboarding.clickhouse_management_role_arn
}
```

Replace `<version>` with the latest tag from the module's
[releases page](https://github.com/ClickHouse/terraform-byoc-onboarding/releases)
— always use the latest release.

The module is also published as a tarball at
`https://s3.us-east-2.amazonaws.com/clickhouse-public-resources.clickhouse.cloud/tf/byoc.tar.gz`,
which can be used as `source` directly; the GitHub module above is the
recommended source.

Report the `clickhouse_management_role_arn` output back to ClickHouse to
complete onboarding.

## Inputs

| Name                            | Description                                                                                                | Type     | Default                      | Required |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------- | ---------------------------- | :------: |
| `external_id`                   | Unique identifier for role assumption, provided by ClickHouse.                                              | `string` | n/a                          |   yes    |
| `include_vpc_write_permissions` | Grant VPC create/delete permissions. Set `false` for bring-your-own-VPC onboarding.                          | `bool`   | `true`                       |    no    |
| `include_iam_write_permissions` | Grant IAM role, policy, instance profile and OIDC provider write permissions. Set `false` for bring-your-own-IAM onboarding. | `bool`   | `true`                       |    no    |
| `include_kms_permissions`       | Grant KMS permissions for EKS secret envelope encryption. Set `true` only if instructed to use ClickHouse-managed KMS keys. | `bool`   | `false`                      |    no    |
| `include_tde_permissions`       | Grant KMS permissions for provisioning the BYOC+TDE shared resources (one delegate IAM role + one default KMS key per infra, tag-scoped, no key use). Set `true` before enabling TDE for an infra. | `bool`   | `false`                      |    no    |
| `permissions_boundary`          | ARN of an IAM policy to attach as the permissions boundary of `ClickHouseManagementRole`. Set this if your organization mandates boundaries on every role. See the warning below.                  | `string` | `null` (no boundary)         |    no    |

> `byoc_env` exists for internal ClickHouse use only. Leave it at its default
> (`production`). See the note above.

## Permissions boundary

`permissions_boundary` attaches an existing IAM policy as the boundary of
`ClickHouseManagementRole`. A boundary **caps** the role and grants nothing, so
it must be a superset of every permission this module attaches — including the
optional groups you enable — or ClickHouse Cloud will be unable to manage your
infrastructure. Widen it whenever a new module release adds permissions.

Two limits are worth knowing before you rely on it:

- A boundary applies to roles only. The `ClickHouse-*-Policy` managed policies,
  the OIDC provider and any instance profiles this deployment creates are not
  boundable resources in AWS.
- Service-linked roles (`iam:CreateServiceLinkedRole` for `eks`,
  `eks-nodegroup` and `vpc-lattice`) cannot carry a boundary at all — AWS does
  not accept one on that API. An organization policy that requires a boundary on
  every `iam:Create*` call needs a carve-out for those.

## Outputs

| Name                             | Description                                                        |
| -------------------------------- | ------------------------------------------------------------------ |
| `clickhouse_management_role_arn` | ARN of the created management role — report back to ClickHouse.    |
