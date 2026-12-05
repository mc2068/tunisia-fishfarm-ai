# Security Policy

## Supported versions

The project is in its design phase and has no released versions yet. Once a release exists, security fixes will target the latest release on `main`.

## Reporting a vulnerability

Please **do not open a public issue** for security problems.

Report vulnerabilities privately through GitHub's [private vulnerability reporting](https://github.com/mc2068/tunisia-fishfarm-ai/security/advisories/new). Include:

- a description of the issue and its impact,
- steps to reproduce,
- any suggested mitigation.

You can expect an acknowledgement within 5 working days.

## Secrets

Never commit API keys, tokens or credentials. Local configuration belongs in `.env` files, which are git-ignored; document required variables in `.env.example`.
