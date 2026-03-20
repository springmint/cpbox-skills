# Sandbox & Test Environment

Currently, all documented examples and URLs point to the **production** API:

- **API**: `https://www.cpbox.io`
- **Facilitator**: `https://www.cppay.finance`

## Testing Without Production Costs

1. **Minimal requests**: Use low-volume parameters (`count=1`, single-address batch) to minimize cost during development.
2. **Low-cost skills**: `spellcheck` and `suggest` typically have lower per-call costs; useful for validating x402 flow.
3. **Pay-per-use**: Each call is billed; there is no separate sandbox that returns free mock data.

## Future Sandbox

A dedicated sandbox or mock endpoint may be added in the future for integration testing. Until then, developers are encouraged to:

- Start with the smallest viable requests.
- Verify wallet and payment flow using `npx @springmint/x402-payment --check`.
- Use a testnet wallet (e.g., Sepolia) if the facilitator supports it for lower-cost testing.

Check the [README](../README.md) and release notes for updates on sandbox availability.
