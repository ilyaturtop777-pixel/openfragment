# OpenFragment

**OpenFragment** is a mainnet-ready launchpad for SPL tokens on Solana. Connect any Solana wallet, fill in your token details, confirm one transaction — your token goes live and appears on the public launchpad.

## Live

**[https://www.openfragment.live](https://www.openfragment.live)**

Interactive docs on the site: **[openfragment.live/docs](https://www.openfragment.live/docs)**

Production deploy: [Vercel](https://vercel.com).

## What's included

- **Create** — deploy an SPL token + initial mint in one signed transaction
- **Launchpad** — public directory of tokens launched here (no wallet required to browse)
- **Manage** — mint more, revoke admin, update metadata, burn

Wallets: any **Solana Wallet Adapter** provider (Phantom, Solflare, Backpack, Glow, Coinbase Wallet, etc.).

## Quick start

1. Open [openfragment.live/create](https://www.openfragment.live/create)
2. Click **Connect Wallet** and choose your Solana wallet
3. Upload a logo, set name, symbol, decimals (usually 9), description and optional social URLs
4. Set initial mint amount — credited to your connected wallet on deploy
5. Confirm **0.02 SOL** total (0.015 SOL program + 0.005 SOL platform fee)
6. Approve the transaction in your wallet
7. Your token appears in the wallet and on the [public launchpad](https://www.openfragment.live/launchpad)

On mainnet you must type `DEPLOY` to confirm — this prevents accidental spends.

## Fees

| Item | Cost |
|------|------|
| Deploy (total) | **0.02 SOL** (0.015 SOL program + 0.005 SOL platform) |
| Transfer tax | **1%** on owner-initiated SPL transfers (baked into the on-chain program) |

Network fees for mint, transfer and DEX swaps are paid separately in SOL. Revoking mint authority does not remove the transfer tax.

## How we differ from other Solana launchpads

| Topic | OpenFragment | Typical launchpads |
|-------|--------------|-------------------|
| Deployment | Single atomic wallet tx: mint + metadata | Often multi-step; bots can observe mempool |
| Token standard | SPL Token — works in all wallets & DEXes | Custom curves or non-standard tokens |
| Custody | Non-custodial; keys stay in your wallet | Sometimes custodial or bot-held keys |
| Contracts | Anchor + Rust, tested SPL mint programs | Closed or unaudited templates |
| Metadata | Metaplex Token Metadata; Solscan / Jupiter read it | Incomplete or manual DEX listing |
| Launchpad | Public registry + live chain data for everyone | Often wallet-local or closed lists |
| Trading | Trade on Jupiter / Raydium / Orca day one | Locked until migration or custom UI only |

We do not run a hidden bonding curve or hold your liquidity. After deploy you own the mint authority until you revoke it.

## Supported wallets

OpenFragment uses the open **Solana Wallet Adapter** standard:

- **Phantom** — mobile and extension
- **Solflare** — browser and mobile
- **Backpack**, **Glow**, **Coinbase Wallet** and other Wallet Adapter providers
- **Hardware wallets** — Ledger via Phantom or Solflare for mainnet deploys

Pick the same network in the wallet and in OpenFragment (mainnet for production). If the wallet is on devnet while the app is on mainnet, deploy will fail with a network mismatch.

## Public launchpad

The [Launchpad](https://www.openfragment.live/launchpad) lists every token registered through OpenFragment:

- Live supply and metadata from Solana RPC
- USD market cap when Jupiter has a price
- **Graduated** filter — tokens near the 500 SOL migration benchmark (~80%+ progress)
- Dev wallet and mint address on each card

Registry is stored on a shared backend so tokens stay visible across browsers and devices.

## Managing your token

Open [Manage](https://www.openfragment.live/manage) and paste your SPL mint address:

- Mint additional supply (while mint authority is active)
- Update metadata / social links on-chain
- Transfer mint authority or revoke it permanently (locks supply)
- Burn from your wallet

## Smart contracts

SPL mint and token programs are written in **Rust**, built with **Anchor**, and follow **SPL Token** / **Metaplex Token Metadata**. Platform fee config (treasury + 1% transfer tax) is stored in program state at deploy time.

Programs are deployed on Solana mainnet. Production backend routes stay private — same model as major trading products.

## Security

- **Non-custodial** — Wallet Adapter only; we never receive your seed phrase
- **RPC proxy** — API keys stay on the server; the browser calls `/api/rpc`
- **Strict CSP** — Content-Security-Policy and security headers on production
- **Logo upload checks** — Server validates image magic bytes before hosting

## FAQ

**Can I trade immediately after deploy?**  
Yes. Your token is a standard SPL token. Use the Trade link on the launchpad or open Jupiter / Raydium with your mint address.

**Why is my token not on the launchpad?**  
Only tokens deployed through OpenFragment are registered. If you deployed before a registry fix, open Launchpad once from the same browser used for deploy to sync.

**What happens when I revoke mint authority?**  
No further mints are possible. Supply is fixed. Transfer tax remains as deployed.

**Which wallet should I use?**  
Any Solana Wallet Adapter wallet works. Phantom and Solflare are the most common on desktop.

## Community

- **X (Twitter):** [@openfragment](https://x.com/openfragment)
- **Telegram:** [OPENFRAGMENT community](https://t.me/+AwgvDTWzJUQ1MzUy)

## Repository notice

This public repository contains **documentation only**.

Application source code, smart contract sources, API routes, and deployment configuration are **not** published here. They live in the private deployment repository used for Vercel hosting.

## Questions

Open an issue here or reach out on [X](https://x.com/openfragment) / [Telegram](https://t.me/+AwgvDTWzJUQ1MzUy).

---

© OpenFragment — all rights reserved.
