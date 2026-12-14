# Security and what stays out of this repository

This repository is public. Anything committed here, including in a later-deleted file or an old commit, should be treated as published.

## Reporting a problem

Use GitHub's private vulnerability reporting on this repository (Security tab → Report a vulnerability). Please don't open a public issue for security problems.

## Never commit

| Never | Where it goes instead |
|---|---|
| API keys, tokens, passwords, `.env` files, key files | A local `.env` (ignored by git) or a password manager |
| Personal information: home address, phone, ID numbers, personal email, location data from real sessions | Nowhere in git |
| Accelerator, investor and competition applications; pitch videos | The private business repository |
| Pricing, revenue, budgets, dated personal goals | The private business repository |
| Names or messages of people contacted (users, cofounder candidates, mentors) | The private business repository, summarized |
| Raw images, flight logs and session recordings | Local storage; share a redacted sample if a test needs one |

## Safeguards on this repository

- `.gitignore` blocks `.env`, key and credential files, media and session logs.
- Recommended settings (Settings → Code security): secret scanning and push protection on, so a push containing a known secret format is blocked ([GitHub docs](https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection)); private vulnerability reporting on; Dependabot alerts on once code lands.
- Commits should use a GitHub no-reply email address rather than a personal one.
- `main` is changed only through pull requests.

## If something sensitive gets pushed

1. Assume it is already copied. Revoke or rotate any secret first.
2. Then remove it from history and force-push, and ask GitHub support to clear cached views if needed.
