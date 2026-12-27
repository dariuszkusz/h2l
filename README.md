<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/h2l-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="brand/h2l-logo-light.svg" />
    <img src="brand/h2l-logo-light.svg" alt="h2l — Human-to-Loop Workflow Integrator" width="320" />
  </picture>
</p>

# h2l — Human-in-the-Loop for workflow engines

**h2l** is a self-hosted B2B platform that adds human steps to automated workflows in **Camunda 8 (Zeebe)**, **n8n** and any HTTP/webhook-based engine — without building a custom form portal for every process.

- **Drag-and-drop form builder** — versioned forms, conditional logic, validation, EN / DE / PL labels.
- **End-user task portal (PWA)** — works on mobile and offline, group queues with claim/unclaim, WCAG 2.1 AA.
- **Privacy by default** — fields marked as sensitive are encrypted (AES-256-GCM) and returned to the workflow only as a Claim-Check reference, so personal data does not end up in engine history.
- **Reliable delivery** — outbox with retries, idempotency and a dead-letter queue with manual retry.

> This repository contains **deployment files only** (Docker Compose, configuration template, backup script). The application is distributed as a Docker image; the source code is not published.

---

## Plans

| | **Free** | **Pro** | **Enterprise** |
| :--- | :--- | :--- | :--- |
| Active workflow connectors | 1 | Per license | Unlimited |
| Active published processes | 1 (multiple steps/forms inside) | Per license | Unlimited |
| End users (PWA) | Unlimited | Unlimited | Unlimited |
| Admin / designer accounts | 1 | Multiple | Multiple + advanced RBAC |
| Camunda 8, n8n, HTTP connectors | ✓ | ✓ | ✓ |
| Offline PWA, EN/DE/PL, WCAG 2.1 AA | ✓ | ✓ | ✓ |

The Free plan needs no registration and no license key. Paid plans are unlocked with an offline-verifiable license key bound to your instance (**Settings → License** in the app). License keys work in air-gapped networks. The Free plan covers one instance (one database) per organisation, including any development, test or staging instance; each additional instance needs its own license key. h2l is intended for business use only.

---

## Quickstart (`docker run`)

All-in-one container with embedded PostgreSQL 17 and persistent storage in `/data`:

```bash
# Create the keys once; an existing h2l.env is never overwritten
[ -f h2l.env ] || (umask 077; printf 'JWT_SIGNING_KEY=%s\nENCRYPTION_AES_GCM_KEY=%s\n' \
  "$(openssl rand -base64 48)" "$(openssl rand -base64 32)" > h2l.env)

docker run -d \
  --name h2l \
  -p 8080:8080 \
  -v h2l_data:/data \
  --env-file h2l.env \
  ghcr.io/dariuszkusz/h2l:latest
```

Open **http://localhost:8080** and complete the setup wizard (language, first admin account, colour palette, optional SMTP and first workflow connector).

> **Back up `h2l.env`.** `ENCRYPTION_AES_GCM_KEY` encrypts connector secrets, sensitive form fields and attachments. Losing it makes that data unreadable.

To upgrade, back up the `h2l_data` volume, then recreate the container with the same `h2l.env` and volume:

```bash
docker pull ghcr.io/dariuszkusz/h2l:latest
docker stop h2l && docker rm h2l
# then run the `docker run` command above again
```

---

## Production deployment (`docker compose`)

External PostgreSQL 17 container and optional automatic HTTPS via Caddy:

```bash
git clone https://github.com/dariuszkusz/h2l.git
cd h2l
cp .env.example .env        # set POSTGRES_PASSWORD, JWT_SIGNING_KEY, ENCRYPTION_AES_GCM_KEY
docker compose up -d
```

Automatic HTTPS (Let's Encrypt) for a public domain:

```bash
H2L_DOMAIN=h2l.example.com docker compose --profile https up -d
```

Pin a version for production upgrades:

```bash
H2L_VERSION=1.0.0 docker compose up -d
```

### Connecting to engines on your network

Outbound connector calls are protected against SSRF. Private and loopback addresses (e.g. a Camunda or n8n instance on `localhost` or your LAN) are blocked by default. Allow them explicitly in `.env`:

```bash
CONNECTOR_ALLOWED_HOSTS=camunda.internal,n8n.internal   # preferred: specific hosts
# or
CONNECTOR_ALLOW_PRIVATE_NETWORKS=true
```

Cloud metadata endpoints (`169.254.169.254`, …) are always blocked. For Camunda 8, point the connector **BaseUrl** to the Orchestration Cluster REST API root (e.g. `http://camunda:8080`), not to the Operate UI (`/operate`).

---

## Backup & restore

```bash
./scripts/backup-postgres.sh backup                  # writes ./backups/h2l-<db>-<timestamp>.dump + SHA-256
./scripts/backup-postgres.sh restore ./backups/<file>.dump
```

Old backups are pruned after `BACKUP_RETENTION_DAYS` (default 30).

---

## Verifying the image

Official images are signed with [Sigstore cosign](https://docs.sigstore.dev/) (keyless) and ship an SBOM:

```bash
cosign verify ghcr.io/dariuszkusz/h2l:1.0.0 \
  --certificate-identity-regexp 'https://github.com/dariuszkusz/h2l-source/\.github/workflows/release\.yml@refs/tags/v.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

---

## Integrations

- **Camunda 8** — job worker for service tasks of type `h2l-human-task`; download a ready Element Template for Camunda Modeler from the form designer.
- **n8n** — community node `n8n-nodes-h2l` (Create & Wait for Form, Get Sensitive Data) or a copy-paste HTTP Request + Wait template.
- **HTTP / webhooks** — universal connector with HMAC-SHA256 signed callbacks.

---

## Support & security

- Questions and bug reports: [GitHub Issues](https://github.com/dariuszkusz/h2l/issues).
- Security vulnerabilities: see [SECURITY.md](SECURITY.md) — please do not open public issues for them.

## License

h2l is proprietary software. Use of the Docker image is governed by the [h2l End User License Agreement](LICENSE). The Free plan may be used at no cost within its limits; paid plans require a valid license key. Personal data processed for licensing and sales is described in the [Privacy Policy](PRIVACY.md). Licensing enquiries: kuszynski.darek@gmail.com.
