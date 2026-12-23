# GenLayer Clarke validator operations skill

1. Confirm Clarke using AddressManager and the protocol manifest, not chain ID alone. Start from the [reviewed install guide](install-guide.md) and use only a verified Clarke release.
2. Keep RPC and ops private. Separate beneficiary, vesting contract, ValidatorWallet, and operator. Verify on-chain roles before joining, and keep a single signer. Do not move or expose the operator key to link Portal.
3. Verify sync, effective stake and actual consensus participation independently. Before changing runtime settings, capture health and a reversible backup; recover WebDriver separately from the validator when possible and preserve its network guard.
4. Diagnose GenVM LLM and web execution independently. For a provider HTTP 402, verify entitlement with the issuer using UTC time and redacted status, not the API key. Verify through GenVM before declaring recovery.
5. Use the release-default Alloy scrape and preserve native metric identity. Verify both metrics and logs at the receiving end as described in [Monitoring](monitoring.md). If Portal linkage lags, escalate the existing validator; do not re-register.
