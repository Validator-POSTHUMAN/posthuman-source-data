# GenLayer Clarke monitoring

Keep the ops endpoint and Alloy UI on loopback or an isolated monitoring network. These examples use the default local ops port; adapt to the actual binding.

1. Check node health and sync separately from operator funds, stake activation, priming and actual consensus participation. A successful scrape is not evidence that the validator is signing.
2. Check GenVM inference and web execution independently. A passing WebDriver render probe does not prove a successful GenVM web request. Recover the browser separately where possible and keep its scoped network guard active. Recheck both probes after recovery.
3. For centrally managed monitoring, follow the [GenLayer monitoring guide](https://docs.genlayer.com/validators/monitoring). Obtain the Prometheus remote-write URL and username, Loki push URL and username, and the scoped credential from the network team. Load credentials from a protected file or secret store. Use a single token for both passwords only when the issuer confirms that scope. Do not copy the validator's operator key or publish Alloy's UI.
4. Preserve the release's default Alloy `prometheus.scrape "genlayer_node"` component and its pass-through relabeling. Adapt the scrape target to your local port without rewriting native `network` and `node` labels or guessing a `job` override. The `genlayer_node_info` series should have `network="clarke"` and `node` equal to the **ValidatorWallet** address, not the operator or beneficiary.
5. Check fresh successful remote writes and Loki sends, then have the monitoring owner verify both streams for the exact validator. HTTP success and Alloy counters alone do not prove the backend matched the series. Use the timestamp, metric name and public validator address for escalation.

See [One-liners](one-liner.md) and [Troubleshooting](troubleshooting.md).
