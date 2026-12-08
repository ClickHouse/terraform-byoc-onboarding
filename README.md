# ClickHouse BYOC Onboarding Terraform Modules

> [!WARNING]
> **This repository is deprecated and no longer maintained.** Each cloud's
> onboarding module now has its own repository and is published on the
> Terraform Registry. `v2.5.1` is the last release from this repository; new
> roles, permissions and fixes ship only in the new modules.

| Cloud | Repository | Registry address |
| --- | --- | --- |
| AWS | [ClickHouse/terraform-aws-byoc-onboarding](https://github.com/ClickHouse/terraform-aws-byoc-onboarding) | [`ClickHouse/byoc-onboarding/aws`](https://registry.terraform.io/modules/ClickHouse/byoc-onboarding/aws) |
| AWS per-infra IAM | same as AWS, `modules/per-infra-iam` | `ClickHouse/byoc-onboarding/aws//modules/per-infra-iam` |
| GCP | [ClickHouse/terraform-google-byoc-onboarding](https://github.com/ClickHouse/terraform-google-byoc-onboarding) | [`ClickHouse/byoc-onboarding/google`](https://registry.terraform.io/modules/ClickHouse/byoc-onboarding/google) |
| Azure | [ClickHouse/terraform-azurerm-byoc-onboarding](https://github.com/ClickHouse/terraform-azurerm-byoc-onboarding) | [`ClickHouse/byoc-onboarding/azurerm`](https://registry.terraform.io/modules/ClickHouse/byoc-onboarding/azurerm) |
| Azure per-infra IAM | same as Azure, `modules/per-infra-iam` | `ClickHouse/byoc-onboarding/azurerm//modules/per-infra-iam` |

## Migrating

Replace the git `source` with the registry address and add a `version`. Keep
the `module` block name, so the resource addresses in your state stay the same:

```diff
 module "clickhouse_onboarding" {
-  source = "github.com/ClickHouse/terraform-byoc-onboarding.git//modules/aws?ref=v2.5.1"
+  source  = "ClickHouse/byoc-onboarding/aws"
+  version = "~> 3.0"

   external_id = "<external-id-provided-by-clickhouse>"
 }
```

Then run `terraform init -upgrade` and `terraform plan`.

`v3.0.0` of each new module has the same resources, inputs and outputs as
`v2.5.1` of this repository. Coming from `v2.5.1`, the plan shows no changes
for GCP and Azure. For AWS it shows only an in-place update of the `version`
tag on the IAM roles and the Karpenter instance profile. Nothing is created,
replaced or destroyed. If you are on an older release, review the plan as you
would for any module upgrade.

OpenTofu users: until the modules are listed on the OpenTofu Registry, use the
git source of the new repository, for example
`github.com/ClickHouse/terraform-aws-byoc-onboarding.git?ref=v3.0.0`.

## Existing git sources

Every existing `?ref=v1.x` and `?ref=v2.x` source keeps working: this
repository is archived, not deleted, and its tags stay in place.
