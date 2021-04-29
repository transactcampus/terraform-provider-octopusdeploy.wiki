The current repository is the fork of the official [terraform-provider-octopusdeploy](https://github.com/OctopusDeployLabs/terraform-provider-octopusdeploy). It contains the official and Transact (custom) releases.

**Note**: All Transact release versions contain `-tc{v}` suffix.

Transact release version difference:
* FIX: Added `worker_pool_id` attribute to `run_script_action`.
* FIX: ~~Fixed `sort_order` option for `octopusdeploy_environment` resource. Official release bug: `sort_order` option is in read-only mode and can not be used for sorting Environments.~~ Fixed in Official release.
* FEATURE: Added `runbook` and `runbook_process` resources.
* FEATURE: Added Transact Jira Gateway.

The build uses [Transact go-octopusdeploy](https://github.com/transactcampus/go-octopusdeploy) go dependency instead of the official [go-octopusdeploy](https://github.com/OctopusDeploy/go-octopusdeploy) dependency.

