# Action: Ensure Terraform

Checking/downloading `terraform` in `workDir`.

## Execution
- **Global**: `terraform -v`.
- **Local**: `${config.terraformBin} -v` in `workDir`.
- **Download**: If missing, download (Bash/PowerShell), unpack in `workDir`, and `chmod +x`.

[CONSTRAINTS]
- Use only the found/downloaded path in subsequent Actions.
