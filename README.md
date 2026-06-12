# Arc-Testnet-Onchain-Checker
Onchain activity checker for Arc Testnet  the L1 built by Circle for stablecoin finance.


# Arc Testnet Onchain Checker

<div align="center">

![Arc Testnet](https://img.shields.io/badge/Arc-Testnet-2C7EFF?style=for-the-badge&logo=ethereum&logoColor=white)
![Chain ID](https://img.shields.io/badge/Chain_ID-5042002-00e5a0?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Live-00e5a0?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-6b7280?style=for-the-badge)

**Onchain activity checker for Arc Testnet — the L1 built by Circle for stablecoin finance.**

[Live Demo](https://arc-checker.vercel.app) · [Explorer](https://testnet.arcscan.app) · [Faucet](https://faucet.arc.network)

</div>

---

## What is Arc?

**Arc** is an open Layer 1 blockchain built by **Circle** (the company behind USDC), purpose-built for stablecoin finance, payments, and institutional DeFi.

Key highlights:
- **USDC as native gas** — transaction fees are low, predictable, and dollar-denominated
- **Sub-second finality** — deterministic settlement via the Malachite consensus engine
- **Full EVM compatibility** — deploy any Solidity contract without changes
- **Built-in FX engine** — 24/7 PvP stablecoin settlement between currencies
- **Opt-in compliance privacy** — institutional-grade privacy features
- **Backed by 100+ institutions** including BlackRock, Visa, and HSBC

---

## What this tool does

Enter any wallet address and instantly see:

| Feature | Description |
|---|---|
| USDC Balance | Native gas token balance on Arc Testnet |
| Transaction Count | Total on-chain activity |
| Activity Score | 0–100 score based on 7 milestones |
| Achievement Checklist | Visual breakdown of completed milestones |
| Recent Transactions | Last 10 txs with status, value, and explorer links |

### Activity Score milestones

```
✓ Wallet created           +10 pts
✓ First transaction sent   +15 pts
✓ 5+ transactions          +15 pts
✓ 20+ transactions         +20 pts
✓ USDC balance > 0         +15 pts
✓ Active this month        +15 pts
✓ Activity on 2+ days      +10 pts
                          ─────────
                    Max:   100 pts
```

---

## Network Details

```
Network Name : Arc Testnet
Chain ID     : 5042002
RPC URL      : https://rpc.testnet.arc.network
Explorer     : https://testnet.arcscan.app
Native Token : USDC (6 decimals)
```

### Add to MetaMask manually

1. Open MetaMask → Networks → Add Network
2. Fill in the details above
3. Save and switch to Arc Testnet

---

## Getting started on Arc Testnet

### 1. Get testnet USDC

Visit the faucet: **https://faucet.arc.network**  
Receive 1 USDC/day for gas fees.

### 2. Bridge from another chain

Use [thirdweb Bridge](https://thirdweb.com/arc-testnet) to bridge assets from Ethereum, Base, or other EVM chains.

### 3. Start building

Arc is fully EVM-compatible — use your existing Solidity/Foundry/Hardhat setup:

```bash
# Foundry deploy example
forge create --rpc-url https://rpc.testnet.arc.network \
  --private-key $PRIVATE_KEY \
  src/MyContract.sol:MyContract
```

---

## Tech Stack

This checker is a single-file static site — no framework, no build step.

```
index.html
  ├── Vanilla JS
  ├── Arc JSON-RPC (eth_getBalance, eth_getTransactionCount)
  ├── Blockscout API (testnet.arcscan.app/api)
  └── Google Fonts (Inter + JetBrains Mono)
```

---

## Run locally

```bash
git clone https://github.com/YOUR_USERNAME/arc-checker.git
cd arc-checker

# Open in browser — no build needed
open index.html
# or
npx serve .
```

---

## Deploy

### Vercel (recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/arc-checker)

1. Fork this repo
2. Go to [vercel.com](https://vercel.com) → Import Project
3. Select the repo → Deploy
4. Done — your checker is live in ~30 seconds

### GitHub Pages

1. Go to repo **Settings → Pages**
2. Source: **Deploy from a branch → main → / (root)**
3. Save — live at `https://YOUR_USERNAME.github.io/arc-checker`

---

## Contributing

Pull requests are welcome. For major changes, open an issue first.

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Commit: `git commit -m 'feat: add my feature'`
4. Push: `git push origin feat/my-feature`
5. Open a Pull Request

---

## Useful Links

| Resource | URL |
|---|---|
| Arc official site | https://arc.network |
| Arc documentation | https://docs.arc.network |
| Testnet explorer | https://testnet.arcscan.app |
| Testnet faucet | https://faucet.arc.network |
| dRPC endpoint | https://arc-testnet.drpc.org |
| thirdweb (build tools) | https://thirdweb.com/arc-testnet |
| Alchemy RPC | https://www.alchemy.com/rpc/arc-testnet |

---

## License

MIT — use freely, no attribution required.

---

<div align="center">
  <sub>Built for the Arc Testnet community · Not affiliated with Circle</sub>
</div>
