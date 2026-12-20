# Security Policy

## Reporting

Do not publish credentials, tokens, database exports, or vulnerability details in issues. Report suspected security problems privately to the repository owner.

## Rules

- Never commit secrets or production data.
- Never add pull-request or pull-request-target workflows that access secrets.
- Keep Actions permissions minimal and explicit.
- Do not use self-hosted runners with this public repository.
- Do not execute arbitrary commands supplied by the backend or an external caller.
- Pin third-party actions to reviewed immutable commit SHAs before production use.
