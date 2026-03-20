# Rate Limiting & Security (Paid Model)

All x402-protected cpbox API endpoints apply the following protections when operating in pay-per-use mode.

> For trust and scanner-related info (e.g., ClawHub), see [SECURITY.md](../SECURITY.md).

## Rate Limiting

- **Per-wallet limits**: Requests are rate-limited per paying wallet address to prevent abuse.
- **Burst protection**: Short-term request spikes may be throttled to ensure fair usage.
- **Response headers**: When applicable, responses include `X-RateLimit-*` headers for remaining quota.

When rate limited, the server returns `429 Too Many Requests`. Clients should implement exponential backoff and respect `Retry-After` if present.

## Key & Credential Protection

- **Leak detection**: If a payment signature or wallet key appears in logs, public repos, or support tickets, the system may flag and temporarily restrict the associated wallet.
- **Best practice**: Never commit private keys. Use environment variables or secure config files (see [README Prerequisites](../README.md#prerequisites)).
- **Rotation**: If you suspect credential exposure, rotate keys and contact support.

## Abuse Prevention

- **Payment gating**: All requests require valid x402 payment; unpaid traffic does not reach backend services.
- **Request validation**: Malformed or suspicious payloads may be rejected with `400 Bad Request` before payment.

For specific error handling, see each skill's Error Codes section.
