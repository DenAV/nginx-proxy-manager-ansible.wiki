# Development

## Branching Strategy

```
feature/fix-xxx  →  develop  →  main  →  release (tag vX.Y.Z)
                      ↑           ↑
                    CI + release acceptance
```

| Branch | Purpose |
|--------|---------|
| `feature/*` or `fix/*` | New features or bug fixes |
| `develop` | Integration branch — collects all changes |
| `main` | Stable release branch |

### Workflow

1. Create a branch from `develop`: `git checkout -b fix/issue-42`
2. Make changes, write tests
3. Push and create PR to `develop`
4. CI runs: ansible-lint + flake8 + syntax-check + pytest
5. After review — squash merge to `develop`
6. Prepare and test an exact `develop` release candidate, including live NPM acceptance where required
7. Open a PR to `main` and verify CI and acceptance evidence
8. After approval, merge with a merge commit, verify `main`, and publish the approved tag and GitHub Release
9. Merge `main` back into `develop`

See the repository's [`docs/RELEASING.md`](https://github.com/DenAV/nginx-proxy-manager-ansible/blob/develop/docs/RELEASING.md) for the full release process, approvals, and hotfix workflow.

## CI/CD Pipelines

### CI — Lint & Unit Tests (`.github/workflows/ci.yml`)

Triggers on pushes to `main` and `develop`, and PRs targeting either branch:

| Job | What it does |
|-----|-------------|
| **Lint** | `ansible-lint .` + `flake8 library/` |
| **Syntax Check** | `ansible-playbook --syntax-check` |
| **Unit Tests** | `pytest tests/ -v` |

Molecule is available for local use; it is not currently an automated CI workflow. Live NPM acceptance is a separate release check.

## Running Tests Locally

### Prerequisites

```bash
pip install -r requirements-dev.txt
```

### Unit Tests

```bash
pytest tests/ -v --tb=short
```

Tests mock the `requests` library — no running NPM instance needed. Works on both Linux and Windows.

### Linting

```bash
# Ansible lint
ansible-lint .

# Python lint
flake8 library/
```

### Molecule (requires Docker)

```bash
molecule test
```

This will:
1. Start NPM container (ports 3080/3081/3443)
2. Wait for API readiness
3. Run the role (create a test proxy host)
4. Verify the proxy host exists via API
5. Destroy the container

## Test Structure

```
tests/
└── test_npm_proxy.py    # 22 unit tests
    ├── TestBuildUrl         — URL construction for each action
    ├── TestHttpRequest      — HTTP method dispatch, timeout, error handling
    ├── TestSearchProxyHost  — Search logic (found / not found)
    ├── TestCreateProxyHost  — Create logic (new / exists / ssl / error)
    └── TestDeleteProxyHost  — Delete logic (with cert / without / not found)

molecule/default/
├── molecule.yml    # Docker driver config
├── converge.yml    # Role execution
└── verify.yml      # API assertions
```

## Code Style

- **Python:** flake8 with `max-line-length = 120`, E402 ignored for Ansible modules (see `.flake8`)
- **Ansible:** ansible-lint default rules
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — `feat()`, `fix()`, `docs()`, `test()`

## Secrets

- **Never** commit `api_secret.yml` — it's in `.gitignore`
- Use `ansible-vault` for encryption
- Module parameter `token` has `no_log: True` in `argument_spec`

## Creating Issues

Use labels for priority:
- `priority: P0` (red) — Critical, fix immediately
- `priority: P1` (orange) — Important, next sprint
- `priority: P2` (yellow) — Long-term improvements
