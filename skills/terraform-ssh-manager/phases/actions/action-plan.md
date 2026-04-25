# Action: Plan

`terraform plan` in `workDir`.

## Execution
- **Init**: `${config.terraformBin} init -upgrade` (if `.terraform` is missing).
- **Plan**: `${config.terraformBin} plan -out=tfplan`.
- **Analysis**: Errors → `action-error-recovery`. Success → `planGenerated: true`, `currentPhase: "apply"`.

[CONSTRAINTS]
- Mandatory error check.
