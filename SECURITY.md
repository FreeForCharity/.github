# Security Policy

Free For Charity takes the security of our donated websites and infrastructure seriously. This is the **default security policy** for all repositories in the [FreeForCharity](https://github.com/FreeForCharity) organization. Individual repositories may publish their own `SECURITY.md` to override this default.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Use one of these private channels:

1. **GitHub Private Vulnerability Reporting** (preferred) — click the **Security** tab on the affected repository, then **Report a vulnerability**. Available on every FFC repo.
2. **Email** — clarkemoyer@freeforcharity.org with the subject line `SECURITY: <repo-name>`.

Please include:

- The repository or domain affected
- A description of the vulnerability
- Steps to reproduce (or a proof-of-concept)
- The potential impact, as you see it

You should receive an acknowledgment within **72 hours**. We will keep you informed of progress toward a fix and may ask for additional information.

## Scope

This policy covers all repositories in the [FreeForCharity](https://github.com/FreeForCharity) organization, including:

- Donated charity websites (`FFC-EX-*`)
- Internal tooling and infrastructure (`FFC-IN-*`)
- Cross-cutting automation (e.g. `FFC-Cloudflare-Automation`)

## Out of scope

- Vulnerabilities in third-party services we use (Cloudflare, GitHub, Microsoft 365) — please report those upstream
- Findings that require physical access to a maintainer's machine
- Self-XSS or social engineering

## Defensive controls already in place

| Control | Scope |
|---|---|
| Dependabot alerts + security updates | All repos |
| CodeQL code scanning (default setup) | All public repos |
| Secret scanning + push protection | All public repos |
| Branch protection on `main` (signed commits, required reviews) | Enforced via org-level rulesets |
| Two-factor authentication | Required for all org members |
| Private Vulnerability Reporting | Enabled on every repo |

## Coordinated disclosure

We follow coordinated disclosure. After a fix ships we will, with your permission, credit you in the release notes and the GitHub Security Advisory.

Thank you for helping keep Free For Charity and the charities we serve safe.
