# GenLayer Clarke — read-only one-liners

Run on the node host. These use the default loopback ops port, 9153.

**Check network, version and health conditions**
```bash
curl -fsS --max-time 20 http://127.0.0.1:9153/health | jq '{network,node_version,status,conditions:(.conditions|map_values({state,last_ok}))}'
```

**Check the validator identity exported to Prometheus**
```bash
curl -fsS --max-time 15 http://127.0.0.1:9153/metrics | grep '^genlayer_node_info{'
```

Confirm `network="clarke"` and that `node` matches the ValidatorWallet. This does not verify remote ingestion; see [Monitoring](monitoring.md).
