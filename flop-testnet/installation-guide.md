# FLOP Testnet installation guide

Setting up a validator? Follow the [Testnet validator guide](#testnet-validator) below.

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

For the miner, run everything as root from the pack directory (mode 0700). Verify the pack tarball's SHA256 against the published value before you unpack it.

## One-liners

Already running a node? Use the [upgrade one-liners](#upgrade-an-existing-node).

These POSTHUMAN installers cover the validator, RPC node, miner, agent and Home Assistant monitoring. They are plain shell scripts, and they fail closed on any mismatch. To read one first, download it and run `bash <file> --help`.

### Validator

Use a dedicated Linux amd64 validator host with Docker 28+, Compose, Node.js 24+, npm, Python 3, curl, jq and flock. Run these commands as the service user with Docker access. For host sizing, ports and the application form, see [Testnet validator](#testnet-validator).

**Before seat confirmation.** Set your advertised public IPv4 in this shell. Start the keyless observer. The installer verifies the official bundle and chain spec, keeps the bundle in `~/flop-testnet-validator` and binds RPC to loopback.

```sh
read -rp 'Validator public IPv4: ' PUBLIC_IPV4
curl -fsSL https://hub.posthuman.digital/flop/validator.sh | bash -s -- --observer "$PUBLIC_IPV4"
```

Once synced, print a receipt comparing the local and public finalized block at a common height. Restart the observer once with its existing volume, then repeat the receipt command when it has peers and the finalized height has advanced. Record both receipts and check TCP 30333 from outside.

```sh
curl -fsSL https://hub.posthuman.digital/flop/validator.sh | bash -s -- --check
docker restart flop-testnet-observer
```

**After FLOP confirms your seat in the application.** If you completed the host check manually on this host, prepare the verified bundle once with the following command. The observer installer already does this. For a join already in progress, continue in its original directory.

```sh
curl -fsSL https://hub.posthuman.digital/flop/validator.sh | bash -s -- --prepare
```

For a fresh seat, install the pinned CLI, enable the user service after logout, then stop the host-check observer to release port 30333. Run each line after the previous one succeeds.

```sh
npm install --prefix "$HOME/.local/share/flop-cli/0.12.1" @flop-labs/cli@0.12.1
sudo loginctl enable-linger "$(id -un)"
docker stop flop-testnet-observer
```

Enter your own public IPv4 and numeric issue number. The join creates the local validator account and authorizes the service to sign registration and session keys after funding. Keep the bundle directory, keys and volumes for the lifetime of this validator.

```sh
read -rp 'Validator public IPv4: ' PUBLIC_IPV4 && read -rp 'FLOP application issue number: ' ISSUE
PATH="$HOME/.local/share/flop-cli/0.12.1/node_modules/.bin:$PATH" flop validator join --network testnet --bundle "$HOME/flop-testnet-validator" --public-ip "${PUBLIC_IPV4:?}" --application "flop-labs/network#${ISSUE:?}" --background
```

Read the local receipt after the service starts. At `awaiting_funding`, follow [Request sponsorship](#request-sponsorship). At `ready_for_promotion`, follow [Confirm readiness for promotion](#confirm-readiness-for-promotion) for the external DA check and final activation evidence.

```sh
jq '{phase, failedStep, errorClass}' "$HOME/flop-testnet-validator/.join-status.json"
```

### RPC node

A keyless archive node, as described in the next section. Its RPC listens only on `127.0.0.1`, and it joins the Docker network `flop-testnet-rpc`. The script checks the chain spec against a SHA-256 pinned in the script and against the published one, and it pins the node image by digest. Plan for at least 200 GB of disk.

```sh
curl -fsSL https://hub.posthuman.digital/flop/rpc-node.sh | bash -s -- --start
curl -fsSL https://hub.posthuman.digital/flop/rpc-node.sh | bash -s -- --check
```

`--check` compares the node with the public RPC. Point a miner at the node only once it reports `in sync`. Source: [node kit](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/node-kit).

### Pruned RPC from a snapshot

Use this optional **keyless observer** to test a smaller database alongside an archive. It leaves the running miner, validator, keys and existing RPC settings untouched. Keep an archive available for older state and signer recovery. A pruned node cannot restore history discarded before the snapshot.

On Linux x86-64, use a non-root Docker user with Python 3.10+, curl, zstd and sha256sum. Mount the data SSD first. Choose a **new** directory under the mount and a free loopback port. The installer checks for 200 GiB plus the snapshot download on the data disk, 20 GiB on the system disk and 52 GiB of available RAM for this example. Keep checking disk space after startup.

Review the [installer source](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/blob/main/flop/node-kit/flop-pruned.py). The command verifies the installer before running it. Append `--plan` to check the host and snapshot without installing.

```bash
( set -e; f=$(mktemp); trap 'rm -f "$f"' EXIT; curl -fsSL https://hub.posthuman.digital/flop/flop-pruned.py -o "$f"; echo "7c970704147c0fad92d6078ff3654ffa7cbbc4f06e56185b0e306d0a334fdd6c  $f" | sha256sum -c -; python3 -I "$f" --dir /mnt/disk2/flop-snapshot-new --pruning 5000 --ram 40 --port 19949 )
```

The installer checks the [latest pruned snapshot](https://snapshots.flop.network/testnet/pruned/latest.json) against the public Testnet RPC, verifies each part and the chain spec, then starts the pinned v0.1.713 image with RocksDB and full sync. Both pruning limits are 5,000 finalized blocks. The window grows as new blocks finalize. In one test the node exhausted a 24 GiB limit during catch-up and reached the network head after a restart with 40 GiB. Memory and disk usage vary. **10,000 blocks is experimental** and requires an explicit `--ram 64` or higher. That memory limit has not been validated.

The initial check allows up to four hours and requires 25 more finalized blocks near the network head. For a longer check, compare finalized hashes for another 1,800 blocks and verify recent state reads before switching any client. If the check times out, the container and downloaded parts remain on disk. Repeat the same command with `--check` to check the running RPC. HTTP clients on the host should use `127.0.0.1:19949` with the header `Host: localhost:9944`. The container has automatic restarts disabled.

```bash
docker logs --tail 30 flop-snapshot-19949
docker stop -t 100 flop-snapshot-19949
docker start flop-snapshot-19949
```

### Miner

The miner script runs as root, installs into `/opt/flop-miner` and prepares the host from FLOP's official pack. It:
- checks the GPU against the model;
- checks the pack against a pinned and the published SHA-256;
- pins the images by version and digest, as FLOP's `releases.json` lists them at install time;
- downloads the model at a pinned revision and checks that the directory holds exactly the expected files, each with a pinned SHA-256;
- writes `miner.env` with one RPC URL, and generates the host secrets once without printing them;
- fills the decode policy only if the chain allowlists it.

```sh
curl -fsSL https://hub.posthuman.digital/flop/miner.sh | sudo bash -s -- \
  --host <your DNS name> --model qwen3-4b --tunnel --rpc-network flop-testnet-rpc --posthuman-profile
```

- Leave out `--tunnel` to use the pack's Caddy sidecar on ports 80 and 443.
- Add `--start-backend` to load the model and learn the cold-start time before the worker exists.

It **stops before anything that signs**. Creating the account, sponsorship and starting the worker stay with you, as described below. It refuses a non-empty `/opt/flop-miner` that it did not prepare, so it cannot overwrite another miner's keys. Source: [miner kit](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/miner-kit).

### POSTHUMAN worker profile and price modes

The command above opts in to settings tested on a Qwen3-4B worker v0.1.712, in price mode **profit**. Pick another
mode with `--mode aggressive|cautious|profit|greedy` (it implies the profile). Omit both to keep the pack defaults.
Check support in your worker build, especially custom forks.

| Worker setting | profit (default) | Effect |
| --- | --- | --- |
| `SESSION_OFFER_MIN_ESCROW_FLOP` | `8.5` | Minimum escrow in test FLOP signed into offers |
| `SESSION_OFFER_BASE_MINER_FEES_FLOP` | `0` | Turns off the worker's own fee floor (see below) |
| `MINER_MAX_CONCURRENT_SESSIONS` | `32` | Session slots; the worker sets its capacity rate to `cap / slots` |
| `SESSION_OFFER_MAX_FEE_MULTIPLIER` | `100` | Maximum fee multiplier for publishing offers, in multiples of the base fee |
| `SESSION_DA_TIMEOUT_MS` | `600000` | 600 seconds, the worker's maximum, for DA operations (flop-labs/network#3949) |

| Mode | Min escrow | Worker fee floor | Slots | Gate subsidy per session | For |
| --- | --- | --- | --- | --- | --- |
| aggressive | 0.1 | off | 32 | 7.5 FLOP | volume; cheap sessions lose fees, large ones pay for them |
| cautious | 5 | off | 32 | 3 FLOP | about break-even at real fees |
| profit | 8.5 | off | 32 | 0 | every session pays its own fees by the gate's estimate |
| greedy | 10 | on | 16 | 0 | fewer, dearer sessions |

- **The worker's own fee floor.** Worker 0.1.712 signs `max(SESSION_OFFER_MIN_ESCROW_FLOP, ceil(SESSION_OFFER_BASE_MINER_FEES_FLOP × multiplier) × SESSION_OFFER_FEE_COVERAGE_MULTIPLE)`. The defaults are 0.05 and 2, which is 10 FLOP at multiplier 100, whatever minimum you set. `SESSION_OFFER_BASE_MINER_FEES_FLOP=0` turns it off.
- **Slots.** When every slot holds an offer or a session, the worker skips new offers; `standing offer diagnostics` counts them as `capacityBlocked`. On 19 Dec 2026 the Testnet miners with the most settled sessions ran 32 slots (one ran 48).
- **What the leaders accept.** In the same sample they accepted escrows from 0.11 to 50 FLOP (median 0.8–5 FLOP, a third at 20 FLOP or more).
- **Run the escrow gate in the same mode.** The kit does not install a gate. The [escrow gate](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/escrow-gate) caps turns per escrow and keeps a fee reserve. Without it, a cheap channel with `sla.maxTurns` 1024 can cost the miner a registration fee per turn. Do not run aggressive or cautious without the gate.
- **Switching later.** `miner-mode.sh` (one self-contained file) switches the worker and the gate together:
  ```sh
  curl -fsSL https://hub.posthuman.digital/flop/miner-mode.sh -o miner-mode.sh
  bash miner-mode.sh --print-mode aggressive        # read the profile first
  sudo bash miner-mode.sh aggressive --gate-state /path/to/escrow-gate/state
  ```
  It writes the four worker keys only into `services.worker.environment` of your override (the last compose file; the FLOP pack files stay untouched) and stops if any other service would change, so gpu-inventory never runs again. It needs the escrow gate with price-file support for every mode, and refuses aggressive and cautious without a gate. It waits for a quiet moment (90 s without session activity and an unfenced signer; after 10 min it turns on the gate's drain switch), recreates only the worker, and restores the override and the gate file if anything fails before that. Raising prices moves the gate `SESSION_OFFER_MAX_DURATION_SECONDS` + 5 min after the worker (systemd timer), so channels opened on cheap offers already signed are not refused; a later run cancels a pending timer. A new slot count costs one capacity-rate transaction. The mode floors assume the gate's `GATE_MARGIN` 1.25, its default.
- A longer DA timeout can hold a slot longer. It does not extend the channel deadline or resolve HTTP 429.

**Existing miners.** Image upgrades preserve custom settings. Do not rerun the new-host installer on a working miner. Preview the exact override without root access or host changes:

```sh
curl -fsSL https://hub.posthuman.digital/flop/miner.sh | bash -s -- --print-profile [--mode aggressive]
```

1. Compare the five keys with your current worker, or use `miner-mode.sh`, which does steps 1–3. Back up the active override and any gate configuration. Pause new admissions and check outstanding offers, channels, reservations, pending settlements and signer readiness. Wait for a quiet maintenance window.
2. Merge the keys into the existing worker environment, keeping network, ports and DNS settings. Align any separate gate floor using its own deployment tooling. Never replace the whole override with the preview.
3. For kit installations with the local override already included in `compose.sh`, run the following from the miner directory in a root shell. Check that all values appear before recreating the worker. For other installations use the original Compose project and file list with the override included last.

```sh
./compose.sh config --format json | jq '.services.worker.environment | {SESSION_OFFER_MIN_ESCROW_FLOP, SESSION_OFFER_BASE_MINER_FEES_FLOP, MINER_MAX_CONCURRENT_SESSIONS, SESSION_OFFER_MAX_FEE_MULTIPLIER, SESSION_DA_TIMEOUT_MS}'
```

```sh
./compose.sh up -d --no-deps --pull never worker
```

4. Check signer readiness, RPC freshness, the gate floor and signed endpoint readiness before resuming. Verify offer visibility in Mailbox. Track changes in `feeBlocked`, `capacityBlocked`, DA timeouts, fees and finalized `Settled.aggregate_gn` per hour. Capacity refusals call for a review of slot usage.
5. To roll back, pause admissions, drain again, restore both configurations and recreate only the affected services with their previous images. Verify readiness before resuming. Keep data volumes and keys intact.

### Agent kit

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

### Home Assistant

Use the ha-kit to watch the miner in [Home Assistant](https://www.home-assistant.io/) (HA). It is read-only: it never signs, restarts or reconfigures the miner, and it publishes no keys, tokens, IPs or log text. It shows:
- whether the miner is serving, and the signer-fence and calibration state;
- sessions, acked turns, settles and errors;
- the miner balance and its 24-hour change;
- the node height and peers, and the GPU temperature, power and load.

Run it on the miner host as a user with Docker access, without sudo. The first command only shows what it found.

```sh
curl -fsSL https://hub.posthuman.digital/flop/ha-status.sh | bash -s -- --check
curl -fsSL https://hub.posthuman.digital/flop/ha-status.sh | bash
```

The defaults fit the miner and RPC node one-liners above: Compose project `flop-miner-01`, node RPC on `http://127.0.0.1:19944`, and HA in Docker on the network `homeassistant_default`. HA then reads `http://flop-status:9100/status`. If HA runs on another machine, add `--publish <LAN address>:9100 --no-ha-network`; if HA runs in Docker with `network_mode: host`, add `--publish 127.0.0.1:9100 --no-ha-network`. Without your own node, use `--rpc-url https://testnet.flop.network`. `--help` lists all options.

Then add the HA package with the sensors, binary sensors and three alerts ("no acked turn for about 45 minutes", "no fresh status", "signer fenced"):
1. Download it: `curl -fsSL https://hub.posthuman.digital/flop/ha-flop-miner.yaml -o flop_miner.yaml`.
2. Copy it into `config/packages/` of HA.
3. Check the configuration and restart HA.

To remove it, run `curl -fsSL https://hub.posthuman.digital/flop/ha-status.sh | bash -s -- --uninstall`. See the [ha-kit README](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/ha-kit).

### Worker patch for a congested Testnet

When Testnet blocks are full, worker v0.1.865 loses most sessions:
- its transactions expire in the pool, and the node answers `1010: bad signature` for dead mortal transactions;
- a fenced expired nonce blocks every transaction after it;
- a session with a blocked signer slot cannot settle, so it earns no Gn.

The POSTHUMAN worker patch is **unofficial** (FLOP has not reviewed it). It runs only on the digest-pinned v0.1.865 image. It:
- reuses the nonce of an expired fenced attempt (a port of the v0.1.898 allocator);
- sizes the mortal era to the finality lag (16 to 256 blocks);
- sends session evidence registrations as `utility.forceBatch` of up to 24;
- pays the market tip: the median registration tip of the last 8 blocks, with a cap per registration, per transaction and per hour.

A leaders offer (many turns at a low escrow, with the miner paying the fees) is optional and off by default.

On one Testnet miner (28 Dec 2026), 24 of 44 channels opened in 2.5 h settled with the patch, against 1 of 11 before it.

**Installed the patch before 31 Dec 2026? Reinstall it.** Runtime `1014062` made block space an auction: priority is now proportional to the tip. The first version of the patch bids about 0.038 FLOP under this runtime, and almost nothing gets included. A fixed tip also goes stale, because the market price moves within an hour. With the market tip, the same miner confirmed 113 of 114 batches in its first 2 h 15 min (31 Dec 2026), at 0.15 to 0.32 FLOP per registration, median 0.20. This is one miner over one short period.

Default limits are 0.5 FLOP per registration (`--tip-max`), 12 per transaction (`--tip-cap`) and 60 per hour (`--tip-hourly`). Our miner signed up to 98 FLOP of tips in one hour, so a busy miner needs a higher hourly limit (we use 150). Once the limit is spent, transactions are signed with tip 0 and currently do not get included: raise it if the log shows `hourly limit reached`.

The kit is several files, so get it at the reviewed commit and run the tests first:

```sh
git clone https://github.com/Validator-POSTHUMAN/AI-skills-for-networks.git && cd AI-skills-for-networks
git checkout 5ecd344ec0028b21edded717e2c16226877837d1 && cd flop/worker-patch
node test/t-patch.mjs && node test/t-tip.mjs
sudo bash apply.sh install --gate-state /path/to/escrow-gate/state   # kit install in /opt/flop-miner
sudo bash apply.sh status
```

What `apply.sh install` does:
1. Checks the rendered config before it changes anything.
2. Waits for an unfenced signer and 90 s without session activity.
3. Adds `docker-compose.worker-patch.yml` to `compose.sh` before your override.
4. Recreates only the worker, then checks the version, the bundle SHA-256 and the hook log lines.
5. Restores everything if a step fails.

Run it in `tmux` or under `systemd-run` with the absolute path, so a dropped SSH session cannot interrupt it.

To leave the patch:
1. Run `apply.sh install --batch off` with your other options unchanged.
2. Wait 6 h. The stock worker cannot retry a turn whose last attempt was a batch.
3. Run `apply.sh remove`.

`miner-mode.sh` keeps the patch. The kit also has `fence-watch.sh`, which reconciles every pending signer slot (see [Signer fence](#signer-fence)). Source: [worker patch README](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/5ecd344ec0028b21edded717e2c16226877837d1/flop/worker-patch).

## Own RPC node (recommended)

The public RPC (`wss://testnet.flop.network`) has been slow (10–15 s per call) and has fallen thousands of blocks behind. A keyless **archive** node on the miner host avoids three problems:
- signer-fence reconciles that fail on pruned state ("State already discarded");
- `1010 bad signature` on re-broadcasts through a lagging RPC;
- workers dropping out of discovery.

1. Use FLOP's digest-pinned `node-testnet` image (check the current pin in the FLOP release) or the node binary from the Testnet release assets, with the raw chain spec from the same release. Check the chain spec against its published `.sha256`, and its genesis against `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`. The node one-liner above does all of this.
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
On the miner host, the worker patch kit's `fence-watch.sh` does the same for every pending slot, every 3 minutes from a systemd user timer. It never signs, restarts the worker or deletes the fence file.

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
  - **Escrow gate.** The skill's [dynamic escrow gate](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/escrow-gate) refuses opens and turns the escrow cannot pay for, keeps a fee reserve and withholds offers while fees are high. It prices runtime 1014049's fees (a fixed part plus a part per multiplier unit) and holds the up-front evidence quote in reserve.
  - **Price modes.** `GATE_SUBSIDY_FLOP` sets how many FLOP per session you accept to lose to win volume; it switches off below `GATE_SUBSIDY_MIN_FREE`. The gate re-reads `state/price-mode.json` without a restart. See [POSTHUMAN worker profile and price modes](#posthuman-worker-profile-and-price-modes).
  - Watch the miner's free balance.
- **No self-traffic.** Do not send traffic to your own miner to make it look busy: it earns nothing and burns fees.
- **Force-opens.** Single-use agents force-open many channels and never send a turn (flop-labs/network#2177). `MINER_MAX_CONCURRENT_SESSIONS` bounds how many your worker holds at once.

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

## Testnet validator

This walkthrough covers one new Testnet seat through `ready_for_promotion`. POSTHUMAN used this workflow in [operator application #591](https://github.com/flop-labs/network/issues/591). Use your own approved host, public IPv4 and issue number.

### Apply and prepare the validator host

Open an [operator application](https://github.com/flop-labs/network/issues/new?template=operator-application.yml) and select **Testnet** and **validator candidate**. Keep one issue per team per network. Include your team name, requested seat count, provider and region, measured host capacity and current preparation stage.

- Use Linux amd64 on bare metal or a VM backed by a physical host dedicated to your team. Reserve at least **8 physical cores and 32 GB RAM** and provide **1.8 TB of usable local SSD/NVMe storage**. Record the link speed and a fixed public IPv4. FLOP asked POSTHUMAN to demonstrate a 1 Gbps link.
- Install Node.js 24+, Docker Engine 28+, Docker Compose, `flock`, `curl` and `jq`. Run the validator setup under one service user with Docker access. Check the actual data filesystem with `df -h`, along with `lscpu` and `free -g`.
- Make TCP **30333** reachable for P2P. After joining, make TCP **7001** reachable for filtered data availability (DA). Keep node RPC **9944**, metrics **9615** and raw DA **7000** private. Host public RPC services for every network on other machines.

See the [FLOP operator prep kit](https://docs.flop.network/testnet-validator-prep/) and the [host requirements in our application](https://github.com/flop-labs/network/issues/591#issuecomment-7364632774).

### Verify a keyless observer

On the proposed host, run the [official Testnet host check](https://docs.flop.network/testnet-validator-prep/#3-run-the-testnet-host-check). It provides the observer command and chain specification checksum. The documented observer image is `node-testnet:v0.1.673`. Compare the release digest and checksum before use. This step needs no validator keys or stake.

1. Confirm that local RPC sees peers, reports `isSyncing: false` and returns the Testnet genesis `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`.
2. Compare a finalized block hash at a common height with [FLOP public Testnet RPC](https://testnet.flop.network).
3. Restart the observer with its original volume. Confirm the same Peer ID and compare another hash at a higher finalized height.
4. Test TCP 30333 from outside the host. Post the image digest, genesis, both finalized height/hash pairs with UTC times, Peer ID, P2P multiaddress, and host and reachability evidence in your issue.

Wait for a maintainer to confirm the seat before running the signing setup. [Example host check](https://github.com/flop-labs/network/issues/591#issuecomment-7385588327)

### Join after seat confirmation

For a fresh join, FLOP's prep kit documents **bundle `0.5.0-testnet.5`** and the full npm CLI **`@flop-labs/cli` 0.11.1 or later**. Use the versions specified in your application if FLOP gives you a specific pin. Download the archive and its matching `.sha256` from the [Testnet release](https://github.com/flop-labs/network/releases/tag/testnet/v0.1.0-early.1). Check the archive with `sha256sum -c` before extracting, then run `sha256sum -c SHA256SUMS` inside the extracted bundle. Keep the verified bundle in a dedicated, stable, operator-owned directory.

The following example pins CLI 0.12.1. Run it as the service user.

```sh
cli_version=0.12.1
cli_dir="$HOME/.local/share/flop-cli/$cli_version"
npm install --prefix "$cli_dir" "@flop-labs/cli@$cli_version"
export PATH="$cli_dir/node_modules/.bin:$PATH"
flop --version
sudo loginctl enable-linger "$(id -un)"
```

Stop the host-check observer to free port 30333. Keep its volume until the new node has synced. Replace the quoted placeholders with your bundle directory, public IPv4 and application number.

```sh
docker stop flop-testnet-observer
flop validator join --network testnet \
  --bundle '/absolute/path/to/validator-public-testnet' \
  --public-ip '<PUBLIC_IPV4>' \
  --application 'flop-labs/network#<ISSUE_NUMBER>' \
  --background
```

The CLI creates the validator account locally and starts the node. Record the service name printed by the CLI for `journalctl --user -u <SERVICE_NAME>`. To resume an existing join, keep its original directory, account, volumes and journals. Use the new node's Peer ID in your application. [Official join procedure](https://docs.flop.network/testnet-validator-prep/#6-join-after-seat-confirmation)

### Request sponsorship

From the bundle directory, read the sanitized status receipt.

```sh
jq '{phase, failedStep, errorClass}' .join-status.json
```

At `awaiting_funding`, post the validator's SS58 address, its new Peer ID, the final P2P multiaddress and confirmation of reserved CPU and RAM in your issue. Keep an encrypted copy of `account.json`, `.env`, the available join request and journal, and the node identity key outside the host. Publish only the public receipt and public identifiers. [Example funding handoff](https://github.com/flop-labs/network/issues/591#issuecomment-7520605532)

Wait for **separate sponsorship approval** in the issue. Then use the bundle's `sponsor-request.mjs` command in `JOIN.md` from the original bundle directory. Run it with `DRY_RUN=1` first and check that it names your SS58 and `https://faucet.flop.network/sponsor/validator`. Run it once without `DRY_RUN` after verification. If FLOP refuses the request, send the status to FLOP for reconciliation before any retry. On the sponsored path, avoid self-funding and manual registration. [Example sponsorship approval and dry-run command](https://github.com/flop-labs/network/issues/591#issuecomment-7537293603)

### Confirm readiness for promotion

After funding finalizes, the join service registers the local session keys and checks the resulting state. At **`ready_for_promotion`**, check that the DA announcement is finalized on-chain and that filtered DA on TCP 7001 is reachable from outside. Post the sanitized status receipt and DA check in the same issue. Update your encrypted recovery copy with the session keystore, the latest join journal and backups of both persistent node and DA volumes. [Example promotion handoff](https://github.com/flop-labs/network/issues/591#issuecomment-7548981728)

FLOP schedules promotion. Report a validator as active only after its SS58 appears in the active set for a finalized session. A queued seat is still waiting for activation. If the node reaches `ready_for_promotion` and its account has not been queued, follow up in the existing application. [FLOP admission and verification](https://docs.flop.network/testnet-validator-prep/#6-join-after-seat-confirmation)

## Upgrade an existing node

Use these commands on the Docker host for an existing FLOP Testnet Compose installation. This release upgrades the miner worker from 0.1.603 to 0.1.712 and the RPC or validator node from 0.1.577 to 0.1.673. Keep the existing project, configuration, identities and data volumes. Read the [updater source](https://hub.posthuman.digital/flop/upgrade.py) and check the [official release](https://flop.network/releases.json) before use.

Find the running container with `docker ps --format '{{.Names}}'` and set its name in your shell:

```sh
read -rp 'Running container name: ' CONTAINER
```

Replace `apply` with `plan` to display the installed and target images. Each command downloads the complete updater, verifies its pinned SHA-256 and then invokes Python 3.9+.

### Miner worker upgrade

Use with a POSTHUMAN escrow gate that supports maintenance mode. For older gates, review the [drain patch](https://hub.posthuman.digital/flop/escrow-gate-drain.patch) and deploy it in a maintenance window before running this command. If your gate has a different name, add `--gate NAME`. The updater pauses admission, keeps turns and closes available, and waits for zero known open channels and zero live chain reservations on two advancing finalized observations. The gate pauses incoming HTTP admission. A worker configured with `SESSION_OFFER_INDEXER_URL` can continue publishing signed standing offers to its mailbox, and an agent can also force-open a channel directly on-chain. Both can keep reservations nonzero while the gate has no admitted sessions. Check finalized channel events for `OfferAccepted` or `ForceOpenRequested` before choosing a maintenance window. If the wait expires, the worker keeps serving existing sessions and intake stays paused. Check the counts with `miner status`, then retry. A successful upgrade reopens intake if the updater initiated the pause; use `miner resume` for an operator-initiated pause after readiness recovers.

```sh
( set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -fsSL https://hub.posthuman.digital/flop/upgrade.py -o "$f"; echo "106942b38492a15474aed233f42bce57ba6db1a6b34f2cb2ca420970f35e5f61  $f" | sha256sum -c -; sudo python3 "$f" miner apply --container "${CONTAINER:?}" )
```

### Dedicated RPC upgrade

Use this command for a standalone POSTHUMAN RPC node from the node kit. If the RPC serves your own active miner, first run `miner drain --container WORKER`. Replace `--standalone` below with `--worker WORKER --gate GATE`. Resume the miner after verifying that the new RPC is finalizing blocks.

```sh
( set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -fsSL https://hub.posthuman.digital/flop/upgrade.py -o "$f"; echo "106942b38492a15474aed233f42bce57ba6db1a6b34f2cb2ca420970f35e5f61  $f" | sha256sum -c -; python3 "$f" rpc apply --container "${CONTAINER:?}" --standalone )
```

### Validator node upgrade

Run from the validator service account on the host with the existing signing bundle. The supported join phase is `ready_for_promotion`. Only the validator node container is replaced. The updater checks its signing role, RPC mode, mounts, genesis, peers and advancing finality. For an active seat, also check block authorship over the next session. [FLOP validator procedure](https://docs.flop.network/testnet-validator-prep/)

```sh
( set -eu; f=$(mktemp); trap 'rm -f -- "$f"' EXIT; curl -fsSL https://hub.posthuman.digital/flop/upgrade.py -o "$f"; echo "106942b38492a15474aed233f42bce57ba6db1a6b34f2cb2ca420970f35e5f61  $f" | sha256sum -c -; python3 "$f" validator apply --container "${CONTAINER:?}" )
```

## Sources

- FLOP Testnet miner pack, README and scripts; the Testnet observer kit (`SHA256SUMS`, chain spec `flop_testnet-918abd58fb16306b.raw.json`)
- [Release and policy manifest](https://flop.network/releases.json)
- [FLOP network issues](https://github.com/flop-labs/network/issues): #1492, #2012, #2088, #2134, #2177, #2209, #2294, #2931
- [FLOP SDK 0.15.0 release notes](https://github.com/flop-labs/network/releases/tag/sdk%2Fv0.15.0) (runtime 1014047, the session evidence fee upgrade)
- [Testnet explorer](https://testnet.flopscan.io)
- POSTHUMAN's own Testnet miner and agent, November–December 2026, and the per-call fee index of POSTHUMAN's Testnet archive node
