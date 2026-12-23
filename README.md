## Key vault

[![Changelog](https://img.shields.io/badge/changelog-release-green.svg)](https://github.com/miljodir/terraform-azurerm-key-vault/wiki/main#changelog)
[![TF Registry](https://img.shields.io/badge/terraform-registry-blue.svg)](https://registry.terraform.io/modules/miljodir/key-vault/azurerm/)

Creates an Azure Key Vault with private endpoint and private DNS record.
Public access is denied by default.

Purge protection defaults to enabled when the final vault name starts with `p`,
including when `key_vault_name` is set explicitly. Set
`purge_protection_enabled` to `true` or `false` to override the naming default.
Azure does not let you disable purge protection once it is enabled.

`soft_delete_retention_days` defaults to 90 days and also sets the purge
protection window. Azure sets retention at vault creation, even when purge
protection is off. When upgrading an existing deployment, explicitly set
`soft_delete_retention_days` to the vault's current value if it differs from
90 days, including vaults created with the 30-day default in module v1.5.0.
AzureRM rejects changes to a vault's existing retention. Review the plan
before applying.
