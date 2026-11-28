# Security Policy

## Reporting a vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Use GitHub's private vulnerability reporting instead:
**Security → Report a vulnerability** on https://github.com/dariuszkusz/h2l/security/advisories/new

Include, where possible:
- the affected image version (`docker inspect ghcr.io/dariuszkusz/h2l:<tag> --format '{{ index .Config.Labels "org.opencontainers.image.version" }}'`),
- steps to reproduce or a proof of concept,
- the impact you observed.

Do not include real personal data, form submissions, license keys or secrets in your report.

We aim to acknowledge reports within 5 business days and will keep you informed about the fix and release.

## Supported versions

Security fixes are provided for the latest minor release. Pin and regularly update `H2L_VERSION`.

## Hardening checklist

- Use strong, unique values for `POSTGRES_PASSWORD`, `JWT_SIGNING_KEY` and `ENCRYPTION_AES_GCM_KEY`; never commit `.env`.
- Expose h2l only over HTTPS (`--profile https` with Caddy or your own reverse proxy).
- Prefer `CONNECTOR_ALLOWED_HOSTS` over `CONNECTOR_ALLOW_PRIVATE_NETWORKS=true`.
- Back up the database and keep `ENCRYPTION_AES_GCM_KEY` with the backups in a secure location.
- Verify image signatures with cosign before deploying (see README).
