# Celestia Testnet Snapshot (Mocha-5)

**Network:** Mocha-5 (`mocha-5`)
**DB backend:** PebbleDB
**Provider:** ITRocket (external)

**Checked 2026-12-23 UTC:** ITRocket published archive height `3798452`
for Mocha-5, with binary `11.0.3-mocha` (protocol app `11`), at about
19:37 UTC. The complete `646399351`-byte download matched the published
SHA-256, passed `lz4 -t`, and had 203 regular file/directory entries under
`data/`. It contains `data/priv_validator_state.json`; never restore that
entry onto a signer. No end-to-end restore was performed. Re-read metadata
before each use: the exact filename changes each cycle. This is not a
POSTHUMAN-operated snapshot.

## Current source

- Index: https://server-6.itrocket.net/testnet/celestia/
- Metadata: https://server-6.itrocket.net/testnet/celestia/.current_state.json
- Live RPC: https://celestia-testnet-rpc.itrocket.net

> POSTHUMAN does not currently publish a Mocha-5 snapshot. The older
> `snapshots.posthuman.digital/celestia-testnet` bundle is for retired
> `mocha-4` and is incompatible with Mocha-5. The similarly named
> `snapshots-celestia-testnet.posthuman.digital` hostname did not resolve
> in this audit; do not use either legacy address as a Mocha-5 source.

Before downloading, verify that the live RPC reports `mocha-5`, is not
catching up, and is ahead of the height in `.current_state.json`. Download the
exact `snapshot_name` listed in that metadata file, then validate the complete
archive against the published SHA-256 and with `lz4 -t` before stopping a node.

For validator recovery, preserve the local consensus key and the newest
`priv_validator_state.json`. Never restore signer state from a snapshot.
