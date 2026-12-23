# Clarke troubleshooting

- **HTTP works, WebSocket fails:** verify the Conduit credential and authenticated WebSocket upgrade.
- **Wrong deployment:** compare the AddressManager and manifest; chain ID 4221 is shared.
- **GenVM degraded:** verify inference inside the node and test WebDriver rendering separately.
- **Pending stake:** keep the synced node running and check the activation epoch and priming; do not re-register or restart solely because stake is pending.
- **Portal linkage missing:** for a vesting-owned validator, verify that the operator wallet is linked in Portal → Manage wallets → Add wallet. If the node is still missing after Portal sync, ask Deckard about the existing validator; do not re-register.

## Clarke: monitoring or GenVM incidents

- **Logs visible but validator metrics missing:** confirm `genlayer_node_info`, native `network="clarke"` and `node` matching the ValidatorWallet. Use the release's default scrape block and verify the identity at the receiver; successful batches alone are insufficient.
- **WebDriver failing but sync healthy:** inspect the browser and its scoped network guard. Recover only the browser when possible. Confirm a render and a separate successful GenVM web probe before closing.
- **Pearl returns HTTP 402:** ask the provider to verify per-key credits or Clarke fair-use entitlement. Include UTC time, model ID and redacted HTTP status. Never include API keys, and do not treat an inference error as a reason to reset node state.
