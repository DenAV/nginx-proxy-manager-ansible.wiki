# nginx-proxy-manager-ansible

Ansible role for managing [Nginx Proxy Manager](https://nginxproxymanager.com/) proxy hosts via the REST API.

Create, delete, and manage NPM proxy hosts automatically — no UI interaction required.

## Features

- Create and delete proxy hosts via NPM API
- Automatic SSL certificate provisioning (Let's Encrypt)
- Ansible Vault integration for secure credential storage
- CI/CD with GitHub Actions (lint, unit tests, Molecule integration tests)

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Prerequisites, installation, first run |
| [Configuration](Configuration) | All role variables and defaults |
| [Usage Examples](Usage-Examples) | Create/delete hosts, SSL, batch operations |
| [API Reference](API-Reference) | Full NPM REST API spec, Swagger UI, module coverage |
| [Deployment Guide](Deployment-Guide) | Deploy NPM to Hetzner Cloud or Azure ACI |
| [Development](Development) | Branching strategy, CI/CD, testing, contributing |
| [Troubleshooting](Troubleshooting) | Common errors and solutions |

## Project Structure

```
nginx-proxy-manager-ansible/
├── library/
│   └── npm_proxy.py          # Custom Ansible module (NPM API client)
├── roles/
│   └── npm-management/
│       ├── defaults/main.yml  # Default variables (overridable)
│       ├── vars/main.yml      # Role variables
│       ├── tasks/main.yml     # Role tasks
│       ├── handlers/          # Handlers
│       └── meta/main.yml      # Role metadata
├── deploy/
│   ├── azure/npm-aci.yaml     # Azure ACI deployment manifest
│   └── hetzner/README.md      # Hetzner Cloud quickstart
├── docker/
│   └── docker-compose_npm.yml # Docker Compose for NPM
├── docs/
│   └── swagger.yaml           # NPM REST API spec (OpenAPI 3.1)
├── tests/
│   └── test_npm_proxy.py      # Unit tests (pytest)
├── molecule/
│   └── default/               # Molecule integration tests
├── .github/workflows/
│   ├── ci.yml                 # CI: lint + syntax + unit tests
│   └── integration.yml        # Integration: Molecule + Docker
├── pl_npm-management.yml      # Main playbook
└── requirements-dev.txt       # Dev dependencies
```

## Requirements

- Ansible >= 2.7
- Python >= 3.9
- Docker & Docker Compose
- Nginx Proxy Manager (tested with v2.10.3)

## License

See [LICENSE](https://github.com/DenAV/nginx-proxy-manager-ansible/blob/main/LICENSE).
