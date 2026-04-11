# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly:

**Email:** security@arxqm.com

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Suggested fix (if any)

We will acknowledge receipt within 24 hours and provide a detailed response within 72 hours.

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest  | Yes       |

## Security Practices

- All dependencies are monitored via Dependabot
- Secret scanning is enabled via gitleaks
- Code review is required for all changes (CODEOWNERS)
- FIPS 140-3 cryptography via aws-lc-rs (CMVP #4631)
