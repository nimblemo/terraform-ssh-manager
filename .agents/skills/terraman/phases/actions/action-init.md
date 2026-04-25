# Action: Init

Initialization/gathering of `configFile`.

## Execution
- **Check**: `Glob`/`Read` `configFile` in `workDir`. If it exists, complete the Action.
- **Gathering**: If missing, ask the user (`AskUserQuestion`, max 4 at a time):
  - Servers (IP, SSH).
  - Infrastructure modules (name, packages, files, services, instructions).
- **Generation**: `Write` `configFile` (containing everything) in `workDir`.
- **Output**: `configFilesExist: true`, transition to `action-recheck-diff`.
