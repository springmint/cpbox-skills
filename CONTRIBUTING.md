# Contributing to cpbox-skills

Thanks for your interest in contributing!

## How to Contribute

### Reporting Issues

Use our [GitHub Issue templates](.github/ISSUE_TEMPLATE/):

- **[Bug Report](.github/ISSUE_TEMPLATE/bug_report.md)** — Incorrect behavior, documentation errors, or API mismatches
- **[Feature Request](.github/ISSUE_TEMPLATE/feature_request.md)** — New skill ideas or improvements

Include: skill name, expected vs actual behavior, and request/response details (redact private keys).

### Submitting Pull Requests

1. Fork the repo and create a branch from `main`
2. Make your changes
3. Open a PR — the [Pull Request template](.github/PULL_REQUEST_TEMPLATE.md) will guide you
4. Ensure the checklist is complete and CI passes (if configured)

## Adding a New Skill

1. Create a new directory with your skill name (e.g., `my-skill/`)
2. Add a `SKILL.md` file with frontmatter:

```yaml
---
name: my-skill
description: Brief description of what this skill does.
version: 1.0.0
dependencies:
  - "@springmint/x402-payment"
---
```

3. Include these sections in `SKILL.md`:
   - Service URLs
   - Endpoint
   - Payment Flow
   - Usage examples (CLI, Library, Go)
   - Request/Response format
   - Error codes
   - Pricing

4. Update the root `README.md` to add your skill to the Available Skills table.
5. If the skill adds a new API path, update `openapi.yaml`.

## Skill Guidelines

- Each skill should be self-contained in its own directory
- All x402-protected endpoints must document the payment flow
- Include examples in at least two languages (Node.js + Go)
- Document pricing clearly
- Keep `SKILL.md` focused on client usage, not server configuration
- Use `version` in frontmatter and bump when making breaking changes

## Related Documentation

- [Rate Limiting & Security](docs/RATE_LIMITING.md)
- [SafeSearch defaults](docs/SAFESEARCH.md)
- [Sandbox / Test environment](docs/SANDBOX.md)
- [OpenAPI specification](openapi.yaml)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
