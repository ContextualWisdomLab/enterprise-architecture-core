# Enterprise Architecture Core Development Context

Follow `AGENTS.md`, the accepted ADRs, and the central ContextualWisdomLab
`.github` governance.

Preserve these boundaries:

- `enterprise-architecture-core`: capability, application, technology,
  interface, lifecycle, assessment, objective, initiative, scenario.
- `semantic-data-portal`: Data/AI context, glossary, lineage, product contract,
  trust, and certification.
- `pg-erd-cloud`: observed physical database/schema evidence.
- `LineageWeave`: inferred or proposed lineage only.

Do not add an arbitrary meta-model editor, Cypher write API, or LLM auto-approval
path in the initial product.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
