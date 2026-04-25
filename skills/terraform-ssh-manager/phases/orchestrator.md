# Orchestrator: Terraform SSH Manager

Orchestrates infrastructure creation: checks configs, downloads `terraform`, generates `.tf`, and applies them.

## Config & State Management

1. **Config Loading**: Check for `terraform-ssh-manager.config.yaml` in `workDir` (default `.terraform-ssh-manager/`). If missing — create `workDir` and copy the skill config. Resolve `workDir` to an absolute path from `cwd()`. Extract `configFile` (default `config.yaml`) - this is the single source of truth.
2. **State**: Save state and variables in `${workDir}/${config.stateFile}`. Update after each Action and pass to Actions.

## Decision Matrix

| State in `workDir` | Action |
|-----------------------|--------|
| `${config.configFile}` missing | `action-init` |
| `terraform` not verified | `action-ensure-terraform` |
| `configFile` changed | `action-recheck-diff` |
| `system` provider not installed | `action-setup-provider` |
| Files exist, `.tf` not generated/changed | `action-generate-tf` |
| `.tf` generated, plan missing | `action-plan` |
| Plan exists (`planGenerated: true`), no `--dry-run` | `action-apply` |
| Error at any stage | `action-error-recovery` |
| Apply successful | `action-complete` |

## Execution Protocol

1. **Load**: Load Action from `phases/actions/` (see `specs/action-catalog.md`).
2. **Pass**: Pass configuration variables.
3. **Execute**: Execute strictly within `workDir`. Generate auxiliary module files in subdirectories.
4. **Transition**: Update state and move to the next Action.

## Boot Sequence

1. Read arguments (`--auto-apply`, `--dry-run`).
2. Copy `terraform-ssh-manager.config.yaml` to `workDir`, resolve absolute paths.
3. Check `configFile` (SSOT) in `${workDir}`.
4. `terraform -v` (download locally if missing).
5. Read/create `state.json` (`currentPhase = "init"`).
6. Start orchestration based on the Decision Matrix.
