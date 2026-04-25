<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/terraform/terraform-original.svg" height="150" alt="Terraform" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://img.icons8.com/color/96/000000/console.png" height="150" alt="SSH / Terminal" />
</p>

<h1 align="center">🌍 Terraform SSH Manager</h1>

<p align="center">
  <img src="https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/yaml-%23ffffff.svg?style=for-the-badge&logo=yaml&logoColor=151515" alt="YAML" />
  <img src="https://img.shields.io/badge/automation-🚀-FF9900?style=for-the-badge" alt="Automation" />
  <img src="https://img.shields.io/badge/Infrastructure_as_Code-00C7B7?style=for-the-badge&logo=terraform&logoColor=white" alt="IaC" />
</p>

> **Terraform SSH Manager** is a vibrant and powerful tool (skill) for automated creation, configuration, and management of VPS servers using the `terraform-provider-system` provider. Operate in both **interactive mode** 🗣️ and **declarative mode** 📜 based on pre-defined configurations!

---

## ✨ Key Features

- 🎯 **Single Source of Truth:** All server and module configurations are described in a single file (`config.yaml`), orchestrating the entire process.
- 🤖 **Interactive Fallback:** Missing configuration? No problem! Terraform SSH Manager automatically launches a requirement-gathering dialog and generates the necessary files for you.
- ⚡ **Auto-Setup Magic:** The skill automatically installs the `terraform` binary (if not present) and downloads the required provider.
- 🛡️ **Environment Isolation:** All working files (`.tf`, `state.json`, configurations) are neatly stored in an isolated working directory (`workDir`), keeping your project root pristine.

## 🛠️ How It Works

The workflow is divided into distinct phases executed by the orchestrator:

1. **Init:** Creates the working directory and copies base settings.
2. **State Gathering:** Reads `config.yaml` or gathers requirements interactively.
3. **Environment Setup:** Verifies and installs Terraform and providers.
4. **Code Generation:** Automatically generates `main.tf`, `variables.tf`, and auxiliary scripts.
5. **Planning:** Runs `terraform plan` to display upcoming infrastructure changes.
6. **Applying:** Executes `terraform apply` (unless `--dry-run` is active).

## ⚙️ Configuration Example

```yaml
servers:
  - name: web-server-1
    host: 192.168.1.10
    user: root
    port: 22

infrastructure:
  modules:
    - name: base-utils
      packages: [curl, wget]
      instructions: "Install base utilities for server administration."

    - name: nginx
      packages: [nginx]
      services:
        - name: nginx
          enable: true
          start: true
      instructions: "Install Nginx web server and start the service."
```

## 🚀 Launch Options

- `--auto-apply`: Apply changes automatically without additional user confirmation.
- `--dry-run`: Stop execution after `terraform plan`, without applying any changes.

## 📁 Directory Structure

```text
. (Your Project Root)
└── [workDir]/
    ├── terraform-ssh-manager.config.yaml       # Base skill settings
    ├── config.yaml                # Main server config (Single source of truth)
    ├── main.tf                    # Generated Terraform code
    ├── variables.tf               # Terraform variables
    ├── terraform.tfvars           # Variable values (hidden secrets)
    └── [module_name]/             # Module directories (e.g., nginx, ufw)
        ├── setup-script.sh
        └── service.conf
```

---
<p align="center">
  <i>🎨 Designed to make system administration routines colorful, simple, and declarative through a user-friendly YAML interface.</i>
</p>
