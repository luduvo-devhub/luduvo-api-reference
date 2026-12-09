# Contributing

Edit docs/openapi.json and submit a pull request. Include a source link and describe how the contract was established. Document only authorized requests; respect privacy settings and platform rules. Never commit credentials, personal messages, private account information or raw authenticated captures.

For every operation include a unique operationId, tag, source link (x-source), x-status and x-last-verified.

- unverified: inferred from source code or a community report, not independently tested.
- stable: observed through an authorized live request; this does not guarantee official support.
- experimental: observed behavior with uncertain stability.
- deprecated: documented replacement or confirmed retirement; explain the evidence.

Use an ISO date (YYYY-MM-DD) only for a real verification, otherwise null. Describe unknown authorization requirements explicitly rather than claiming anonymous access. Use redacted or synthetic examples, and distinguish observed response fields from assumptions. Do not guess quotas or OAuth scopes.

Validate OpenAPI and check that all path parameters are declared before submitting. Update the changelog for material changes.
