# Action: Generate TF

Generation of `.tf` and artifacts in `workDir`.

## Execution
- **Read**: `configFile` (SSOT) from `workDir`.
- **HCL Generation**:
  - Create `main.tf`, `variables.tf`, `terraform.tfvars`.
  - For modules (`infrastructure.modules`): `mkdir -p ${config.workDir}/<module>`, save files from the `files` section.
  - Generate HCL (packages, files, services) for each module.
  - Use the `instructions` field as comments.
- **Security**:
  - Passwords in `variables.tf`/`terraform.tfvars`.
  - **.gitignore**: Create or update `.gitignore` in `workDir` to exclude sensitive files:
    - `terraform.tfvars`
    - `.terraform/`
    - `*.tfplan`
    - `terraform.tfstate*`
- **Output**: `currentPhase: "plan"`.
