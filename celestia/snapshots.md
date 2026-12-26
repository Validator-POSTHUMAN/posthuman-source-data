# Celestia Mainnet Snapshot

Pruned POSTHUMAN consensus snapshot for `celestia` (`celestia-appd`, PebbleDB). The LZ4 archive supports resumed downloads and is normally refreshed twice daily.

- [Download snapshot](https://snapshots-celestia-mainnet.posthuman.digital/snapshot-latest.tar.lz4)
- [Live height, timestamp and size](https://snapshots-celestia-mainnet.posthuman.digital/snapshot.json) · [SHA-256](https://snapshots-celestia-mainnet.posthuman.digital/SHA256SUMS)
- [Genesis](https://snapshots-celestia-mainnet.posthuman.digital/genesis.json) · [Addrbook](https://snapshots-celestia-mainnet.posthuman.digital/addrbook.json)

Check freshness and verify the full archive against the published SHA-256 before stopping the node. Use PebbleDB for both CometBFT and the app. This archive is not for bridge, full or light DA node stores.

**Validators:** Never restore the archive’s `data/priv_validator_state.json`. Preserve the existing consensus key and latest signer state, and fence the signer before restoring.
