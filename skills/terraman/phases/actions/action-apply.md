# Action: Apply

Application (`terraform apply`) in `workDir`.

## Execution
- **State**: `planGenerated: true`.
- **Check**: Request `AskUserQuestion` if `--auto-apply` is not set.
- **Apply**: Execute `${config.terraformBin} apply "tfplan"`. Check `exit_code`.
- **Result**: On success, `currentPhase = "completed"`.

[CONSTRAINTS]
- On error, record in `errors` (`state.json`) and transition to `action-error-recovery`.
- Always request confirmation if `--auto-apply` is not set.
