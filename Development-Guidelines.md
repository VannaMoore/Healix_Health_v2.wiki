## Overview

This page defines the development workflow, branching strategy, and 
conventions used throughout the Healix Health v2 project. These guidelines 
exist to keep the codebase organized, the git history readable, and the 
CI/CD pipeline reliable.

---

## Branching Strategy

Healix Health v2 uses a three-tier branching strategy:
```
main
 └── dev
      ├── feature/auth
      ├── feature/patient-management
      └── feature/appointments
```

### Branch Definitions

| Branch | Purpose | Direct Commits Allowed? |
|---|---|---|
| `main` | Production ready code only | No |
| `dev` | Active development & integration | No |
| `feature/*` | Individual feature development | Yes |

### Branch Rules

- **Never commit directly to `main` or `dev`**
- All work happens on a `feature/` branch
- Feature branches are created from `dev`
- Completed features are merged into `dev` via Pull Request
- `dev` is merged into `main` only when stable and all tests pass

---

## Feature Branch Naming Convention

Feature branches should be named in lowercase with hyphens. 
The name should clearly describe what the branch is for.

| Type | Format | Example |
|---|---|---|
| New feature | `feature/feature-name` | `feature/patient-management` |
| Bug fix | `fix/description` | `fix/appointment-null-error` |
| Documentation | `docs/description` | `docs/api-documentation` |
| Refactor | `refactor/description` | `refactor/patient-service` |

---

## Commit Message Conventions

Commit messages should be clear, concise, and written in the 
**imperative present tense** — write it as a command, not a description 
of what you did.

### Format
```
type: short description of change
```

### Types

| Type | When To Use |
|---|---|
| `feat` | Adding a new feature |
| `fix` | Fixing a bug |
| `test` | Adding or updating tests |
| `docs` | Documentation changes |
| `refactor` | Code changes that don't add features or fix bugs |
| `chore` | Maintenance tasks (updating packages, config changes) |

### Examples
```
feat: add patient registration endpoint
fix: resolve null reference in appointment service
test: add unit tests for patient service
docs: update API documentation for auth endpoints
refactor: extract validation logic into separate service
```

---

## Pull Request Workflow

1. Create a `feature/` branch from `dev`
2. Build the feature with tests written alongside
3. Confirm all tests pass locally before opening a PR
4. Open a Pull Request targeting `dev`
5. Confirm the CI/CD pipeline passes on the PR
6. Merge into `dev`
7. Delete the feature branch after merging

---

## Definition of Done

A feature is not considered complete until:

- [ ] Feature is fully implemented
- [ ] Unit tests are written and passing
- [ ] Integration tests are written and passing
- [ ] CI/CD pipeline is green
- [ ] Relevant wiki pages are updated
- [ ] Code is clean and follows project conventions

---

## References & Resources

| Resource | Description |
|---|---|
| [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) | The commit message convention used in this project |
| [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) | GitHub's official branching workflow guide |

---

*For details on the CI/CD pipeline, see the 
[CI/CD Pipeline](./CICD-Pipeline).*