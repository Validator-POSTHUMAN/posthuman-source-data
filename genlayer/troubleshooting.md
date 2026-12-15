# Clarke troubleshooting

- **HTTP works, WebSocket fails:** verify the Conduit credential and authenticated WebSocket upgrade.
- **Wrong deployment:** compare the AddressManager and manifest; chain ID 4221 is shared.
- **GenVM degraded:** verify inference inside the node and test WebDriver rendering separately.
- **Pending stake:** keep the synced node running and check the activation epoch and priming; do not re-register or restart solely because stake is pending.
- **Portal linkage missing:** verify the beneficiary is linked, then ask Deckard about the vesting-owned validator.
