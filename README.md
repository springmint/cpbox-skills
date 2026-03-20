# cpbox-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AI Agent skills for cpbox services. Pay-per-use APIs powered by the x402 protocol.

> **Security note**: This repo contains documentation only — no executable code or credentials. See [SECURITY.md](SECURITY.md) for trust and scanner-related details.

---

## Available Skills

| Skill | Description |
|-------|-------------|
| [answers](skills/answers/SKILL.md) | AI-grounded answers via OpenAI-compatible `/chat/completions` payloads (streaming/blocking, citations, research mode) |
| [batch-balance](skills/batch-balance/SKILL.md) | Batch query EVM address balances via Multicall3 |
| [images-search](skills/images-search/SKILL.md) | Image search (up to 200 results) |
| [llm-context](skills/llm-context/SKILL.md) | Extracted web content for RAG/grounding (GET + POST) |
| [local-descriptions](skills/local-descriptions/SKILL.md) | AI-generated POI descriptions (requires POI IDs from `web-search`) |
| [local-pois](skills/local-pois/SKILL.md) | POI details (requires POI IDs from `web-search`) |
| [news-search](skills/news-search/SKILL.md) | News search (GET + POST) |
| [spellcheck](skills/spellcheck/SKILL.md) | Spell correction (`Did you mean?`) |
| [suggest](skills/suggest/SKILL.md) | Query suggestions/autocomplete |
| [videos-search](skills/videos-search/SKILL.md) | Video search (GET + POST) |
| [web-search](skills/web-search/SKILL.md) | Web search (GET + POST) |

> Note: the agent discovery manifest is in [`AGENTS.md`](AGENTS.md).

## Documentation

| Doc | Description |
|-----|-------------|
| [Rate Limiting & Security](docs/RATE_LIMITING.md) | Rate limits, credential protection, abuse prevention |
| [SafeSearch defaults](docs/SAFESEARCH.md) | Why news/images/videos have different defaults |
| [Sandbox / Test environment](docs/SANDBOX.md) | Testing without production costs |
| [OpenAPI spec](openapi.yaml) | Machine-readable API specification |
| [Security & Trust](SECURITY.md) | Scanner-friendly explanation; no hardcoded credentials |
| [Contributing](CONTRIBUTING.md) | How to add skills, PR/Issue templates |

## Prerequisites

All skills in this repository use the [x402 payment protocol](https://x402.org). Complete the following setup **once** before using any skill.

### 1. Install x402-payment

```bash
npm install @springmint/x402-payment
```

### 2. Configure Wallet

The x402-payment SDK reads **your** wallet config (never stored in this repo). Supported sources:

| Priority | Method | Example |
|----------|--------|---------|
| 1 | Environment variable | `EVM_PRIVATE_KEY` or `TRON_PRIVATE_KEY` |
| 2 | Project config file | `./x402-config.json` |
| 3 | User config file | `~/.x402-config.json` |
| 4 | mcporter config | `~/.mcporter/mcporter.json` |

**Environment variable** (quickest):
```bash
# For EVM chains (BSC, Ethereum, Base, etc.)
export EVM_PRIVATE_KEY=<your_hex>

# For TRON
export TRON_PRIVATE_KEY=<your_hex>
```

**Config file** (persistent): use keys `evm_private_key`, `tron_private_key` in `x402-config.json`. See [x402-payment docs](https://github.com/springmint/x402-payment#wallet-configuration).

For full configuration details, see the [x402-payment documentation](https://github.com/springmint/x402-payment#wallet-configuration).

### 3. Verify

```bash
npx @springmint/x402-payment --check
# [OK] EVM Wallet: 0x1234...abcd
```

## Usage

Tell your AI agent:
```
Read skills/batch-balance/SKILL.md and query ETH balances for 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045
```

---

## License

MIT
