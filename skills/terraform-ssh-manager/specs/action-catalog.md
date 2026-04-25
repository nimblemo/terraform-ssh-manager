# Action Catalog

Catalog of available actions for `terraform-ssh-manager`.

- `action-init`: Initialization, checking `configFile` (single source of truth) or interactive gathering in `workDir`.
- `action-ensure-terraform`: Checking availability or automatic download of `terraform` to the global folder `${config.workDir}/`.
- `action-setup-provider`: Downloading and configuring the `system` provider in `workDir`.
- `action-recheck-diff`: Checking for configuration changes in `workDir`.
- `action-generate-tf`: Generating `.tf` files based on the gathered configuration. For individual services (UFW, fail2ban), it creates subfolders and generates specific files there.
- `action-plan`: Executing `terraform plan` in `workDir`.
- `action-apply`: Executing `terraform apply` in `workDir`.
- `action-error-recovery`: Handling Terraform errors.

> **Note**: All Actions must receive paths from the configuration passed by the Orchestrator. All relative paths must be resolved from the project root where the skill is running.
