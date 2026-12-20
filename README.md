# GMVPN Admin Runner

Public source repository for allow-listed background jobs used by GMVPN Admin.

## Security boundary

- This repository is intentionally **Public** and must contain only non-sensitive source code and workflow definitions.
- Use ephemeral GitHub-hosted Actions runners only. Self-hosted runners are prohibited for this public repository.
- Current workflows are manual-only (`workflow_dispatch`). Never add secret-bearing `pull_request`, `pull_request_target`, or untrusted fork workflows.
- Set explicit least-privilege `permissions` per workflow/job, short timeouts, concurrency controls, and disable persisted checkout credentials.
- Runtime credentials are supplied only through GitHub Actions Secrets/Environments or an appropriate secret manager. Never commit credentials, database URLs, private keys, production data, or sensitive artifacts.
- Runner communicates with the **Private Admin Backend** only over HTTPS using a dedicated, revocable Runner credential.
- Runner never receives PostgreSQL credentials and never connects directly to the private PostgreSQL database.
- Backend may dispatch only allow-listed task types. Never execute arbitrary shell commands, SQL, scripts, source code, or untrusted parameters received from an API caller.
- Admin user, device, collector, and runner credentials are separate. Do not reuse tokens across trust boundaries.

## Runtime secrets (only after backend deployment)

- `ADMIN_API_BASE_URL`: HTTPS URL of the deployed Admin API.
- `ADMIN_RUNNER_TOKEN`: dedicated, revocable Runner credential scoped to Runner endpoints only.

Do not configure PostgreSQL credentials or broad personal access tokens in this repository.

## Current status

The workflow currently performs only a manual scaffold check. It does not call the Admin API, access secrets, collect project data, or execute production tasks. Real task execution remains disabled until authentication, task allow-listing, dispatch/lease protocol, deployment, and security tests are implemented.

## Contract

The authoritative data contract is maintained in the private repository at `gmvpn/gmvpn-admin-backend/contract-json`. Section 16 defines the public Runner/private Backend/database boundary. Do not duplicate or silently diverge from that contract.
