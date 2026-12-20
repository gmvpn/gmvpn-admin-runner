# GMVPN Admin Runner

Public source repository for GitHub-hosted jobs used by GMVPN Admin.

## Security boundary

- Uses ephemeral GitHub-hosted runners, never a self-hosted runner in this public repository.
- No workflow is triggered by pull requests or untrusted fork code.
- GitHub token permissions are read-only by default and scoped per job.
- Runtime credentials are supplied through GitHub Actions Secrets or protected Environments. Never commit credentials, database URLs, private keys, or production data.
- The runner never connects directly to PostgreSQL; it communicates with the private Admin Backend over HTTPS.
- Only allow-listed task types may be executed. The backend must never send arbitrary shell commands or source code for execution.

## Required secrets (when backend is deployed)

- ADMIN_API_BASE_URL: HTTPS URL of the Admin API.
- ADMIN_RUNNER_TOKEN: dedicated, revocable runner credential.

Do not put PostgreSQL credentials or broad personal access tokens in this repository.

## Status

Initial scaffold only. Real collection and action execution remain disabled until the backend API contract, authentication, deployment, and task allow-list are implemented and tested.
