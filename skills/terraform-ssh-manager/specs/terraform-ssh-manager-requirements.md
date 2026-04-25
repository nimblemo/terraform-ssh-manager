# Terraform SSH Manager Requirements

Specification of requirements for the `terraform-ssh-manager` skill and file formats.

## Input Data (Configuration)

Configuration files must be created and read from the `workDir` directory. The single source of truth for all configuration is the file specified by the `configFile` parameter (default `config.yaml`). All system configuration reads must occur exclusively from this file.

### Configuration File (Single Source of Truth: `configFile`)
```yaml
servers:
  - name: web-server-1
    host: 192.168.1.10
    user: root
    port: 22

infrastructure:
  modules:
    - name: base-utils
      packages:
        - curl
        - wget
      instructions: "Install base utilities for server administration."

    - name: nginx
      packages:
        - nginx
      files:
        - path: "/etc/nginx/nginx.conf"
          source: "nginx.conf"
          description: "Main Nginx configuration"
      services:
        - name: nginx
          enable: true
          start: true
      instructions: "Install Nginx web server. Copy the main configuration file and restart the service to apply settings."
```

## Terraform Requirements

- Use the `terraform-provider-system` provider.
- Hide secrets in `variables.tf` and `terraform.tfvars`.
- Perform all actions in the `workDir` directory. Generate auxiliary scripts for services (e.g., UFW) in subfolders inside `workDir`.
- Store orchestrator state in the `stateFile` file inside `workDir`.
- Automatically download the `terraform` binary if it is not available globally.
