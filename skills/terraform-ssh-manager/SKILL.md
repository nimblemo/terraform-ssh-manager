---
name: terraform-ssh-manager
description: Creation, configuration, and management of servers using terraform-provider-system. Use when you need to "manage server", "setup server", or mention "terraform-ssh-manager".
allowed-tools: Agent, AskUserQuestion, Read, Write, Bash, Glob, Grep, RunCommand
---

# Terraform SSH Manager

Creation, configuration, and management of VPS servers using the `https://github.com/neuspaces/terraform-provider-system` provider. The skill can operate in either interactive mode (via dialog) or based on existing configuration files (defined in `terraform-ssh-manager.config.yaml`).

## Config & Module Approach

1. **Config**: Variables from `terraform-ssh-manager.config.yaml`. The `configFile` (`config.yaml`) in `workDir` is the **single source of truth**.
2. **Init**: Upon first activation, `terraform-ssh-manager.config.yaml` is copied to `workDir`. Paths are absolute.
3. **Isolation**: `config.yaml`, `.tf`, `state.json`, and plans are stored in the root of `workDir`. Module artifacts (scripts, service configs) are in module subdirectories (e.g., `workDir/ufw/`).
4. **State**: The orchestrator reads `terraform-ssh-manager.config.yaml` and saves variables to `${workDir}/${stateFile}`. These variables are passed to Actions.

## Design Principles

1. **State-driven**: The orchestrator invokes Actions based on the state of files in `workDir`.
2. **Interactive Fallback**: If configurations are missing, a requirement gathering dialog is triggered (`AskUserQuestion`).
3. **Auto-Setup**: Automatic installation of the `terraform-provider-system` provider and the `terraform` binary.

## Options

- `--auto-apply`: Apply the configuration without confirmation (after `terraform plan`).
- `--dry-run`: Terminate after `terraform plan` without calling `apply`.

---

## Mandatory Prerequisites

> **Do NOT skip**: Before performing any operations, you **must** completely read the following documents. Proceeding without reading the specifications will result in outputs that do not meet quality standards.

### Specification Documents (Required Reading)

| Document | Purpose | Priority |
|----------|---------|----------|
| [specs/terraform-ssh-manager-requirements.md](specs/terraform-ssh-manager-requirements.md) | Skill requirements and file formats | **P0 - Highest** |
| [specs/action-catalog.md](specs/action-catalog.md) | Catalog of available actions | P1 |

---

## Execution Flow

1. **Phase 0**: Specifications (`specs/`).
2. **Init Config**: Create `workDir`, copy `terraform-ssh-manager.config.yaml`, resolve absolute paths.
3. **Init State**: Check `configFile` (gather requirements if missing).
4. **Ensure Terraform**: Check for or auto-download the `terraform` binary.
5. **Setup Provider**: Install `terraform-provider-system`.
6. **Recheck**: Check for changes in `configFile`.
7. **Generate TF**: Generate `.tf` and module files in subdirectories.
8. **Plan**: `terraform plan` in `workDir`.
9. **Apply**: `terraform apply` (if `--dry-run` is not set).

## Directory Setup

```javascript
// Use workDir from loaded terraform-ssh-manager.config.yaml
const absoluteWorkDir = resolve(cwd(), config.workDir);

Bash(`mkdir -p "${absoluteWorkDir}"`);
```

## Output Structure

```text
. (Current project)
└── [workDir]/
    ├── terraform-ssh-manager.config.yaml
    ├── [configFile]       (Single source of truth, e.g., config.yaml)
    ├── main.tf
    ├── variables.tf
    ├── terraform.tfvars
    ├── [module_1]/        (e.g., ufw)
    │   ├── setup-ufw.sh
    │   └── ufw-setup.service
    └── [module_2]/        (e.g., fail2ban)
        └── jail.local
```

## Reference Documents by Phase

| Phase | Document | Purpose | When to Use |
|-------|----------|---------|-------------|
| 0: Specification Study | [specs/terraform-ssh-manager-requirements.md](specs/terraform-ssh-manager-requirements.md) | Study requirements | Before starting work |
| Init (Pre-planning) | [phases/actions/action-init.md](phases/actions/action-init.md) | Initialization and requirement gathering | At start or when files are missing |
| Recheck | [phases/actions/action-recheck-diff.md](phases/actions/action-recheck-diff.md) | Check for configuration changes | If configuration files have changed |
| Setup | [phases/actions/action-setup-provider.md](phases/actions/action-setup-provider.md) | Provider installation | If the provider is not yet installed |
| Generate | [phases/actions/action-generate-tf.md](phases/actions/action-generate-tf.md) | Terraform file generation | After configuration files are ready |
| Plan | [phases/actions/action-plan.md](phases/actions/action-plan.md) | Create plan (`terraform plan`) | After `.tf` file generation or if no config changes |
| Apply | [phases/actions/action-apply.md](phases/actions/action-apply.md) | Apply configuration | After `.tf` file and plan generation |
