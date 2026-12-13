# DYOR — DEX / Aggregator Research, Part 1: Uniswap, 1inch, Sushi

**Researched:** Mon 2026-11-16, ~22:05–22:15 GMT+7
**Method:** public pages/docs only, via text fetch (`browser.open`) and web search. No logins, no wallet connects, no signatures, no spending, no joining anything.
**For:** deco — crypto builder. Motto: DYOR, don't trust — verify. Rules: free only, no KYC, only X/GitHub/Telegram; NEVER connect the burner wallet in a browser; testnet = free play, mainnet = real money.

**Fetch note:** `app.uniswap.org` itself timed out on fetch (one attempt, not retried per instructions). Uniswap was verified instead via the live `uniswap.org` homepage, official Uniswap developer docs, Uniswap support pages, and multiple independent sources — all agreeing on the same official domain. `app.1inch.io` and `sushi.com` both opened live.

---

## 1. Uniswap — app.uniswap.org

### 1. Official domain verification ✅ CONFIRMED
- **Official site:** `uniswap.org`; **official app:** `app.uniswap.org`; wallet at `wallet.uniswap.org`; docs at `docs.uniswap.org` / `developers.uniswap.org`; support at `support.uniswap.org` (email only: support@uniswap.org).
- **Official X:** `@Uniswap` — confirmed by CoinGecko-linked identity tables and the Uniswap blog footer.
- **CoinGecko / CoinMarketCap:** both list `uniswap.org` as the official website and `@Uniswap` as the official X. UNI token (governance): ERC-20 `0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984`.
- **Lookalikes / phishing:** fake sites copy the app UI to harvest seed phrases and malicious Permit2 approvals — a named example is `uni-swap-app.com` (not Uniswap). Fake UNI airdrops and fake "support" on Telegram/WhatsApp are common; Uniswap Labs never DMs first and never asks you to send funds or install software. Note: `uniswap.com` was once a hostile domain (it redirected to SushiSwap); after a 2021 WIPO ruling it now redirects to the official app — but always type `app.uniswap.org` yourself and bookmark it.

### 2. What it is
- **The largest DEX by volume** (AMM — automated market maker, liquidity pools, no order book). Founded 2018 by Hayden Adams; ~$65B 30-day volume, ~$4T all-time (DefiLlama, Nov 2026); ~$3.6B TVL.
- **Versions:** v2, v3 (concentrated liquidity), v4 (hooks), plus **UniswapX** — an intent-based meta-aggregator where competing fillers execute your swap, gasless for you and MEV-protected.
- **Features:** swaps, limit orders (via UniswapX), liquidity provision (v2/v3/v4 pools), cross-chain swaps/bridging in-app, token discovery, charts, and a self-custody mobile wallet (Uniswap Wallet, Google Play `com.uniswap.mobile`).
- **Chains (official dev docs, updated 2026-09-21):** 21 mainnets — Ethereum, OP Mainnet, BNB Smart Chain, Unichain, Polygon, Monad, X Layer, zkSync, World Chain, Soneium, Tempo, MegaETH, **Robinhood Chain (4663)**, **Arc (5042)**, Base, Arbitrum, Celo, Avalanche, Ink, Linea, Zora — plus Solana (web app only). **Testnets:** Ethereum Sepolia and Unichain Sepolia are available in the web interface; Base Sepolia is API-only. UniswapX v3 runs on Arc and Robinhood Chain.

