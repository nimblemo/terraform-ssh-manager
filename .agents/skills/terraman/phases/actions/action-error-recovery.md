# Action: Error Recovery

Handles errors during Terraform operations and attempts automated or guided recovery.

## Execution

1. **Analysis**:
   - Read `RunCommand` logs and `state.json` to identify the failure point.
   - Categorize the error:
     - **State Lock**: "Error: Error acquiring the state lock".
     - **Auth Error**: "Error: 401 Unauthorized" or "Permission denied".
     - **Syntax Error**: "Error: Invalid character" or "Argument required".
     - **Network Error**: "Error: Failed to download module".

2. **Automated Fixes**:
   - **State Lock**: Execute `${config.terraformBin} force-unlock <lock_id>` (if lock ID is available in logs).
   - **Auth/SSH Error**: Check `configFile` for correct host/user details. Request confirmation/updated details via `AskUserQuestion`.
   - **Syntax Error**: If occurring in generated files, trigger regeneration via `action-generate-tf`.
   - **Network Error**: Retry the failed action once after a short delay.

3. **Guided Recovery**:
   - If automated fix fails or error is unknown, ask the user for assistance:
     - `AskUserQuestion` with error details and options (Retry, Rollback, Manual Fix, Abort).

4. **Transition**:
   - On success: Return to the failed Action.
   - On failure/Abort: Set `currentPhase: "failed"` and document the reason in `state.json`.

[CONSTRAINTS]
- Record all recovery attempts in the `errors` array in `state.json`.
- Do not perform destructive operations (like `force-unlock`) without user confirmation if the lock ID is missing or ambiguous.
