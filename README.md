---
description: "Design specifications and historical implementation notes for Shipper CLI features and architecture."
---

# Shipper CLI Specifications

![Shipper Banner](https://raw.githubusercontent.com/shippercli/assets/main/banner.png)

Detailed specifications for Shipper CLI features and architecture.

These documents include design proposals and historical implementation notes.
Issue dates and review statuses are retained in each document. Statements about
implementation must be checked against the current CLI/provider source and
release documentation before being treated as supported behavior.

## Specifications

### Core Features

- [CLI Commands](./cli-commands.md) - Command definitions and usage
- [Configuration System](./configuration-system.md) - shipper.yml schema
- [Deployment Execution](./deployment-execution.md) - Apply/plan workflow
- [Plan/Apply Workflow](./plan-apply-workflow.md) - Declarative deployment
- [Provider Architecture](./provider-architecture.md) - Plugin system
- [Site Lifecycle](./site-lifecycle.md) - Creation, update, deletion

### Provider-Specific

- [Ploi Provider](./ploi-provider.md) - Ploi.io integration
- [Forge Provider](./forge-provider.md) - Laravel Forge integration
- [FTP / FTPS Provider](./ftp-provider.md) - Prebuilt file deployment, transport security, and ownership-safe cleanup

### Advanced Features

- [Build System](./build-system.md) - PHAR binary creation
- [GitHub Actions](./github-actions.md) - CI/CD workflows
- [Database Management](./MAR-22-database-management.md) - DB provisioning
- [Environment Variables](./MAR-23-environment-variables.md) - Variable management
- [Deploy Scripts](./MAR-32-deploy-scripts.md) - Deployment automation
- [Domain Aliases](./domain-aliases.md) - Multi-domain support
- [SSL Management](./ssl-management.md) - Certificate handling

### Architecture

- [Strict Type System](./strict-type-system.md) - Type safety standards
- [Variable Interpolation](./variable-interpolation.md) - Config templating
- [Security Hardening](./security-hardening.md) - Security practices

## License

MIT

[![advertisement](https://ads.servead.net/i/c9b95823-e400-4fea-b8f9-914c825390a0.svg)](https://ads.servead.net/c/c9b95823-e400-4fea-b8f9-914c825390a0)