### 3. Relevance to deco — HIGH, direct overlap
- **Chains it touches:** Ethereum, Sepolia (web app testnet!), Base, Base Sepolia (API only), Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Arc mainnet**, **Robinhood Chain mainnet**, Solana (web app). It does NOT touch: Hoodi, Arbitrum Sepolia, OP Sepolia, Arc testnet, Robinhood testnet, LitVM, Velana, Polygon Amoy, Bitcoin, TRON.
- **Tokens:** DECO/DM live on Arc/Robinhood/LitVM/Velana **testnets** — Uniswap's Arc and Robinhood deployments are **mainnet only**, so his testnet tokens can't trade there. His wallet app already swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon — this is the same protocol, so he already uses it. The Robinhood Chain deployment matters for the future: Uniswap is the flagship AMM there ($1B+ stock-token volume), so if he ever holds real Robinhood stock tokens, this is where they trade.
- **Free practice:** Sepolia IS in the web app — with a throwaway test wallet (never the burner) he could swap test tokens for $0 gas-cost-free learning. Base Sepolia is API-only, so no web-app practice there.
- **Builder angle:** the Trading API + Universal Router docs are public and well-documented — useful reference for his own sniper/swap work.

### 4. Risks / caveats
- **Fees:** Uniswap Labs charges **zero interface fees since 27 Dec 2025**. You still pay pool fees (v3 tiers 0.01%–1%) + network gas. The Dec 2025 UNIfication fee switch now routes part of protocol fees to a UNI burn — doesn't change what a swapper pays.
- **Slippage / MEV:** classic AMM swaps can be front-run/sandwiched, especially on Ethereum mainnet and in thin pools. UniswapX routes are MEV-protected and gasless — prefer them when offered. Always check the quoted price impact before signing.
- **Fake tokens:** anyone can list any token; always verify contract addresses on CoinGecko or the project's official docs. Uniswap Labs maintains an "unsupported tokens" blocklist for legal reasons.
- **Wallet-connect safety:** the app never holds your funds, but a malicious approval or Permit2 signature on a fake site can drain a wallet. **Never connect the burner wallet in a browser — deco's standing rule.** Use a fresh throwaway wallet for any browser DEX use.
- **Rules fit:** no account, no KYC, free to use — fits deco's rules. Support is email-only (no Telegram group, no Discord needed).

