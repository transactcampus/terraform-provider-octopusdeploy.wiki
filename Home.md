The current repository is the fork of the official [terraform-provider-octopusdeploy](https://github.com/OctopusDeployLabs/terraform-provider-octopusdeploy). It contains the official and Transact (custom) releases.

**Note**: All Transact release versions contain `-tc` prefix.

Transact release version difference:
* Added `runbook` and `runbook_process` resources.
* Added Transact Jira Gateway.
* ~~Fixed `sort_order` option for `octopusdeploy_environment` resource. Official release bug: `sort_order` option is in read-only mode and can not be used for sorting Environments.~~ Fixed in Official release.
* Uses [Transact go-octopusdeploy](https://github.com/transactcampus/go-octopusdeploy) go dependency instead of the official [go-octopusdeploy](https://github.com/OctopusDeploy/go-octopusdeploy) dependency.

