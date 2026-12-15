# Clarke checks

Use the local ops port configured for your node; the upstream default is 9153.

```sh
genlayernode version
curl -fsS http://127.0.0.1:9153/health
curl -fsS http://127.0.0.1:9153/metrics
```

Use [Clarke's explorer](https://scan.testnet-chain.genlayer.com/) to verify registration and inspect transactions. For vesting-owned validators, follow the official vesting CLI flow rather than the direct-stake commands.
