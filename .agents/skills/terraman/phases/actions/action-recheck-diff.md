# Action: Recheck Diff

Checking for changes in `configFile`.

## Execution
- **Comparison**:
  - Check if `${workDir}/${config.stateFile}` exists.
  - If missing (First run): Set `currentPhase = "generate-tf"`.
  - If exists: Compare current `configFile` with the hash from the state file.
- **Decision**: Changes or missing `.tf` → `currentPhase = "generate-tf"`. Otherwise → `currentPhase = "plan"`.
