# Action: Setup Provider

Installation of `terraform-provider-system`.

## Execution
- **Registry**: Create `versions.tf` (`source="neuspaces/system"`). `terraform init`. On success → complete.
- **Fallback**:
  - If error, detect platform:
    - **OS**: Use `uname -s` or `$PSVersionTable.OS` (win32, linux, darwin).
    - **Arch**: Use `uname -m` or `$Env:PROCESSOR_ARCHITECTURE` (amd64, arm64).
  - Download matching release from GitHub (e.g., `system_v1.0.0_linux_amd64.zip`).
  - Unpack in the correct plugin directory:
    - **Linux/macOS**: `~/.terraform.d/plugins/registry.terraform.io/neuspaces/system/<version>/<os_arch>/`
    - **Windows**: `%APPDATA%/terraform.d/plugins/registry.terraform.io/neuspaces/system/<version>/<os_arch>/`
- **Check**: Repeat `init`. Success → `providerStatus.installed: true`, `currentPhase: "generate-tf"`.

[CONSTRAINTS]
- Record errors and transition to `action-error-recovery`.
