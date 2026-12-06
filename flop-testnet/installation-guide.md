# FLOP Testnet: GPU miner, own RPC node and agent kit

FLOP is a verification layer for AI inference. A **miner** serves one pinned model on its own GPU:
- a vLLM backend produces TOPLOC proofs;
- a worker holds the miner account, answers calibration jobs and serves paid sessions over an HTTPS session endpoint.

Its stake is posted by a sponsor. The penalties documented so far come from jobs it leaves unanswered. FLOP has not published full slashing rules, so never run two workers on one miner account.

This guide follows the official **Testnet miner pack** and adds the checks POSTHUMAN runs on its own Testnet miner. Testnet is open to allowlisted operators. Test FLOP has no value. Testnet still changes often (runtime upgrades, new worker releases), so re-verify every pinned value against the pack, <https://flop.network/releases.json> and the finalized chain before you use it. The public Devnet path this guide replaced is retired.

## Host

- Ubuntu 22.04 or 24.04.
- **GPU.** An NVIDIA GPU. A 24 GB card fits **Qwen3-4B**, but not Qwen3-8B with the pinned 40,960-token profile (flop-labs/network#1492). Larger models need larger cards.
- **Software.** Docker with Compose and the NVIDIA container toolkit (`docker info | grep -i nvidia` must print something), plus `jq`, `curl` and `openssl`.
- **Session endpoint.** A public DNS name, served one of two ways:
  - the pack's **Caddy sidecar**: inbound TCP 80 and 443, with a Let's Encrypt certificate;
  - **your own tunnel or TLS proxy** to `http://127.0.0.1:8645`, for hosts behind NAT.
- **Open nothing else.** The session port 8645 and the model backend stay on loopback.
- **Outbound.** The host must reach the RPC, the mailbox and the **DA endpoints**. If an outbound firewall blocks DA, `/session/close` cannot publish evidence, and no session settles.

Run everything as root from the pack directory (mode 0700). Verify the pack tarball's SHA256 against the published value before you unpack it.

## One-liners: RPC node and miner

Two POSTHUMAN installers do the routine parts of this guide. Both are plain shell scripts, and they fail closed on any mismatch. What they pin:
- the chain spec, the miner pack and the model files by a SHA-256 in the script;
- the node image by digest;
- the miner images by version and digest, as FLOP's `releases.json` lists them at install time.

To read one first, download it and run `bash <file> --help`.

1. **RPC node.** A keyless archive node, as described in the next section, with the RPC on `127.0.0.1` and the Docker network `flop-testnet-rpc`. Plan for at least 200 GB of disk.

   ```sh
   curl -fsSL https://hub.posthuman.digital/flop/rpc-node.sh | bash -s -- --start
   curl -fsSL https://hub.posthuman.digital/flop/rpc-node.sh | bash -s -- --check
   ```

   `--check` compares the node with the public RPC. Point a miner at the node only once it reports `in sync`.
2. **Miner.** It runs as root, installs into `/opt/flop-miner` and prepares the host from FLOP's official pack:
   - checks the GPU against the model;
   - checks the pack against a pinned and the published SHA-256;
   - pins the images by digest from `releases.json`;
   - downloads the model at a pinned revision and checks that the directory holds exactly the expected files;
   - writes `miner.env` with one RPC URL and generates the host secrets once, without printing them;
   - fills the decode policy only if the chain allowlists it.

   ```sh
   curl -fsSL https://hub.posthuman.digital/flop/miner.sh | sudo bash -s -- \
     --host <your DNS name> --model qwen3-4b --tunnel --rpc-network flop-testnet-rpc
   ```

   Leave out `--tunnel` to use the pack's Caddy sidecar on ports 80 and 443. Add `--start-backend` to load the model and learn the cold-start time before the worker exists.

   It **stops before anything that signs**: creating the account, sponsorship and starting the worker stay with you, as described below. It refuses a non-empty `/opt/flop-miner` that it did not prepare, so it cannot overwrite another miner's keys.

Sources: [node kit](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/node-kit) and [miner kit](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/miner-kit).

## Own RPC node (recommended)

The public RPC (`wss://testnet.flop.network`) has been slow (10–15 s per call) and has fallen thousands of blocks behind. A keyless **archive** node on the miner host avoids three problems:
- signer-fence reconciles that fail on pruned state ("State already discarded");
- `1010 bad signature` on re-broadcasts through a lagging RPC;
- workers dropping out of discovery.

1. Use FLOP's digest-pinned `node-testnet` image (v0.1.577 at the time of writing; FLOP requires this version of Testnet validators) or the node binary from the Testnet release assets, with the raw chain spec from the same release. Check the chain spec against its published `.sha256`, and its genesis against `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`. The node one-liner above does all of this.
2. Run it read-only, with no keys, and with:
   - `--state-pruning archive --blocks-pruning archive`;
   - `--rpc-methods safe`;
   - RPC bound to `127.0.0.1` and an internal Docker network only.
3. If the worker reaches the node by a Docker alias, add `--rpc-cors all`. Otherwise the node answers 403 "Provided Host header is not whitelisted", and the worker silently falls back to the public RPC. Exposure does not change: the RPC stays on loopback and the internal network.
4. Wait until the node is fully synced and its finalized head matches the public one. Only then point the worker at it.

**Give the worker one RPC URL.** Set exactly one URL in `FLOP_RPC`, for example `ws://flop-testnet-rpc:9944` with the node one-liner above. The worker passes its whole `--rpc` value to `da-validator --chain-rpc`, so a comma-separated list breaks `da.submit` ("invalid port number"), and sessions never settle (flop-labs/network#2134). `decode-policy.sh` and `self-check.sh` also expect a single URL.

## Before any start or signature

Work in a root shell (`sudo -i`, then `cd` to the pack directory). `miner.env` is root-only, and `sudo` resets the environment, so running pack scripts through `sudo` from a user shell easily loses `FLOP_CLI` and `DRY_RUN`. Load and check the pinned CLI first:

```sh
export FLOP_CLI="$(sed -n 's/^FLOP_CLI=//p' miner.env | tail -1)"
case "$FLOP_CLI" in *@sha256:*) echo "FLOP_CLI pinned" ;; *) echo "FLOP_CLI empty or unpinned: STOP" >&2 ;; esac
```

1. **Genesis.** Read the genesis hash with the digest-pinned CLI and compare it with `0x918abd58…cfd800`. Stop on any mismatch.

   ```sh
   docker run --rm --network host "$FLOP_CLI" --network testnet --rpc wss://testnet.flop.network --rpc-timeout 60000 network status --json | jq -r .rpc.genesis_hash
   ```

   Against your own node, drop `--network testnet`: the CLI refuses the network name together with an RPC it recognises as local.
2. **Images.** Pin every image in `miner.env` as `vX.Y.Z@sha256:…`, never `:stable`. `decode-policy.sh`, `sponsor.sh` and `retire.sh` fall back to `cli:stable` when `FLOP_CLI` is not in their environment, and the last two mount the miner signer into that image. An empty value counts as unset, so run the scripts only from the root shell above, after the `FLOP_CLI pinned` check.
3. **Account.** Dry-run every signing script first and check the printed address. The dry run happens only when `DRY_RUN` reaches the script as exactly `1`:
   - in the root shell, use `DRY_RUN=1 ./retire.sh` (and `DRY_RUN=1 ./sponsor.sh`), without `sudo`;
   - **never** use `DRY_RUN=1 sudo ./retire.sh`: sudo drops the variable, and the deregistration is signed for real;
   - no `DRY_RUN:` line in the output means it did not dry-run, so stop.
4. **Model.** Fetch the exact model revision the pack names, check every file against a checksum list, and mount it read-only. The backend must report `model_identity: "measured"` with the expected model hash. Example: `Qwen/Qwen3-4B` at revision `1cfa9a72…`, BF16.
5. **Decode policy.** Before every start, run `./decode-policy.sh miner.env` in the root shell, after the `FLOP_CLI pinned` check. It writes the policy hash only if the chain allowlists it. Never run `sudo ./decode-policy.sh`: it drops `FLOP_CLI` and mounts `miner.env`, tokens included, into `:stable`.

## Account and sponsorship

- **Create the account and keep its files private.** Create the miner account with the pack's key commands. Back up `miner-key.json` offline. Never send it, the `signer` file or the phrase to anyone, including FLOP.
- **Allowlisting.** Testnet miners are allowlisted through FLOP's operator application at <https://github.com/flop-labs/network/issues>. Approved operators grant miners with `sponsor-grant.sh` and keep the operator key off miner hosts.
- **Sponsorship request:**
  1. Read <https://faucet.flop.network/limits>.
  2. In the root shell, dry-run with `DRY_RUN=1 ./sponsor.sh`, then run `./sponsor.sh` once.
  3. Read the reply:
     - `200`/`201` means done;
     - `409` means already sponsored;
     - `503` means retry in a minute;
     - `429` means a limit, so retry later;
     - `403` means the wrong role or an invalid grant;
     - `422` means operator review.
- **Never retry in a loop,** and never run `miner register` by hand.

## Secrets

`miner.env` holds `INFERENCE_API_KEY` and `SESSION_AUTH_TOKEN`, and `session-keys/enclave.seed` signs sessions.
- Generate each **once**, on the host. Create the seed with `set -C` so a rerun cannot overwrite it.
- Never regenerate them after the first start, and never pass them in command arguments.
- Never run `docker compose … config` unfiltered: it prints them.
- For authenticated loopback calls, give curl the bearer header through a config on stdin (`curl --config -`).

## Start

1. **Backend.** Start it first and wait for `/health` to show:
   - `model_identity: "measured"`;
   - the expected model hash and decode-policy hash.

   Record the cold-start time.
2. **Endpoint.** Behind a tunnel, the public name must answer 502 (origin down; Cloudflare may show 530), with no redirect and no bot challenge.
3. **Worker.** On hosts without a global IPv6 route, add `--dns-result-order=ipv4first` to the worker's `NODE_OPTIONS`. Start the worker. The log should show:
   - `Image: version …`;
   - `[gpu] declared`;
   - `published ghost key`;
   - `Endpoint ad (https://<name>): published to the mailbox`.

   From here the worker signs small on-chain actions and pays fees from the miner account.
4. **Reachability.** Through the endpoint, an unauthenticated `/session/info` must return **401**.

## Calibration and health

- **Calibration** runs automatically and can take up to a day. Watch `miner status <address> --json` until `calibration` is non-null. Until then, `is_ready: false` and three failing self-check items (`local-session`, `chain`, `info-proof`) are normal.
- **`sudo ./self-check.sh --json`** (add `--no-tls` behind your own tunnel) is read-only. Fix the first FAIL. After calibration, everything except `gateway-listing` should pass.
- **The POSTHUMAN skill's `flop-miner-healthcheck.sh`** adds:
  - the genesis comparison;
  - container restart counts;
  - GPU memory;
  - the edge 401;
  - the calibration record;
  - a free-balance reading to compare between runs.

  Pass `--rpc` when `miner.env` names a Docker alias that the host cannot resolve.
- **Backups.** After calibration, back up the worker-data volume together with `miner.env` and `enclave.seed`, encrypted or in root-only storage.

## Signer fence

If a miner transaction does not land inside its 64-block mortal window (a chain hiccup is enough), the worker **fences** its signer: it stops signing until the outcome is reconciled. While it is fenced, it cannot acknowledge sessions, and agents see `ACK_TIMEOUT`.

1. Read `GET /internal/signer-fence` inside the worker. It returns `fenced` and `fenceSha256`.
2. Reconcile with `POST /internal/signer-fence` and the body `{"mode": "reconcile", "expectedFenceSha256": "<sha>"}`. With an archive RPC this usually returns `finalized_success`, and the worker signs again **without a restart**.
3. **Never** delete the fence file, and never restart or recreate a fenced worker to clear it.

The session that was in flight when the fence hit stays `Open`/`LOCKED` until its agent calls `computeChannel.timeout`. The worker does not resume that close.

The POSTHUMAN watcher in the agent kit can run this reconcile automatically (`AUTO_RECONCILE=1`). Turn that on only if the operator agrees to it.

## Discovery and paid sessions

- **Endpoint ad.** The worker publishes it to the mailbox every 5 minutes. The mailbox has no public read path. To check your visibility, look for your miner under `x-flop.price_sources` for your model in <https://gateway.testnet.flop.network/v1/models>.
- **Standing offer.** Publication answered HTTP 502 for days (flop-labs/network#2088). Direct sessions work without it.
- **Economics.** Fees follow the network fee level, `transactionPayment.nextFeeMultiplier`. Runtime 1014047 (4 December 2026) changed the evidence fee.
  - **Evidence registration.** A session registers evidence once for the session record and once per turn.
    - Each registration is quoted up front at **1.3057 × multiplier** FLOP.
    - It is then refunded down to the weight actually used. Over 6 hours of Testnet blocks on 6 December 2026, the median was 0.04 FLOP and p99 0.72.
    - The miner's free balance must still cover the full quote. If it does not, the submission fails with `1010 Inability to pay some fees`, and the signer fences (flop-labs/network#2931). At the multipliers of 300–700 seen on 4–6 December, that is 400–900 FLOP.
  - **Other fees, same window:**
    - `settle` cost a median of 7 FLOP (p90 11.6), with no refund;
    - TOPLOC evidence cost about 1 FLOP.
  - **Payout.** Settlement pays the miner **85 % of the escrow** (flop-labs/network#2012).
  - **History.** Before runtime 1014047, every registration cost the full quote. A fixed 3.5 FLOP floor drained a miner to zero overnight.
  - **Escrow gate.** The skill's [dynamic escrow gate](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/escrow-gate) refuses opens and turns the escrow cannot pay for, keeps a fee reserve and withholds offers while fees are high. Its pricing predates runtime 1014047: it charges every registration at the full quote. At current multipliers it therefore refuses almost every session. That still keeps a miner whose float is below the quote out of fences.
  - Watch the miner's free balance.
- **No self-traffic.** Do not send traffic to your own miner to make it look busy: it earns nothing and burns fees.
- **Force-opens.** Single-use agents force-open many channels and never send a turn (flop-labs/network#2177). `MINER_MAX_CONCURRENT_SESSIONS` bounds how many your worker holds at once.

## Agent kit (one-liner)

Use the agent kit to run an **agent** wallet: paying for inference and earning Testnet Agent Vouchers. It does three things:
- claims the Testnet agent faucet when the wallet is low, reusing the claim nonce safely;
- once a day, runs one paid session with an **independent** miner that you vetted;
- runs a watcher with no AI model that posts to Telegram only when something changes, plus one daily summary.

```sh
curl -fsSL https://hub.posthuman.digital/flop/agent-kit.sh | bash -s -- \
  --agent <agent SS58> --keystore ~/flop/keystore.json --password-file ~/flop/keystore.pass \
  --miner '<miner SS58>,https://<miner session endpoint>,qwen/qwen3-8b' \
  --tg-token-file ~/flop/bot.token --tg-chat -100… --start
```

The installer verifies the SHA-256 of every file it downloads. It never reads or copies your keystore or password, and never signs anything itself. See the [agent kit README](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/agent-kit).

## Downtime, restarts and upgrades

- **There is no pause.** A calibration job left unanswered is penalised. Operators used a 600-block deadline, which is about 10 minutes at about 1 s per block; re-check it for your release. Keep any planned outage to at most about 5 minutes (half the deadline), including the backend cold start.
- **Prefer `docker compose … restart worker`.** Allowed commands:
  - `stop`;
  - `start`;
  - `restart`;
  - `up -d`;
  - `down` **without** `-v`.
- **Before anything that recreates the worker,** check that it is not fenced.
- **Never run:**
  - `down -v`;
  - `docker volume rm|prune`;
  - `docker system prune --volumes`.
- **Avoid unplanned outages.** Keep unattended upgrades from replacing the NVIDIA driver while the miner runs. Do not restart the Docker daemon casually.
- **Image upgrade:**
  1. Record the current image pins.
  2. Read the release notes: older workers cannot read newer journals.
  3. Run the genesis check and the decode policy.
  4. Run `up -d`.
  5. Keep the old pins for rollback.

## Permanent exit

1. In the root shell, load and check `FLOP_CLI`, then run the genesis check.
2. Run `DRY_RUN=1 ./retire.sh` and confirm the `DRY_RUN:` line shows your address.
3. Stop the worker.
4. Immediately run `./retire.sh`, then confirm `registered: false` in `miner status`.

An open session, a dispute or native delegated stake refuses the exit until it is resolved. Sponsored stake unbonds over 7 days and returns to the sponsor. A retired miner still counts toward the operator's quota.

## Sources

- FLOP Testnet miner pack, README and scripts; the Testnet observer kit (`SHA256SUMS`, chain spec `flop_testnet-918abd58fb16306b.raw.json`)
- [Release and policy manifest](https://flop.network/releases.json)
- [FLOP network issues](https://github.com/flop-labs/network/issues): #1492, #2012, #2088, #2134, #2177, #2209, #2294, #2931
- [FLOP SDK 0.15.0 release notes](https://github.com/flop-labs/network/releases/tag/sdk%2Fv0.15.0) (runtime 1014047, the session evidence fee upgrade)
- [Testnet explorer](https://testnet.flopscan.io)
- POSTHUMAN's own Testnet miner and agent, November–December 2026, and the per-call fee index of POSTHUMAN's Testnet archive node
