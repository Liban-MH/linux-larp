
# Linux LARP

**Linux Analysis & Reconnaissance Platform**

A modular, open-source Linux security auditing and DevSecOps platform written in Python.

> **Status:** Early development. The features described below are planned and are not yet available.

## Overview

Linux LARP aims to help administrators and security enthusiasts identify Linux security misconfigurations, understand their implications, and explore appropriate remediation options.

The platform prioritizes read-only auditing, clear explanations, explicit approval for changes, and reliable backups and rollback.

## Planned Security Modules

| Module | Purpose |
|---|---|
| SSH Auditor | Analyze SSH server configuration and security settings. |
| Network & Firewall Inspector | Inspect listening ports, services, and firewall configurations. |
| User & Permission Auditor | Examine privileged accounts and potentially unsafe permissions. |
| File Integrity Monitor | Detect changes to monitored files using SHA-256. |
| Authentication Log Analyzer | Examine login activity and suspicious authentication patterns. |
| Persistence Detector | Review services, scheduled tasks, and startup mechanisms. |

## Technology Stack

- **Application:** Python, Typer, Rich, FastAPI
- **Testing:** Pytest, Ruff
- **Security:** Bandit, pip-audit, Trivy, Gitleaks
- **DevOps:** GitHub Actions, Dependabot, Docker, Terraform
- **Development:** Ubuntu Server 24.04 LTS and Kali Linux in VirtualBox

## Development Roadmap

- [ ] Python project setup and CLI foundation
- [ ] Six security auditing modules
- [ ] Findings, severity ratings, and report generation
- [ ] Safe remediation, backups, and rollback
- [ ] FastAPI REST API
- [ ] Docker and Terraform integration
- [ ] Automated CI/CD and security scanning
- [ ] Integration testing, documentation, and initial release

## Installation

Installation instructions will be provided with the first working release.

## Security Disclaimer

Linux LARP is intended for authorized auditing, education, and system administration. Findings do not necessarily indicate that a system has been compromised.

Auditing will be read-only by default. Supported remediation operations will require explicit user confirmation.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
