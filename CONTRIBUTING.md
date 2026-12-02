# Contributing to SecureOps

Thank you for your interest in contributing to SecureOps!

SecureOps is an experimental application security and threat detection platform. Contributions involving backend development, security engineering, machine learning, testing, documentation, and infrastructure are welcome.

## Getting Started

1. Fork the repository.
2. Clone your fork locally.
3. Follow the development setup instructions in README.md.
4. Browse the open GitHub issues.
5. Comment on the issue you would like to work on to avoid duplicate work.

Issues labeled `good first issue` are recommended for new contributors.

## Development Workflow

Create a separate branch for your contribution.

```bash
git switch -c fix/issue-description
```

Use descriptive branch names, such as:

- `fix/detection-validation`
- `feature/incident-export`
- `test/auth-service`
- `docs/setup-guide`

Keep changes focused on the issue you are addressing.

## Coding Guidelines

- Follow the existing project structure and coding conventions.
- Write clear and maintainable code.
- Avoid unnecessary dependencies.
- Add tests for new features and bug fixes.
- Preserve backward compatibility where possible.
- Do not commit credentials, private keys, tokens, or sensitive security data.
- Do not modify unrelated files or generated benchmark results unless necessary.

## Testing

Run the relevant tests before submitting a pull request.

### Python

```bash
python -m pip install -r requirements.txt
python -m pytest -q
```

Refer to the CI workflow for any additional test dependencies.

### Java

From the relevant Spring Boot service directory:

```bash
mvn verify
```

Ensure the required database and environment configuration are available.

## Pull Requests

When submitting a pull request:

- Describe the problem and your proposed solution.
- Reference the relevant GitHub issue.
- Explain any important implementation decisions.
- Include relevant tests and their results.
- Disclose known limitations.
- Ensure applicable CI checks pass.

Contributors are expected to understand and be able to explain their submitted changes, including code produced with AI-assisted development tools.

## Security

Security testing must be conducted only in authorized and controlled environments.

Do not publicly disclose sensitive vulnerabilities, credentials, or exploit details. Refer to SECURITY.md for vulnerability reporting instructions.

## Code Review

All contributions are subject to maintainer review. Changes may be requested to improve correctness, security, maintainability, or test coverage.

Please keep discussions respectful and constructive.

Thank you for helping improve SecureOps!