### 5. Steps (Android phone)
1. Install a mobile wallet with a built-in browser or WalletConnect support (e.g. MetaMask, or the Uniswap Wallet from Google Play) — create a **fresh wallet** for browser DEX use, never import the burner seed.
2. Fund it with a small amount of gas for the chain you want (e.g. test Sepolia ETH for practice, or real ETH for mainnet).
3. Open Chrome on the phone, type `app.uniswap.org` manually (don't click search ads), bookmark it.
4. Tap "Connect Wallet", pick your wallet, approve the connection.
5. Pick the network (top-right), pick input/output tokens (paste a verified contract address for anything obscure), enter the amount.
6. Review the route — if it offers UniswapX, that's the MEV-protected gasless route. Check slippage/price impact, tap Swap, sign in your wallet.
7. For Sepolia practice: switch network to Sepolia in the app (it's listed under testnets in the network picker).

### 6. Verdict — **USE**
Already his wallet app's swap engine, deepest liquidity anywhere, and the only one of the three with a usable testnet in the web app (Sepolia) plus live Arc and Robinhood Chain mainnet deployments.

**Verified sources:**
- https://uniswap.org/ (opened live 2026-11-16)
- https://developers.uniswap.org/docs/trading/swapping-api/supported-chains#uniswapx-chain-support (opened live 2026-11-16 — chain list incl. Arc 5042, Robinhood 4663, testnets)
- https://x.uniswap.org/ (UniswapX, search result)
- https://support.uniswap.org/hc/en-us/articles/40074184880525-Networks-on-Uniswap (networks incl. Arc, Robinhood, Solana)
- https://www.cryptensive.com/exchanges/dex/uniswap/ (review, Oct 2026)
- https://tradingagentstack.com/check/uniswap/ (official-links check, 2026-10-28)
- https://crypto.news/uniswap-founder-says-sbf-paid-seven-figures-for-domain/ (uniswap.com WIPO history)
- https://www.exchangeentry.com/en/onboarding/uniswap/ (lookalike uni-swap-app.com)
- https://www.bogusapy.com/2026/11/uniswap-review-931m-in-fees-last-year.html (volume/TVL, fee switch)

---

## 2. 1inch — app.1inch.io

### 1. Official domain verification ✅ CONFIRMED
- **Official domains:** `1inch.io` (app at `app.1inch.io`), `1inch.com` (marketing/blog — both are official 1inch properties), `1inch.network` (community/DAO), docs at `docs.1inch.io`, help at `help.1inch.com`.
- **Official X:** `@1inch` (x.com/1inch); official Telegram: t.me/OneInchNetwork. 1INCH token (governance): ERC-20 `0x111111111117dc0aa78b770fa6a738034120c302`.
- **CoinGecko / CoinMarketCap:** both link the official domains (1inch's own anti-scam guide explicitly tells users to cross-check there).
- **Lookalikes / phishing — HEAVY:** PhishPin's live feed lists **133 hostnames** impersonating 1inch. Named fakes from 1inch's own security blog and threat feeds: `1ihch.us`, `app.1lnch.su`, `1inchio.app`, `dapp-1inch.com`, `1inch-connect-wallet.com`, `1inch-login.com`, `1inch-com.xyz`, `1inch-extension.vercel.app`, `1inch-ext.github.io`. Lures include fake airdrops/mints and fake support DMs on Discord/X/Telegram. 1inch will never contact you first; official emails come only from `news@1inch.io`. Type `app.1inch.io` manually and bookmark it.

### 2. What it is
- **DEX aggregator** (not a DEX itself): scans 200+ liquidity sources across many DEXs and splits your trade across them to find the best price with lowest slippage. Founded May 2019 by Sergej Kunz and Anton Bukov at ETHNewYork; $300B+ cumulative volume.
- **Features:** Classic Swap, **Fusion** (intent-based, gasless, MEV-protected swaps), **Fusion+** (cross-chain swaps without a bridge, incl. Solana ↔ EVM since Aug 2025), limit orders (Limit Order Protocol), a non-custodial mobile wallet (1inch Wallet, Android via Google Play, publisher Degensoft Ltd), developer APIs (Swap API, Fusion API), and Aqua (shared liquidity platform). New in 2026: Trade mode/Terminal, MCP server for AI agents, RWA/tokenized-stock swaps.
- **Chains (live homepage + help center):** 18+ — Ethereum, BNB Chain, Polygon, Optimism, Arbitrum, Gnosis, Avalanche, zkSync Era, Base, Linea, Unichain, Sonic, **Solana**, **Robinhood Chain** (added 1 Jul 2026, launch partner), Monad, Cronos, HyperEVM, **Arc** (added 16 Sep 2026). **No testnet support** — the API and dApp are mainnet-only (confirmed by multiple builder reports: "1inch API doesn't support testnets — they only provide real quotes on mainnet").

### 3. Relevance to deco — HIGH for mainnet, zero for testnet
- **Chains it touches:** Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Arc mainnet**, **Robinhood Chain mainnet**, **Solana mainnet**. It does NOT touch any testnet (no Sepolia, Hoodi, Base Sepolia, Arbitrum/OP Sepolia, Amoy, Arc/Robinhood testnets), nor LitVM, Velana, Bitcoin, or TRON.
- **Tokens:** DECO/DM/DNFT are testnet-only, so 1inch can't trade them. BUT — 1inch is a **launch partner on Robinhood Chain** and supports **RWA/tokenized-stock swaps** there (Robinhood Stock Tokens, 24/5 trading) plus Ondo/xStocks/Maple on Ethereum/BNB and Coinbase tokenized stocks on Base. That's directly relevant to deco's interest in Robinhood stock tokens. 1inch also supports Solana mainnet swaps (1M+ Solana tokens, Phantom/Trust Wallet) — relevant if he ever trades SPL tokens.
- **vs his wallet app:** his app swaps via Uniswap V3 on 5 chains. 1inch aggregates Uniswap + many other venues, so for the same pair it can beat a Uniswap-only route — worth comparing quotes before a mainnet swap. The 1inch Wallet app is a credible alternative mobile wallet with built-in aggregated swaps.
- **Builder angle:** the Swap API is a documented, pay-per-call (USDC) API — a possible future integration for his own tools, but it's a paid API, so it sits outside his free-only rule for now.

### 4. Risks / caveats
- **Fees:** no 1inch swap fee; you pay pool fees (typically 0.05%–0.30%) + gas. Fusion swaps can be gasless. One review notes a possible infrastructure fee up to 0.05% on stablecoins / 0.30% on other pairs — check the quote screen before confirming.
- **Slippage / MEV:** the aggregator's whole point is minimizing slippage by splitting orders; Fusion/Fusion+ add MEV protection. Classic Swap mode has the same sandwich exposure as any AMM trade — prefer Fusion when available.
- **Security incidents (know the record):** Oct 2024 web-dApp incident; Mar 2025 obsolete Fusion v1 contract; **May 2026 — an outdated Fusion v2 contract was exploited for ~$15M from resolvers** (not user wallets); the attacker kept a bounty and returned the rest. No breach of the 1inch Wallet app itself has been reported; a wallet bug bounty up to $100,000 runs on Immunefi. Co-founder Anton Bukov left the project in July 2026.
- **Fake tokens:** same rule as everywhere — verify contract addresses; the wallet app warns about suspicious tokens.
- **Jurisdiction:** RWA/stock-token swaps are **not available in the US, UK, Canada, Singapore, UAE, Switzerland, or OFAC-sanctioned countries** — Indonesia is not on the excluded list, but availability varies by asset and issuer.
- **Rules fit:** no account, no KYC, free to use — fits. Has an official Discord (discord.gg/1inch) and Telegram; deco doesn't need either — the app works without them. **Never connect the burner wallet in a browser.**
- **Mainnet-only = real money only.** There is no free testnet mode on 1inch, so every swap here is real funds — needs his go-ahead per his mainnet rule.

### 5. Steps (Android phone)
1. **Easiest path — the app:** install "1inch: DeFi Crypto Wallet" from Google Play (publisher Degensoft Ltd — check the publisher name before installing). Create a **fresh wallet** in it (never import the burner seed); back up its recovery phrase on paper.
2. Fund it with a small amount of gas + the token you want to swap, on the chain you want.
3. In the app, tap Swap, pick the network and tokens, enter the amount. Choose **Fusion** mode for gasless, MEV-protected execution.
4. Review the quote (route, expected output, fees), confirm, sign in-app. Done — no browser needed.
5. **Browser path:** on Chrome, type `app.1inch.io` manually, bookmark it, connect a wallet (MetaMask mobile / WalletConnect), pick network + tokens, prefer Fusion mode, review and sign.
6. **Robinhood Chain RWA swaps:** switch network to Robinhood Chain in the app/dApp, pick a supported stock token, same flow. Note RWA trading follows 24/5 market hours.

### 6. Verdict — **USE**
The best-price aggregator across his mainnet chains, the only one of the three with a real mobile wallet app, and a launch partner on Robinhood Chain with RWA/stock-token swaps — but mainnet-only, so every use is real money and needs his go-ahead.

**Verified sources:**
- https://app.1inch.io/ (opened live 2026-11-16 — 18+ chains incl. Robinhood, MEV protection, Fusion)
- https://1inch.com/blog/post/bring-rwa-swaps-to-your-app (opened live 2026-11-16 — RWA swaps on Robinhood Chain, Ethereum, BNB, Base, Solana)
- https://1inch.com/wallet (18 networks incl. Arc + Robinhood Chain, gasless MEV-protected swaps)
- https://1inch.com/blog/post/defi-security (official phishing domains list)
- https://1inch.com/blog/post/how-to-avoid-crypto-scams (official channels, CoinGecko/CMC cross-check advice)
- https://www.phishpin.com/phishing/1inch (133 impersonating hostnames)
- https://pressecho360.com/1inch-integrates-robinhood-chain-at-launch-expanding-liquidity-access-across-tokenized-assets/ (1 Jul 2026 launch partner)
- https://coinstats.app/news/a0adb00e1024feba40396459cd23463c27b26c264364c4107130bb967c0b3614_1inch-Review-DEX-Aggregator-Fees-Features--Is-It-Safe/ (chain timeline incl. Arc 16 Sep 2026; fees)
- https://blockchainreporter.net/wallets/1inch-wallet/ (wallet review, incident history)
- https://en.wikipedia.org/wiki/1inch (May 2026 Fusion v2 exploit, Bukov departure)
- https://hackathonprojects.dev/project/swapsage-ai-oracle (1inch API is mainnet-only, no testnets)

---

## 3. Sushi — sushi.com

### 1. Official domain verification ✅ CONFIRMED
- **Official site:** `sushi.com` (app at `sushi.com/swap`); docs at `docs.sushi.com`; blog at `sushi.com/blog`; forum at `forum.sushi.com`.
- **Official X:** `@sushiswap` — confirmed across CoinGecko-linked profiles and multiple independent sources.
- **CoinGecko:** SUSHI coin page verified live (contract `0x6b3595068778dd592e39a122f4f5a5cf09c90fe2`, ~$0.154, ~$44M market cap, rank #443); CoinGecko also lists SushiSwap exchange pages per chain (Ethereum, Base, Arbitrum, Polygon, Scroll, Filecoin, Robinhood, xDai) all pointing at sushi.com. Multiple sources (Bitget, BTCC, Coinpedia) list `https://www.sushi.com/` as the official website.
- **Lookalikes / phishing — HEAVY:** PhishPin's live feed lists **275 hostnames** impersonating SushiSwap (more reported hosts than 96% of tracked brands; top TLDs .dev/.com/.buzz/.lol). Confirmed scam domains from PhishDestroy: `rei-sushi.cfd` (brand impersonation, taken offline), `akas.sushistakes.us` and `aioz.sushistakes.info` (fake "staking" pages, Angel Drainer kit), `*.sushiswap.onl` subdomains (fake swap/earn pages). The `.onl` and `sushistakes.*` patterns are the ones to watch. Only `sushi.com` is real — bookmark it, never follow swap/staking links from DMs.

### 2. What it is
- **Multi-chain DEX + AMM**, launched Aug 2020 as a Uniswap v2 fork by pseudonymous "Chef Nomi" (who briefly exited with dev funds, then returned them); now run by Sushi Labs, led by Jared Grey ("Head Chef") since 2022; governed by the Sushi DAO via SUSHI/xSUSHI.
- **Features:** swaps (v2 AMM + v3 concentrated liquidity), Route Processor 7 routing engine (aggregates other DEXs' liquidity on-chain, added Maverick V2 + Fluid sources May 2025, native fee-on-transfer token support), **SushiXSwap** cross-chain swaps (14+ chains, bridging in the background), liquidity provision + yield farming (Onsen), staking (xSUSHI earns a share of fees; monthly buybacks started Oct 2026), **Sushi Launch** token-launch tool (on Robinhood Chain since Aug 2026), and new Sushi Labs products in the pipeline (Wara for Solana, Susa perps, Kubo, Blade AMM).
- **Chains:** 40+ — the widest coverage of any major DEX — incl. Ethereum, Arbitrum, Optimism, Base, Polygon, BNB Chain, Avalanche, Fantom, Scroll, Blast, Katana, **Solana** (via Jupiter integration, since Feb 2026), **Robinhood Chain** (Sushi v3 live there), and Stellar routes added in 2026. **No testnet support found** and no Arc deployment found — mainnet only as far as any source shows.

### 3. Relevance to deco — LOW-MEDIUM, niche
- **Chains it touches:** Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Robinhood Chain mainnet**, Solana mainnet. It does NOT touch: any testnet (Sepolia, Hoodi, Base Sepolia, Amoy, etc.), Arc (mainnet or testnet), LitVM, Velana, Bitcoin, TRON.
- **Tokens:** DECO/DM/DNFT are testnet-only, so Sushi can't trade them. No Arc deployment means it can't touch his Circle wallet's chain either.
- **Where it could matter:** (a) **Robinhood Chain** — Sushi v3 is genuinely live there ($3.3M TVL, ~$148M 30-day volume per DefiLlama via Flexe.io; CoinGecko's Sushiswap V3 (Robinhood) page showed $5.13M 24h volume) and **Sushi Launch** lets anyone create tokens paired with RWAs on Robinhood Chain — a builder-relevant tool for his token-launch ambitions; (b) any smaller chain where Sushi is the only established venue; (c) Solana swaps via Jupiter as an alternative route.
- **vs Uniswap/1inch:** on every chain deco uses, Uniswap or 1inch has deeper liquidity and better pricing. Sushi's edge is breadth, not depth — and breadth doesn't help deco because his chains are all covered by the other two.

### 4. Risks / caveats
- **Fees:** v3 tiers 0.01%–1.00% per pool; v2 pools 0.3% (0.25% to LPs, 0.05% to protocol/xSUSHI). Plus network gas. No separate interface fee found.
- **Slippage / thin liquidity — the big one:** liquidity has drifted to Uniswap on most chains; many Sushi pools are thin, so price impact on anything but tiny trades can be bad. Volume/TVL ratio is weak (~8.2x monthly). **Always check the pool depth and quoted price impact before swapping.** No built-in MEV protection comparable to UniswapX/1inch Fusion.
- **Security history:** **April 2023 — RouteProcessor2 bug, ~$3.3M taken** from users who had approved the contract; assets were recovered, the compromised contract removed, users told to revoke approvals. An ongoing Pashov audit partnership (since Aug 2025) provides continuous review. The project has also been through repeated leadership turmoil and treasury disputes — governance risk, not a direct swap risk.
- **Token risk:** SUSHI is down ~99.3% from its $23.38 ATH (now ~$0.15, rank #443) — the token is not the point here, but it signals a protocol in long decline vs its rivals.
- **Fake tokens:** same as everywhere — verify contract addresses; Sushi itself advertises "hidden gems unavailable on other exchanges," which is exactly where fake-token risk lives.
- **Rules fit:** no account, no KYC, free — fits. Community support is forum/Discord-based; deco doesn't need it. **Never connect the burner wallet in a browser.**
- **Mainnet-only = real money only**, like 1inch.

### 5. Steps (Android phone)
1. Install a mobile wallet (MetaMask or similar) with a **fresh wallet** — never import the burner seed. Fund it with gas for your target chain.
2. On Chrome, type `sushi.com` manually (never click a swap/staking link from a DM or search ad), bookmark it, tap "Swap".
3. Connect your wallet, pick the network (e.g. Robinhood Chain, Base, Arbitrum).
4. Pick input/output tokens — paste a verified contract address for anything obscure; check the pool's liquidity/depth on the swap screen or on CoinGecko's per-chain SushiSwap page first.
5. Check the quoted price impact (thin pools = bad fills), set slippage tolerance conservatively, tap Swap, sign in your wallet.
6. For cross-chain: use SushiXSwap in the same interface (one transaction, bridge in the background) — but verify the destination chain and token before confirming.
7. For token creation on Robinhood Chain: use Sushi Launch from the sushi.com menu — read its docs at docs.sushi.com first; launching a real token costs real gas.

### 6. Verdict — **WATCH**
Legit and the widest chain coverage of the three, with real Robinhood Chain volume and a token-launch tool a builder might use — but thin liquidity, no testnet, no Arc, and nothing it does that Uniswap/1inch don't do better on deco's chains. Keep it on the radar, not a daily driver.

**Verified sources:**
- https://sushi.com/ (opened live 2026-11-16 — title "Swap | Sushi 🍣"; page is a JS app, only cookie banner text extractable)
- https://coingecko.com/coins/sushi (opened live 2026-11-16 — SUSHI contract, price, market cap, rank)
- https://www.coingecko.com/en/exchanges/sushiswap-v3-robinhood (SushiSwap V3 Robinhood, $5.13M 24h volume)
- https://www.cryptensive.com/exchanges/dex/sushiswap/ (review, Oct 2026 — Solana via Jupiter, Sushi Launch on Robinhood)
- https://flexe.io/blog/uniswap-v3-clones/ (Sushi v3 TVL $37.6M, Robinhood Chain $3.3M TVL / $147.8M 30d volume, fee tiers)
- https://www.traderindicators.net/crypto/dex/sushiswap (RouteProcessor2 hack, liquidity drift)
- https://www.phishpin.com/phishing/sushiswap (275 impersonating hostnames)
- https://phishdestroy.io/domain/aioz.sushistakes.info/ (Angel Drainer impersonation)
- https://phishdestroy.io/domain/rei-sushi.cfd/ (brand impersonation)
- https://phishdestroy.io/domain/colend.sushiswap.onl/ (sushiswap.onl phishing)
- https://www.bitget.com/th/price/sushiswap/what-is (official website + docs links)
- https://coinpedia.org/decentralized-exchange/sushiswap-exchange-review/amp/ (official website, 2023 hack)

---

## Quick comparison

| | Uniswap | 1inch | Sushi |
|---|---|---|---|
| Type | DEX (AMM v2/v3/v4) + UniswapX aggregator | DEX aggregator | DEX (AMM v2/v3) + aggregator routing |
| Official app | app.uniswap.org | app.1inch.io | sushi.com |
| Official X | @Uniswap | @1inch | @sushiswap |
| Chains | 21 mainnets + Solana | 18+ incl. Solana | 40+ incl. Solana |
| Arc mainnet | ✅ (v2/v3/v4 + UniswapX v3) | ✅ (added Sep 2026) | ❌ |
| Robinhood Chain | ✅ (flagship AMM) | ✅ (launch partner, RWA swaps) | ✅ (v3 + Sushi Launch) |
| Testnets in app | ✅ Sepolia (+Unichain Sepolia) | ❌ mainnet-only | ❌ mainnet-only |
| Solana | ✅ web app | ✅ (+ cross-chain Fusion+) | ✅ via Jupiter |
| MEV protection | ✅ UniswapX | ✅ Fusion/Fusion+ | ❌ none built-in |
| Mobile wallet app | ✅ Uniswap Wallet | ✅ 1inch Wallet | ❌ |
| Interface fee | $0 since Dec 2025 | $0 swap fee (possible infra fee ≤0.30%) | $0 (pool fees only) |
| Phishing pressure | High (fake airdrops, uni-swap-app.com) | High (133 hosts) | High (275 hosts) |
| Notable incident | — | May 2026 Fusion v2 exploit, ~$15M, funds returned | Apr 2023 RouteProcessor2 hack, $3.3M, recovered |
| Verdict | **USE** | **USE** | **WATCH** |

## Cross-cutting notes for deco
- **None of the three touches his testnet tokens** (DECO/DM on Arc/Robinhood/LitVM/Velana testnets) — all three are mainnet venues, except Uniswap's Sepolia/Unichain Sepolia web-app testnets. His testnet tokens trade only in his own SimpleAMM pools.
- **None touches** Hoodi, Arbitrum Sepolia, OP Sepolia, Polygon Amoy, LitVM, Velana, Bitcoin, or TRON.
- **Browser rule stands for all three:** never connect the burner wallet in a browser. Any browser DEX use needs a fresh throwaway wallet. The 1inch Wallet and Uniswap Wallet mobile apps are the safer phone-native paths (still with fresh wallets, not the burner seed).
- **Mainnet = real money:** 1inch and Sushi are mainnet-only, so every swap there is real funds and needs his go-ahead. Uniswap's Sepolia testnet is the only free-practice venue in this set.
