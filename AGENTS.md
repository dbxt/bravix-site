# Contributor guidance

Before changing this repository, load and follow this file, `docs/project-context.md`, `docs/quality-gates.md`, and the approved task contract and scope supplied for the work. The operator-provided authorized engineering policy bundle and its exact revision are supplied privately at intake; do not publish them here. Fail closed—stop and ask the owner—if the bundle or revision is missing, cannot be verified, or conflicts with local guidance.

## Scope and safety

- Make scoped changes only; preserve existing architecture and protected references.
- Match verification to risk and report exactly what was and was not checked. Never claim unrun checks passed.
- By default, perform at most one targeted remediation round, then escalate remaining failures; this is not permission to waive requirements.
- Do not incur unapproved spend, deploy, or change live services or automation.
- Do not push directly to protected `main`.
- Treat `main` as production-sensitive: pushes to it invoke the deployment workflow and its scheduled feed-refresh job. Any merge to `main` requires separate explicit owner release approval; code review alone is not release approval.
- Keep private data, credentials, and sensitive content out of public documentation, logs, and changes.
