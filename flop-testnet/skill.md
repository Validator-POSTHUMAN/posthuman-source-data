# FLOP miner skill

The [FLOP miner operations skill](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop) covers a GPU inference miner on FLOP Testnet, and the agent side of paid sessions.

It covers:
- preflight: genesis, account dry run, digest-pinned images, model identity and the allowlisted decode policy;
- sponsorship replies;
- the backend, endpoint and worker start order;
- calibration;
- read-only health checks, including the worker's own readiness;
- signer-fence recovery and the IPv4-first fix for hosts without IPv6;
- Testnet specifics:
  - a single RPC URL and your own archive node;
  - discovery through the gateway's quotes;
  - paid-session economics and stranded channels;
- the downtime budget;
- safe retirement;
- an [agent kit](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/tree/main/flop/agent-kit) that does three things:
  - claims the agent faucet;
  - runs one paid session a day with independent miners;
  - runs a watcher with no AI model that posts to Telegram.

The penalties documented so far come from **unanswered jobs**; FLOP has not published full slashing rules. There is no pause, so the skill keeps any planned outage within half of the job deadline.

The skill is operator-neutral. It never authorizes:
- creating a replacement miner account;
- running `miner register` by hand;
- requesting a second sponsorship;
- printing key material or session tokens;
- removing Docker volumes;
- sending traffic to your own miner, or using extra wallets for the faucet.

Read the [reviewed SKILL.md](https://github.com/Validator-POSTHUMAN/AI-skills-for-networks/blob/2c31dd279f93305917e3082cb3ab835cd7ba26df/flop/SKILL.md) (Git blob `e3dafa1b972a9c3ab8bd156cae236774baec19e8`) and the [installation guide](/node-ops/flop-testnet/installation).
