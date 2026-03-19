# cpbox-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AI Agent skills for cpbox services. Pay-per-use APIs powered by the x402 protocol.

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

## Prerequisites

All skills in this repository use the [x402 payment protocol](https://x402.org). Complete the following setup **once** before using any skill.

### 1. Install x402-payment

```bash
npm install @springmint/x402-payment
```

### 2. Configure Wallet

The x402-payment SDK looks for private keys in this order:

| Priority | Method | Example |
|----------|--------|---------|
| 1 | Environment variable | `export EVM_PRIVATE_KEY=your_key` |
| 2 | Project config file | `./x402-config.json` |
| 3 | User config file | `~/.x402-config.json` |
| 4 | mcporter config | `~/.mcporter/mcporter.json` |

**Environment variable** (quickest):
```bash
# For EVM chains (BSC, Ethereum, Base, etc.)
export EVM_PRIVATE_KEY=your_private_key_hex

# For TRON
export TRON_PRIVATE_KEY=your_private_key_hex
```

**Config file** (persistent):
```json
// x402-config.json
{
  "evm_private_key": "your_evm_key",
  "tron_private_key": "your_tron_key",
  "tron_grid_api_key": "your_trongrid_key"
}
```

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
