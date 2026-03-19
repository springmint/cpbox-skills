# Contributing to cpbox-skills

Thanks for your interest in contributing!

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

## Skill Guidelines

- Each skill should be self-contained in its own directory
- All x402-protected endpoints must document the payment flow
- Include examples in at least two languages (Node.js + Go)
- Document pricing clearly
- Keep `SKILL.md` focused on client usage, not server configuration

## Reporting Issues

Open an issue on GitHub with:
- Skill name
- Expected vs actual behavior
- Request/response details (redact any private keys)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
