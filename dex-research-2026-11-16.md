# DYOR — 11 DEX / Aggregator / Analytics Sites

**Researched:** Mon 2026-11-16 (GMT+7)
**Method:** public pages/docs only, via text fetch (`browser.open`) and web search. No logins, no wallet connects, no signatures, no spending, no joining anything. No live browser was used — findings come from fetched page text and search results, not website visits.
**For:** deco — crypto builder. Motto: DYOR, don't trust — verify. Rules applied throughout: free only, no KYC, only X/GitHub/Telegram (no Discord/Facebook/Instagram); NEVER connect the burner wallet in a browser; testnet = free play, mainnet = real money (needs his go-ahead).
**Source parts:** `dex-part-1-uniswap-1inch-sushi.md`, `dex-part-2-kyber-pancake-quickswap.md`, `dex-part-3-matcha-jupiter-raydium.md`, `dex-part-4-geckoterminal-dexscreener.md` (same folder).

## Verdict summary

| # | Site | Type | Verdict |
|---|---|---|---|
| 1 | Uniswap — app.uniswap.org | DEX (AMM v2/v3/v4 + UniswapX) | **USE** |
| 2 | 1inch — app.1inch.io | DEX aggregator | **USE** |
| 3 | Sushi — sushi.com | DEX (AMM v2/v3) | **WATCH** |
| 4 | KyberSwap — kyberswap.com | DEX aggregator | **WATCH** |
| 5 | PancakeSwap — pancakeswap.finance | AMM DEX | **WATCH** |
| 6 | QuickSwap — dapp.quickswap.exchange | AMM DEX | **SKIP** |
| 7 | Matcha — matcha.xyz | DEX aggregator (0x) | **WATCH** |
| 8 | Jupiter — jup.ag | DEX aggregator (Solana) | **USE** (with care) |
| 9 | Raydium — raydium.io | AMM DEX (Solana) | **WATCH** |
| 10 | GeckoTerminal — geckoterminal.com | DEX analytics (CoinGecko) | **USE** |
| 11 | DexScreener — dexscreener.com | DEX analytics | **USE** (with strict rules) |

**Headline:** none of the 11 trades deco's testnet DECO/DM/DNFT tokens. Only Uniswap (Sepolia in the web app) and GeckoTerminal (Sepolia indexing) touch any testnet he uses. Everything else is mainnet = real money, except the two analytics sites, which are free to browse. Phishing is the #1 practical danger on all of them: type URLs manually, bookmark them, never click search ads or DM links.

---

## 1. Uniswap — app.uniswap.org — USE

### 1. Official domain verification — ✅ CONFIRMED
- Official site `uniswap.org`; official app `app.uniswap.org`; wallet `wallet.uniswap.org`; docs `docs.uniswap.org` / `developers.uniswap.org`; support `support.uniswap.org` (email only: support@uniswap.org).
- Official X: `@Uniswap` — confirmed by CoinGecko-linked identity tables and the Uniswap blog footer.
- CoinGecko / CoinMarketCap both list `uniswap.org` as the official website and `@Uniswap` as the official X. UNI token (governance): ERC-20 `0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984`.
- Lookalikes / phishing: fake sites copy the app UI to harvest seed phrases and malicious Permit2 approvals — a named example is `uni-swap-app.com` (not Uniswap). Fake UNI airdrops and fake "support" on Telegram/WhatsApp are common; Uniswap Labs never DMs first and never asks you to send funds or install software. Note: `uniswap.com` was once a hostile domain (it redirected to SushiSwap); after a 2021 WIPO ruling it now redirects to the official app — but always type `app.uniswap.org` yourself and bookmark it.
- Fetch note: `app.uniswap.org` itself timed out on fetch (one attempt). Verification rests on the live `uniswap.org` homepage, official developer docs, Uniswap support pages, and multiple independent sources — all agreeing on the same official domain.

### 2. What it is
- The largest DEX by volume (AMM — automated market maker, liquidity pools, no order book). Founded 2018 by Hayden Adams; ~$65B 30-day volume, ~$4T all-time (DefiLlama, Nov 2026); ~$3.6B TVL.
- Versions: v2, v3 (concentrated liquidity), v4 (hooks), plus **UniswapX** — an intent-based meta-aggregator where competing fillers execute your swap, gasless for you and MEV-protected.
- Features: swaps, limit orders (via UniswapX), liquidity provision (v2/v3/v4 pools), cross-chain swaps/bridging in-app, token discovery, charts, and a self-custody mobile wallet (Uniswap Wallet, Google Play `com.uniswap.mobile`).
- Chains (official dev docs, updated 2026-09-21): 21 mainnets — Ethereum, OP Mainnet, BNB Smart Chain, Unichain, Polygon, Monad, X Layer, zkSync, World Chain, Soneium, Tempo, MegaETH, **Robinhood Chain (4663)**, **Arc (5042)**, Base, Arbitrum, Celo, Avalanche, Ink, Linea, Zora — plus Solana (web app only). **Testnets:** Ethereum Sepolia and Unichain Sepolia are available in the web interface; Base Sepolia is API-only. UniswapX v3 runs on Arc and Robinhood Chain.

### 3. Relevance to deco — HIGH, direct overlap
- Chains it touches: Ethereum, Sepolia (web app testnet!), Base, Base Sepolia (API only), Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Arc mainnet**, **Robinhood Chain mainnet**, Solana (web app). It does NOT touch: Hoodi, Arbitrum Sepolia, OP Sepolia, Arc testnet, Robinhood testnet, LitVM, Velana, Polygon Amoy, Bitcoin, TRON.
- Tokens: DECO/DM live on Arc/Robinhood/LitVM/Velana **testnets** — Uniswap's Arc and Robinhood deployments are **mainnet only**, so his testnet tokens can't trade there. His wallet app already swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon — this is the same protocol, so he already uses it. The Robinhood Chain deployment matters for the future: Uniswap is the flagship AMM there ($1B+ stock-token volume), so if he ever holds real Robinhood stock tokens, this is where they trade.
- Free practice: Sepolia IS in the web app — with a throwaway test wallet (never the burner) he could swap test tokens for $0 gas-cost-free learning. Base Sepolia is API-only, so no web-app practice there.
- Builder angle: the Trading API + Universal Router docs are public and well-documented — useful reference for his own sniper/swap work.

### 4. Risks / caveats
- Fees: Uniswap Labs charges **zero interface fees since 27 Dec 2025**. You still pay pool fees (v3 tiers 0.01%–1%) + network gas. The Dec 2025 UNIfication fee switch now routes part of protocol fees to a UNI burn — doesn't change what a swapper pays.
- Slippage / MEV: classic AMM swaps can be front-run/sandwiched, especially on Ethereum mainnet and in thin pools. UniswapX routes are MEV-protected and gasless — prefer them when offered. Always check the quoted price impact before signing.
- Fake tokens: anyone can list any token; always verify contract addresses on CoinGecko or the project's official docs. Uniswap Labs maintains an "unsupported tokens" blocklist for legal reasons.
- Wallet-connect safety: the app never holds your funds, but a malicious approval or Permit2 signature on a fake site can drain a wallet. **Never connect the burner wallet in a browser — deco's standing rule.** Use a fresh throwaway wallet for any browser DEX use.
- Rules fit: no account, no KYC, free to use — fits deco's rules. Support is email-only (no Telegram group, no Discord needed).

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
- https://support.uniswap.org/hc/en-us/articles/40074184880525-Networks-on-Uniswap (networks incl. Arc, Robinhood, Solana)
- https://www.exchangeentry.com/en/onboarding/uniswap/ (lookalike uni-swap-app.com)
- https://crypto.news/uniswap-founder-says-sbf-paid-seven-figures-for-domain/ (uniswap.com WIPO history)

---

## 2. 1inch — app.1inch.io — USE

### 1. Official domain verification — ✅ CONFIRMED
- Official domains: `1inch.io` (app at `app.1inch.io`), `1inch.com` (marketing/blog — both are official 1inch properties), `1inch.network` (community/DAO), docs at `docs.1inch.io`, help at `help.1inch.com`.
- Official X: `@1inch` (x.com/1inch); official Telegram: t.me/OneInchNetwork. 1INCH token (governance): ERC-20 `0x111111111117dc0aa78b770fa6a738034120c302`.
- CoinGecko / CoinMarketCap both link the official domains (1inch's own anti-scam guide explicitly tells users to cross-check there).
- Lookalikes / phishing — HEAVY: PhishPin's live feed lists **133 hostnames** impersonating 1inch. Named fakes from 1inch's own security blog and threat feeds: `1ihch.us`, `app.1lnch.su`, `1inchio.app`, `dapp-1inch.com`, `1inch-connect-wallet.com`, `1inch-login.com`, `1inch-com.xyz`, `1inch-extension.vercel.app`, `1inch-ext.github.io`. Lures include fake airdrops/mints and fake support DMs on Discord/X/Telegram. 1inch will never contact you first; official emails come only from `news@1inch.io`. Type `app.1inch.io` manually and bookmark it.

### 2. What it is
- DEX aggregator (not a DEX itself): scans 200+ liquidity sources across many DEXs and splits your trade across them to find the best price with lowest slippage. Founded May 2019 by Sergej Kunz and Anton Bukov at ETHNewYork; $300B+ cumulative volume.
- Features: Classic Swap, **Fusion** (intent-based, gasless, MEV-protected swaps), **Fusion+** (cross-chain swaps without a bridge, incl. Solana ↔ EVM since Aug 2025), limit orders (Limit Order Protocol), a non-custodial mobile wallet (1inch Wallet, Android via Google Play, publisher Degensoft Ltd), developer APIs (Swap API, Fusion API), and Aqua (shared liquidity platform). New in 2026: Trade mode/Terminal, MCP server for AI agents, RWA/tokenized-stock swaps.
- Chains (live homepage + help center): 18+ — Ethereum, BNB Chain, Polygon, Optimism, Arbitrum, Gnosis, Avalanche, zkSync Era, Base, Linea, Unichain, Sonic, **Solana**, **Robinhood Chain** (added 1 Jul 2026, launch partner), Monad, Cronos, HyperEVM, **Arc** (added 16 Sep 2026). **No testnet support** — the API and dApp are mainnet-only (confirmed by multiple builder reports: "1inch API doesn't support testnets — they only provide real quotes on mainnet").

### 3. Relevance to deco — HIGH for mainnet, zero for testnet
- Chains it touches: Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Arc mainnet**, **Robinhood Chain mainnet**, **Solana mainnet**. It does NOT touch any testnet (no Sepolia, Hoodi, Base Sepolia, Arbitrum/OP Sepolia, Amoy, Arc/Robinhood testnets), nor LitVM, Velana, Bitcoin, or TRON.
- Tokens: DECO/DM/DNFT are testnet-only, so 1inch can't trade them. BUT — 1inch is a **launch partner on Robinhood Chain** and supports **RWA/tokenized-stock swaps** there (Robinhood Stock Tokens, 24/5 trading) plus Ondo/xStocks/Maple on Ethereum/BNB and Coinbase tokenized stocks on Base. That's directly relevant to deco's interest in Robinhood stock tokens. 1inch also supports Solana mainnet swaps (1M+ Solana tokens, Phantom/Trust Wallet) — relevant if he ever trades SPL tokens.
- vs his wallet app: his app swaps via Uniswap V3 on 5 chains. 1inch aggregates Uniswap + many other venues, so for the same pair it can beat a Uniswap-only route — worth comparing quotes before a mainnet swap. The 1inch Wallet app is a credible alternative mobile wallet with built-in aggregated swaps.
- Builder angle: the Swap API is a documented, pay-per-call (USDC) API — a possible future integration for his own tools, but it's a paid API, so it sits outside his free-only rule for now.

### 4. Risks / caveats
- Fees: no 1inch swap fee; you pay pool fees (typically 0.05%–0.30%) + gas. Fusion swaps can be gasless. One review notes a possible infrastructure fee up to 0.05% on stablecoins / 0.30% on other pairs — check the quote screen before confirming.
- Slippage / MEV: the aggregator's whole point is minimizing slippage by splitting orders; Fusion/Fusion+ add MEV protection. Classic Swap mode has the same sandwich exposure as any AMM trade — prefer Fusion when available.
- Security incidents (know the record): Oct 2024 web-dApp incident; Mar 2025 obsolete Fusion v1 contract; **May 2026 — an outdated Fusion v2 contract was exploited for ~$15M from resolvers** (not user wallets); the attacker kept a bounty and returned the rest. No breach of the 1inch Wallet app itself has been reported; a wallet bug bounty up to $100,000 runs on Immunefi. Co-founder Anton Bukov left the project in July 2026.
- Fake tokens: same rule as everywhere — verify contract addresses; the wallet app warns about suspicious tokens.
- Jurisdiction: RWA/stock-token swaps are **not available in the US, UK, Canada, Singapore, UAE, Switzerland, or OFAC-sanctioned countries** — Indonesia is not on the excluded list, but availability varies by asset and issuer.
- Rules fit: no account, no KYC, free to use — fits. Has an official Discord (discord.gg/1inch) and Telegram; deco doesn't need either — the app works without them. **Never connect the burner wallet in a browser.**
- Mainnet-only = real money only. There is no free testnet mode on 1inch, so every swap here is real funds — needs his go-ahead per his mainnet rule.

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
- https://www.phishpin.com/phishing/1inch (133 impersonating hostnames)
- https://pressecho360.com/1inch-integrates-robinhood-chain-at-launch-expanding-liquidity-access-across-tokenized-assets/ (1 Jul 2026 launch partner)
- https://en.wikipedia.org/wiki/1inch (May 2026 Fusion v2 exploit, Bukov departure)
- https://hackathonprojects.dev/project/swapsage-ai-oracle (1inch API is mainnet-only, no testnets)

---

## 3. Sushi — sushi.com — WATCH

### 1. Official domain verification — ✅ CONFIRMED
- Official site: `sushi.com` (app at `sushi.com/swap`); docs at `docs.sushi.com`; blog at `sushi.com/blog`; forum at `forum.sushi.com`.
- Official X: `@sushiswap` — confirmed across CoinGecko-linked profiles and multiple independent sources.
- CoinGecko: SUSHI coin page verified live (contract `0x6b3595068778dd592e39a122f4f5a5cf09c90fe2`, ~$0.154, ~$44M market cap, rank #443); CoinGecko also lists SushiSwap exchange pages per chain (Ethereum, Base, Arbitrum, Polygon, Scroll, Filecoin, Robinhood, xDai) all pointing at sushi.com. Multiple sources (Bitget, BTCC, Coinpedia) list `https://www.sushi.com/` as the official website.
- Lookalikes / phishing — HEAVY: PhishPin's live feed lists **275 hostnames** impersonating SushiSwap (more reported hosts than 96% of tracked brands; top TLDs .dev/.com/.buzz/.lol). Confirmed scam domains from PhishDestroy: `rei-sushi.cfd` (brand impersonation, taken offline), `akas.sushistakes.us` and `aioz.sushistakes.info` (fake "staking" pages, Angel Drainer kit), `*.sushiswap.onl` subdomains (fake swap/earn pages). The `.onl` and `sushistakes.*` patterns are the ones to watch. Only `sushi.com` is real — bookmark it, never follow swap/staking links from DMs.

### 2. What it is
- Multi-chain DEX + AMM, launched Aug 2020 as a Uniswap v2 fork by pseudonymous "Chef Nomi" (who briefly exited with dev funds, then returned them); now run by Sushi Labs, led by Jared Grey ("Head Chef") since 2022; governed by the Sushi DAO via SUSHI/xSUSHI.
- Features: swaps (v2 AMM + v3 concentrated liquidity), Route Processor 7 routing engine (aggregates other DEXs' liquidity on-chain, added Maverick V2 + Fluid sources May 2025, native fee-on-transfer token support), **SushiXSwap** cross-chain swaps (14+ chains, bridging in the background), liquidity provision + yield farming (Onsen), staking (xSUSHI earns a share of fees; monthly buybacks started Oct 2026), **Sushi Launch** token-launch tool (on Robinhood Chain since Aug 2026), and new Sushi Labs products in the pipeline (Wara for Solana, Susa perps, Kubo, Blade AMM).
- Chains: 40+ — the widest coverage of any major DEX — incl. Ethereum, Arbitrum, Optimism, Base, Polygon, BNB Chain, Avalanche, Fantom, Scroll, Blast, Katana, **Solana** (via Jupiter integration, since Feb 2026), **Robinhood Chain** (Sushi v3 live there), and Stellar routes added in 2026. **No testnet support found** and no Arc deployment found — mainnet only as far as any source shows.

### 3. Relevance to deco — LOW-MEDIUM, niche
- Chains it touches: Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche, **Robinhood Chain mainnet**, Solana mainnet. It does NOT touch: any testnet (Sepolia, Hoodi, Base Sepolia, Amoy, etc.), Arc (mainnet or testnet), LitVM, Velana, Bitcoin, TRON.
- Tokens: DECO/DM/DNFT are testnet-only, so Sushi can't trade them. No Arc deployment means it can't touch his Circle wallet's chain either.
- Where it could matter: (a) **Robinhood Chain** — Sushi v3 is genuinely live there ($3.3M TVL, ~$148M 30-day volume per DefiLlama via Flexe.io; CoinGecko's Sushiswap V3 (Robinhood) page showed $5.13M 24h volume) and **Sushi Launch** lets anyone create tokens paired with RWAs on Robinhood Chain — a builder-relevant tool for his token-launch ambitions; (b) any smaller chain where Sushi is the only established venue; (c) Solana swaps via Jupiter as an alternative route.
- vs Uniswap/1inch: on every chain deco uses, Uniswap or 1inch has deeper liquidity and better pricing. Sushi's edge is breadth, not depth — and breadth doesn't help deco because his chains are all covered by the other two.

### 4. Risks / caveats
- Fees: v3 tiers 0.01%–1.00% per pool; v2 pools 0.3% (0.25% to LPs, 0.05% to protocol/xSUSHI). Plus network gas. No separate interface fee found.
- Slippage / thin liquidity — the big one: liquidity has drifted to Uniswap on most chains; many Sushi pools are thin, so price impact on anything but tiny trades can be bad. Volume/TVL ratio is weak (~8.2x monthly). **Always check the pool depth and quoted price impact before swapping.** No built-in MEV protection comparable to UniswapX/1inch Fusion.
- Security history: **April 2023 — RouteProcessor2 bug, ~$3.3M taken** from users who had approved the contract; assets were recovered, the compromised contract removed, users told to revoke approvals. An ongoing Pashov audit partnership (since Aug 2025) provides continuous review. The project has also been through repeated leadership turmoil and treasury disputes — governance risk, not a direct swap risk.
- Token risk: SUSHI is down ~99.3% from its $23.38 ATH (now ~$0.15, rank #443) — the token is not the point here, but it signals a protocol in long decline vs its rivals.
- Fake tokens: same as everywhere — verify contract addresses; Sushi itself advertises "hidden gems unavailable on other exchanges," which is exactly where fake-token risk lives.
- Rules fit: no account, no KYC, free — fits. Community support is forum/Discord-based; deco doesn't need it. **Never connect the burner wallet in a browser.**
- Mainnet-only = real money only, like 1inch.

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
- https://flexe.io/blog/uniswap-v3-clones/ (Sushi v3 TVL $37.6M, Robinhood Chain $3.3M TVL / $147.8M 30d volume, fee tiers)
- https://www.phishpin.com/phishing/sushiswap (275 impersonating hostnames)
- https://phishdestroy.io/domain/aioz.sushistakes.info/ (Angel Drainer impersonation)
- https://phishdestroy.io/domain/colend.sushiswap.onl/ (sushiswap.onl phishing)

---

## 4. KyberSwap — kyberswap.com — WATCH

### 1. Official domain verification — ✅ CONFIRMED
- Official domain is `kyberswap.com`. Verified live: the site's own about page opened successfully and shows the KyberSwap product (70+ DEXs, 27+ chains, 20,000+ tokens, KNC token info, chain logos incl. Robinhood and Arc).
- Cross-checks: official X **@kybernetwork** (x.com/kybernetwork), official Telegram t.me/kybernetwork / t.me/officialkybernetwork; official docs **docs.kyberswap.com**; parent project site kyber.network; CoinGecko KNC page lists kyberswap.com; CoinMarketCap kyber-network-crystal-v2; GitHub github.com/KyberNetwork (interface repo public); ScamAdviser: domain registered 2018-08-19, "seems legit and safe to use".
- ⚠️ Known phishing / lookalike domains (do NOT use): `kyberwsap.cc` — typosquat ("wsap" = transposed "swap"), was the **#1 Bing result** for "kyberswap" in March 2026; gate domain for a wallet drainer hosted at `app.kyberwsap.info` (documented by Hostile Infra, March 2026). `app.kyberwsap.bond` and `kyberswap-kyber-swap.com` — reported as phishing in uBlockOrigin/uAssets issue #31086. `kyberswap.co` — ScamAdviser trust score 5/100, flagged as possible malware by Gridinsoft / DNSFilter. Fake airdrop emails from `airdrop@kyber.network` — warned about by Kyber's own Telegram channel. KyberSwap's own help center warns scammers buy Google Ads impersonating KyberSwap.com — **never click a search ad; type the URL or use a bookmark.**

### 2. What it is
- DEX aggregator + liquidity platform (not a single-pool DEX). Its Aggregator routes a swap across **650+ liquidity sources / 70+ DEXs** on **27+ chains** (homepage; docs/blog variously say 17–21 chains — coverage keeps growing), splitting orders across venues for the best rate.
- Chains supported (mainnet, EVM): Ethereum, BNB Chain, Base, Arbitrum, Optimism, Polygon, Avalanche, Linea, Scroll, zkSync, Mantle, Blast, Sonic, Berachain, **Robinhood Chain (chain ID 4663)** and **Arc (chain ID 5042)** — confirmed on the official homepage ("Powered by … Robinhood … Arc") and the official blog.
- Key features: **Swap (aggregator)** — best-rate routing, no KyberSwap platform fee on swaps made directly on kyberswap.com (pool fees + gas still apply); **Limit Orders**; **Stop Market** (launched Nov 2026 — stop-loss style orders, live on 9 chains incl. Ethereum, BNB, Base, Arbitrum, Optimism, Polygon, Avalanche, Robinhood Chain); **Cross-chain Swap** — supports Solana, Bitcoin and NEAR as cross-chain endpoints, and routes into Arc from Ethereum, Robinhood Chain, Base, BNB, Arbitrum, etc.; **KyberEarn** — compares LP pools across protocols (on Robinhood Chain it surfaces Uniswap v3/v4 and PancakeSwap v3 pools, incl. FairFlow pools); **KyberZap** — enter an LP position with a single token; **Smart Exit** — intent-based LP exit conditions; **Honeypot + fee-on-transfer token detection** — warning pop-ups when buying/selling tax or honeypot tokens (14 chains).
- Token: KNC (Kyber Network Crystal) — governance/utility token, ERC-20 on Ethereum, contract `0xdeFA4e8a7bcBA345F687a2f1456F5Edd9CE97202`.
- No testnet support found — all documented chains and products are mainnet. No Sepolia / Base Sepolia / Arc testnet / Amoy presence.

### 3. Relevance to deco specifically
- **The most relevant aggregator here — the only one covering Arc and Robinhood Chain.**
  - **Arc mainnet:** KyberSwap's Meta Aggregation Router V2 is deployed on Arc at `0x6131B5fae19EA4f9D964eAc0408E4408b66337b5` (same address as Ethereum). On Arc it offers Swap, Limit Orders and Cross-chain Swap — KyberSwap's own blog notes Uniswap on Arc does *not* currently offer limit orders or cross-chain swaps. Arc uses USDC as its native gas asset.
  - **Robinhood Chain mainnet:** full aggregator support; KyberEarn aggregates its pools (Uniswap v3/v4 ~90% of Robinhood DEX liquidity + PancakeSwap v3).
  - Also covers: Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain, Avalanche — i.e. every EVM mainnet in deco's list.
  - Does NOT touch: Sepolia, Hoodi, Base Sepolia, Arbitrum Sepolia, OP Sepolia, Amoy, Arc testnet, Robinhood testnet, LitVM, Velana, Bitcoin (except via cross-chain swap), Solana (except via cross-chain swap), TRON.
- His tokens: DECO + DM live on Arc/Robinhood/LitVM/Velana **testnets** — KyberSwap is mainnet-only, so it cannot trade them. If DECO/DM ever launch on Arc or Robinhood **mainnet** with liquidity in any DEX pool, KyberSwap would route to them automatically (aggregators don't need a listing — any pool with liquidity is routable).
- His wallet app: already swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon. KyberSwap would be a *better-rate alternative* on those same chains (it routes across Uniswap + everything else) and would **add swap coverage his app lacks: BNB Chain, Avalanche, Arc mainnet, Robinhood Chain mainnet**.
- His sniper: trades his own SimpleAMM pools — KyberSwap doesn't touch those. But its aggregator API (api.kyberswap.com/swap) is a public, documented API a builder could use for price discovery / route quotes.
- Bottom line: zero testnet use today; the mainnet value is real but only activates once deco funds mainnet (which needs his go-ahead).

### 4. Risks / caveats
- Nov 2023 exploit: KyberSwap Elastic (concentrated-liquidity AMM) was drained of ~**$48.8M** via a tick-boundary precision exploit. The **aggregator itself was never exploited** and traders were not drained, but LP funds were hit and compensation was only partial; Kyber cut its workforce ~50% afterwards. Elastic was wound down; the aggregator is the focus now. Audits by ChainSecurity, Omniscia, Spearbit, Hexens.
- Fees: no KyberSwap platform fee on swaps; you still pay the underlying pools' fees + network gas. Cross-chain swaps add bridge/provider fees — check the quote.
- Slippage / MEV: aggregator splitting reduces slippage vs a single pool, but thin/long-tail pairs still suffer price impact and sandwich risk, especially on Arc/Robinhood where liquidity is young. Use limit orders for size.
- Fake tokens: any token can have a pool; always paste the exact contract address, never trust a same-name search result. The built-in honeypot/tax-token warnings help but don't catch everything.
- Wallet-connect safety: non-custodial, no KYC, no account — fits deco's rules. But **NEVER connect the burner wallet**; use a fresh wallet if ever trading here. Phishing clones are aggressive (see §1) — bookmark the real domain.
- Geo-blocking: kyberswap.com + its aggregator API return HTTP 403 for BY, CU, IR, MM, RU, VE, VN. **Indonesia is NOT blocked.** Wallet screening is also applied (sanctioned addresses).
- No rule conflicts: no KYC, no Discord/Facebook/Instagram needed (it has them, but they're optional), free to use. Mainnet trades are real money — needs deco's go-ahead per his standing rule.

### 5. Steps (Android phone)
1. Install a mobile wallet that supports WalletConnect / in-app browser — MetaMask, Trust Wallet or Rabby (fresh wallet only; **never import the burner seed**).
2. Fund it with the gas asset of the chain you want (ETH for Ethereum/Base/Arbitrum/Optimism, BNB for BNB Chain, POL for Polygon, AVAX for Avalanche, **USDC for Arc** — Arc gas is paid in USDC).
3. Open Chrome on the phone, type **`kyberswap.com`** manually (or use a saved bookmark — never tap a search ad).
4. Tap **Connect Wallet** → choose your wallet → approve the connection (connection alone can't move funds).
5. Select the network (e.g. Arc or Robinhood Chain) — the wallet will prompt to add/switch to the chain if needed.
6. Pick the token pair; for an unlisted token, paste its exact contract address and double-check it against the explorer.
7. Enter the amount, review the route, price impact and minimum received; adjust slippage tolerance if needed.
8. Approve the token spend first (one transaction), then confirm the swap (second transaction). Verify both prompts in the wallet before signing.
9. For cross-chain: use **Cross-chain Swap**, pick source chain/token and destination chain/token, and review the bridge provider + total fee before confirming.

### 6. Verdict — **WATCH**
The only aggregator here covering Arc + Robinhood mainnets and every EVM mainnet deco uses — but it's mainnet-only, so there's nothing to do until he funds mainnet; bookmark it and revisit when real funds move in.

**Verified sources:**
- https://kyberswap.com/about/kyberswap (opened live 2026-11-16)
- https://blog.kyberswap.com/what-is-the-best-place-to-trade-meme-tokens-on-arc/
- https://blog.kyberswap.com/what-is-the-best-place-to-provide-liquidity-on-robinhood-chain/
- https://blog.kyberswap.com/how-to-swap-on-kyberswap-com-a-beginner-friendly-guide-to-best-rate-token-swaps/
- https://docs.eco.com/sauce-sdk/reference/protocols/kyberswap (Arc router deployment)
- https://coinmarketcap.com/currencies/kyber-network-crystal-v2/
- https://www.hostileinfra.com/blog/invisible-to-everyone (kyberwsap.cc phishing)
- https://github.com/uBlockOrigin/uAssets/issues/31086 (phishing domains)
- https://support.kyberswap.com/hc/en-us/articles/14607069401625-How-to-Report-Scam-or-Phishing-Google-Ads
- https://restricted.cp0x.com/monitor/kyberswap (geo-blocking)

---

## 5. PancakeSwap — pancakeswap.finance — WATCH

### 1. Official domain verification — ✅ CONFIRMED (with one fetch caveat)
- Official domain is `pancakeswap.finance` — confirmed by Wikipedia (Website: pancakeswap.finance, repo github.com/pancakeswap), CoinGecko/CoinMarketCap listings (official website field), the official docs at docs.pancakeswap.finance, developer docs at developer.pancakeswap.finance, and every independent review checked.
- Cross-checks: official X **@PancakeSwap** (twitter.com/pancakeswap), Reddit r/pancakeswap, Telegram community; CAKE token: BEP-20 on BNB Chain, contract `0x0e09fabb73bd3ade0a17ecc321fd13a19e81ce82` (BscScan); GitHub: github.com/pancakeswap (open-source contracts + frontend).
- ⚠️ Fetch caveat: a direct text fetch of https://pancakeswap.finance/ timed out on 2026-11-16, so the homepage itself was verified through the sources above rather than a live open. The domain's official status is not in doubt — it is corroborated by Wikipedia, CoinGecko/CMC, and the project's own docs subdomains.
- ⚠️ Known phishing / lookalike domains (do NOT use): any `.com` / `.org` / other-TLD variant — the real site is **`.finance` only**. Multiple guides warn "dozens of fake PancakeSwap sites" and fake copies in search ads. `v3-pancake.pro` and `bsc-pacnakefi.pro` ("pacnake" = transposed "pancake") surfaced in search results dressed as PancakeSwap guides — **not official domains, avoid**. No official mobile app exists — any "PancakeSwap app" in a store is fake; the only legitimate access is the website.

### 2. What it is
- Multi-chain AMM DEX — the largest DEX on BNB Chain, launched September 2020 as a Uniswap fork; now one of the top DEXs by volume overall.
- Chains supported (11 mainnet, per Nov 2026 review): BNB Chain, Ethereum, Base, Arbitrum, **Solana**, **Robinhood Chain**, Monad, Aptos, zkSync, Linea, opBNB — **plus Arc**: PancakeSwap's own developer docs list Infinity contract addresses for Arc, and the Oct 2026 governance "fee flip" switched Arc on 2026-11-12. **No Optimism, no Polygon.**
- Key features: **Swap + Smart Router** — splits/routes orders across V2, V3, StableSwap and Infinity pools, plus integrated market makers on BNB Chain/Ethereum; **Pools:** V2 (flat 0.25% fee), V3 (concentrated liquidity, tiers 0.01% / 0.05% / 0.25% / 1%), **Infinity** (launched April 2025 — hook-based, custom/dynamic fees, concentrated-liquidity + Liquidity Book pool types; live on BNB Chain and Base, contracts also on Robinhood/Arc/Sepolia); **Limit orders** — fee-earning, built on Infinity (launched Sept 2025); $50 minimum size on BNB Chain, maker earns 0.1% when filled; **Farms + staking** — stake LP tokens / CAKE (note: farm emissions ended April 2025; revenue now goes to CAKE buy-and-burn); **Perpetuals, Prediction market, Lottery, NFT marketplace, tokenized stocks** — extra products; perps/prediction/lottery are leveraged/gambling products (see Risks); **PancakeSwap X** — intent-based / Dutch-auction order fills (gasless-style swaps via solvers).
- Token: CAKE — governance + utility; ~$1.86, ~$610M market cap, ~$328M circulating, 400M max supply (Nov 2026); net deflationary since Sept 2023.
- Testnet: PancakeSwap's **developer docs list real testnet deployments** — V3 Universal Router on Sepolia (`0x6A3d58cc25a92d90Fa3a8f0f5d5e75AD01ccd7a6`), Arbitrum Sepolia, Base Sepolia, BSC testnet, Scroll Sepolia; Infinity contracts on BNB Testnet + Sepolia. The frontend changelog also added Sepolia / Base Sepolia / Arbitrum Sepolia support. **Caveat:** these are developer-facing contract deployments — no source confirmed the public web UI offers a usable testnet swap flow with liquidity, so treat testnet use as "contracts exist, UI/liquidity unverified".

### 3. Relevance to deco specifically
- Touches these of deco's chains (mainnet): BNB Chain ✅, Ethereum ✅, Base ✅, Arbitrum ✅, Solana ✅, Robinhood Chain ✅, Arc ✅. Does NOT touch: Optimism, Polygon, Amoy, Hoodi, LitVM, Velana, TRON, Bitcoin.
- **Fills a real gap in his wallet app:** his app swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon but has **no swap on BNB Chain or Avalanche**. PancakeSwap is *the* default DEX on BNB Chain — the deepest BNB liquidity anywhere. (Avalanche still uncovered by all three sites' swap UIs except KyberSwap's aggregator.)
- Robinhood Chain + Arc: PancakeSwap v3 pools exist on Robinhood Chain (surfaced by KyberEarn) and Infinity contracts are deployed on Arc — but for these two chains KyberSwap's aggregator routes across PancakeSwap *plus* Uniswap, so KyberSwap is the better front door there.
- Solana: PancakeSwap runs on Solana mainnet too (v3 tiers 0.01%–4%) — a second Solana DEX option alongside whatever his app uses. But his Solana activity is devnet-focused; mainnet SOL swaps are real money.
- Testnet angle: the Sepolia / Arbitrum Sepolia / Base Sepolia / BSC-testnet router deployments are the most testnet-friendly of the three sites — but with no confirmed public UI or testnet liquidity, this is a builder lead (e.g. deploy a DECO pool against a testnet router via script) rather than something deco can tap on his phone today.
- His tokens: DECO/DM/DNFT are on Arc/Robinhood/LitVM/Velana testnets — not tradeable on PancakeSwap's mainnet UI. If DECO/DM ever go to BNB Chain mainnet, PancakeSwap would be the natural home (deepest BNB liquidity, permissionless pool creation).
- His sniper: unrelated — it trades his own SimpleAMM pools.

### 4. Risks / caveats
- Fees: V2 0.25% flat; V3 0.01–1% by tier; Infinity custom/dynamic (static CLAMM fees technically capped at 100%, LBAMM at 10% — caps, not defaults; always read the pool's fee before swapping). No separate interface fee. Multi-hop routes charge a fee per hop. Gas is separate and cheap on BNB Chain (well under a cent; 0.05 gwei min gas price).
- Slippage / MEV: BNB Chain is notorious for sandwich bots and sniper bots on new/low-liquidity pairs. Keep slippage tight (0.5–1% default), avoid large trades on thin pairs, and never ape a just-launched token.
- Fake-token risk — HIGH on BNB Chain: anyone can create a token and pool with any name/ticker. Countless scam/honeypot tokens impersonate real projects. Only swap by pasting the verified contract address from BscScan/CoinGecko; never trust the token search list on name alone.
- Perps / Prediction / Lottery: leveraged and gambling products — easy ways to lose money fast. Not part of any sensible plan; skip them.
- Wallet-connect safety: non-custodial, no registration, no KYC — fits deco's rules. **NEVER connect the burner wallet.** Note BNB Chain runs on 21 active validators and has been halted before — it trades decentralisation for speed.
- Security record: audited by CertiK, PeckShield, SlowMist; no core-contract exploit on the scale of Kyber's Elastic incident in the sources checked. Not licensed/regulated; team is anonymous (founded 2020 by anonymous developers).
- No rule conflicts: free, no KYC, no Discord/Facebook/Instagram needed. Mainnet = real money, needs his go-ahead.

### 5. Steps (Android phone)
1. Install MetaMask or Trust Wallet (fresh wallet; **never import the burner seed**).
2. Fund it with the chain's gas asset — **BNB for BNB Chain** (buy/withdraw BNB on BNB Smart Chain network from an exchange, or bridge), ETH for Ethereum/Base/Arbitrum, SOL for Solana.
3. Open Chrome, type **`pancakeswap.finance`** manually (bookmark it; never click search ads; there is no official app).
4. Tap **Connect Wallet** → pick your wallet → approve. (Connection alone can't move funds.)
5. Select the network at the top (e.g. BNB Chain) and confirm the wallet switches.
6. Choose the token pair — for anything not in the default list, paste the exact contract address from BscScan/CoinGecko and verify the token details.
7. Enter the amount; review the route, fee tier, price impact and minimum received; set slippage (default 0.5%).
8. Approve the token (first transaction), then confirm the swap (second transaction). Check every prompt in the wallet before signing.
9. Limit orders: open the Limit tab, set target price + amount (min $50 on BNB Chain), and confirm — the order earns 0.1% if filled.

### 6. Verdict — **WATCH**
The default DEX for BNB Chain — the one mainnet gap in deco's wallet app — plus Solana, Robinhood and Arc coverage and real testnet contracts; but mainnet-only in practice and BNB Chain is the highest fake-token-risk venue of the three, so it stays on watch until mainnet is funded.

**Verified sources:**
- https://en.wikipedia.org/wiki/PancakeSwap (official website field)
- https://blockchainreporter.net/pancakeswap-review/ (fees, chains, CAKE, Infinity — updated 2026-11-04)
- https://dexsheet.com/pancakeswap/ (11 chains, fee flip incl. Arc — checked 2026-11-13)
- https://dexwatch.com/guides/best-dex-on-bnb-chain/ (fees, audits, gas)
- https://developer.pancakeswap.finance/contracts/universal-router/addresses (testnet routers)
- https://developer.pancakeswap.finance/contracts/infinity/resources/addresses (Infinity on Arc/Robinhood/Sepolia)
- https://www.chainsec.io/pancakeswap-mobile-app (no official app)
- Note: direct fetch of https://pancakeswap.finance/ timed out 2026-11-16; official status corroborated by the sources above.

---

## 6. QuickSwap — dapp.quickswap.exchange — SKIP

### 1. Official domain verification — ✅ CONFIRMED
- Official app is `dapp.quickswap.exchange` (the marketing site is quickswap.exchange, which routes to the dapp). Verified live: a text fetch of https://dapp.quickswap.exchange returned the page titled "Swap Tokens on Polygon & Base | QuickSwap" (body is JS-rendered, so only the title/shell text was readable — normal for a React dapp).
- Cross-checks: official X **@QuickswapDEX** (x.com/QuickswapDEX), official Telegram t.me/QuickSwapDEX; official docs **docs.quickswap.exchange**; GitHub github.com/QuickSwap (interface-v2 public); analytics info.quickswap.exchange; CoinGecko exchange page coingecko.com/en/exchanges/quickswap; CoinMarketCap coinmarketcap.com/exchanges/quickswap/ — both list quickswap.exchange as the official website. QUICK token contract: `0xd2ba23de8a19316a638dc1e7a9adda1d74233368` (Ethereum/Polygon).
- ⚠️ Known phishing / lookalike domains (do NOT use): `connect-layer3[.]com` — documented fake QuickSwap site (PCRisk, Dec 2025) built to imitate dapp.quickswap.exchange and steal crypto via wallet connect. `quikcswap.cc` ("quikc" = transposed "quick") — typosquat-style clone site surfacing in search results, dressed as QuickSwap; **not official, avoid**. `quick-swap.co` — third-party site using the QuickSwap name; not the official domain. General rule from the community: find the QuickSwap link via CoinGecko, not via a Google search, to dodge scam clones.

### 2. What it is
- AMM DEX, Polygon-native — launched 2020/2021 as a Uniswap V2 fork on Polygon (then Matic); long the flagship DEX of the Polygon ecosystem, now the hub of the "DragonFi" suite.
- Chains supported (mainnet, EVM): Polygon PoS (home chain), Base, Polygon zkEVM, Manta Pacific, Immutable zkEVM, Soneium, X Layer, Somnia (+ Dogechain historically). **No Ethereum, BNB, Arbitrum, Optimism, Avalanche, Solana, Arc, Robinhood.**
- Key features: **Swaps** — V2 pools (0.3% flat fee) and V3 concentrated-liquidity pools (Algebra-based, **dynamic fees** that adjust with volatility — no fixed tiers); **Liquidity provision + farming** — stake LP tokens in farms to earn QUICK on top of trading fees; **Dragon's Lair** — stake QUICK to earn a share of protocol revenue; **QuickPerps** — decentralised perpetuals exchange on Polygon zkEVM (leveraged trading); **Gaming Hub** and fiat on-ramps. Gas on Polygon is paid in **POL** (MATIC auto-converted to POL).
- Token: QUICK — governance + fee-sharing. ⚠️ There are **two QUICKs**: the original token ("QUICK [OLD]") and "New QUICK" after a **1:1000 split in 2022** — check which one a listing/pool refers to before touching it. QUICK is near all-time lows (~$0.006–0.008 mid-2026) with weak value capture.
- Testnet: no Amoy or any current testnet support found. The only testnet reference is the old Hummingbot connector listing Polygon **Mumbai** (deprecated testnet, shut down) — effectively **no testnet presence**.

### 3. Relevance to deco specifically
- **Touches only 2 of deco's chains — Polygon mainnet and Base mainnet.** Both are already covered by Uniswap V3 swaps in his wallet app, and Uniswap is the deeper venue for Polygon majors (QuickSwap is secondary to Uniswap on Polygon majors per a Nov 2026 review). **No unique chain coverage at all.**
- Does NOT touch: Ethereum, Sepolia, Hoodi, Arbitrum (+Sepolia), Optimism (+Sepolia), BNB Chain, Avalanche, Arc (testnet or mainnet), Robinhood Chain (testnet or mainnet), LitVM, Velana, Amoy, Bitcoin, Solana, TRON.
- His tokens: DECO/DM/DNFT are not on Polygon or Base mainnet — nothing to trade here. No testnet, so no free-play use either.
- His sniper: unrelated — it trades his own SimpleAMM pools.
- Polygon activity has declined as other L2s grew — check price impact on anything sizeable; thin pools are common now.
- Bottom line: everything QuickSwap offers on deco's chains, his wallet app already does via Uniswap V3 — with deeper liquidity. There is no gap it fills.

### 4. Risks / caveats
- Fees: V2 0.3% per swap (to LPs, pro-rata); V3 dynamic fees (0.01%–1% range, volatility-driven). Polygon gas is near-zero (fractions of a cent in POL).
- Slippage / MEV: declining Polygon liquidity means higher price impact on sizeable trades; long-tail Polygon pairs are thin and sandwich-prone.
- Fake-token risk: permissionless listing like every AMM — verify contract addresses via Polygonscan/CoinGecko; never trust name/ticker alone.
- QUICK token confusion: old vs new QUICK (1:1000 split) — easy to buy the wrong one; the token itself has near-zero value capture and is not something to hold.
- QuickPerps: leveraged perpetuals — high-risk product; skip.
- Security record: no core-contract exploit on record (audited by CertiK and Hacken per project materials); governance by QUICK holders. ToS lists a long set of restricted jurisdictions in writing, but no technical geo-block was found (rating A on the cp0x restriction monitor).
- Wallet-connect safety: non-custodial, no account, no KYC — fits deco's rules. **NEVER connect the burner wallet.** Phishing clones exist (see §1).
- No rule conflicts: free, no KYC, no Discord/Facebook/Instagram needed. Mainnet = real money, needs his go-ahead.

### 5. Steps (Android phone)
1. Install MetaMask or Trust Wallet (fresh wallet; **never import the burner seed**).
2. Fund it with **POL** for Polygon gas (or ETH for Base gas) — a tiny amount goes a long way on Polygon.
3. Open Chrome, type **`dapp.quickswap.exchange`** manually (bookmark it; never click search ads or links from random Telegram messages).
4. Tap **Connect Wallet** → pick your wallet → approve.
5. Select the network (Polygon or Base) and confirm the wallet switches.
6. Choose the token pair — paste the exact contract address from Polygonscan/CoinGecko for anything unlisted.
7. Enter the amount; check the route, fee and price impact (watch for thin-pool warnings).
8. Approve the token, then confirm the swap; verify both prompts in the wallet before signing.

### 6. Verdict — **SKIP**
Polygon + Base only — both already covered by Uniswap V3 in deco's wallet app with deeper liquidity — no testnet, no Arc/Robinhood/BNB/Solana, and declining Polygon activity; nothing here he doesn't already have.

**Verified sources:**
- https://dapp.quickswap.exchange (opened live 2026-11-16 — title confirmed; body JS-rendered)
- https://www.pcrisk.com/removal-guides/34666-fake-polygon-quickswap-website-scam (connect-layer3[.]com fake site; confirms real domain)
- https://pi.cp0x.com/restricted/quickswap (official app, chains, no geo-block)
- https://nansen.ai/post/what-is-quickswap (chains, fees)
- https://docs.eco.com/sauce-sdk/reference/protocols/quickswap (V2/V3 contracts on Polygon)
- https://hummingbot.org/exchanges/gateway/quickswap/ (website, CoinGecko/CMC links, 0.3% fee)
- https://www.traderindicators.net/crypto/dex/quickswap (no core exploit, secondary to Uniswap)

---

## 7. Matcha — matcha.xyz — WATCH

### 1. Official domain verification — ✅ CONFIRMED
- Official domain is `matcha.xyz`. Confirmed by: **CoinGecko** — lists `matcha.xyz` as the website on its Matcha exchange pages (Optimism, BSC, Avalanche, etc.), opened live 2026-11-16. CoinGecko's own description: "Matcha is a DEX aggregator, built by 0x." **0x.org** — 0x (the builder) links matcha.xyz as its consumer product. **Scamadviser** — rates matcha.xyz "very likely not a scam but legit and reliable", Tranco top-20 popularity.
- Official X: Matcha's X account is linked from CoinGecko's Matcha pages, but **the exact handle was not confirmed from any fetched source** — do NOT trust a handle from memory or search ads. Verify it from the footer of matcha.xyz or from 0x's official X before following/interacting.
- Lookalike / phishing risk: phishing clones of Matcha are a persistent problem across DeFi front ends (DEXTools guide warns to bookmark the real site and avoid links from social media or search ads). One suspicious lookalike domain surfaced in research: **`matcha-dex.xyz`** — NOT official, do not use. Type `matcha.xyz` yourself; never click a Matcha link from an ad, DM, or search result.
- Fetch note: `matcha.xyz` opened, but the text fetch returned a stale crawl (2026-05-21) and the page is JS-heavy, so most content was empty tables. Matcha facts below are cross-checked against CoinGecko (opened live 2026-11-16), the DEXTools 2026 guide, Swappas, Blockworks, and Stablecoin Insider.

### 2. What it is
- DEX aggregator (not a DEX with its own pools) built by **0x Labs** (founders Will Warren and Amir Bandeali, 0x Protocol since 2017; Matcha launched 2020, San Francisco).
- Routes swaps across **100+ liquidity sources** (Uniswap, Curve, Balancer, 0x RFQ market makers like Wintermute/GSR, etc.) and **9M+ tokens** on **16–17 EVM chains**: Ethereum, Polygon, BNB Smart Chain, Avalanche, Optimism, Arbitrum, Base, Fantom, Linea, Scroll, Mantle, zkSync Era, Blast, Mode, Celo, Polygon zkEVM.
- Features: swaps, limit orders, cross-chain trades, token discovery/charts, **Matcha Auto** (premium mode: gasless swaps, MEV protection, gas bundled into the trade), RFQ quotes from professional market makers, Settler smart router (MEV-resistant, launched 2024).
- Non-custodial: Matcha never holds funds; settlement is on-chain via 0x contracts. No account, no email, no KYC.
- Scale claimed: $62B+ enabled, 3.5M+ trades (CoinGecko); ~$9–10B/month routed by the 0x aggregator per DefiLlama (Oct 2026).

### 3. Relevance to deco specifically
- Touches his EVM mainnets only: Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche — all supported. **No testnets at all** (no Sepolia, Hoodi, Base Sepolia, Arbitrum Sepolia, OP Sepolia, Polygon Amoy, Arc, Robinhood Chain, LitVM, or Velana). Matcha is mainnet-only, so there is no free testnet play here.
- His tokens: DECO + DM are ERC-20s on **Arc / Robinhood / LitVM / Velana testnets** — none of those chains are on Matcha, so his tokens cannot be traded there. DNFT likewise untouched.
- Overlap with what he already has: his wallet app already swaps via Uniswap V3 on Ethereum / Base / Arbitrum / Optimism / Polygon. Matcha would add: aggregation across 100+ sources (potentially better prices than Uniswap alone), **limit orders**, and **MEV-protected Auto mode**. It does not add any new chain he lacks.
- No Solana / BTC / TRON — EVM only.
- Bottom line: a mainnet-only upgrade path for his EVM swaps, not a testnet tool.

### 4. Risks / caveats
- Fees — read the fine print: the front page advertises "zero fees", but Matcha's own help centre documents a **0.25% taker fee on most pairs** (stablecoin-to-stablecoin: 0%; stablecoin cross-chain: 0.04%; other cross-chain: 0.4%; limit orders on stable pairs: 0.02%). CoinGecko also notes "0.25bps on some trade modes and monetizable pairs" — the 0.25% figure is the one multiple sources confirm for normal swaps. On top of that, **Matcha captures trade surplus**: if execution beats the quote, you get the quoted amount and Matcha keeps the extra.
- MEV / sandwich risk: partial protection only. RFQ routes and Matcha Auto mode are MEV-protected; standard mempool swaps are still sandwichable. One Base-focused comparison rates Matcha's MEV protection "Partial (RFQ only)" and notes it does not return surplus.
- Fake-token risk: 9M+ indexed tokens means endless fakes. Always verify a token by contract address against a reliable source, never by ticker. Watch for address-poisoning.
- Wallet-connect safety: needs a wallet connect (MetaMask / Coinbase Wallet / WalletConnect). **Never connect the burner wallet.** Use a fresh wallet if ever used on mainnet.
- Rules fit: no KYC, no account, free to browse — fits deco's rules. But the front end is **not open source**, and programmatic access via the 0x Swap API needs an account + metered API key (not free-tier friendly for heavy use).
- Mainnet = real money. Every swap here costs real gas + real fees. No testnet mode to practice in.

### 5. Steps (Android phone)
1. Open Chrome, type `matcha.xyz` manually (do not follow links). Bookmark it.
2. Tap **Connect Wallet** → choose MetaMask or Coinbase Wallet (mobile app, via WalletConnect/deep link). Use a **fresh wallet, never the burner**.
3. Select the network (e.g. Base, Arbitrum, Optimism) and the token pair.
4. Review the quote: check the fee shown, the minimum received, and the price impact. Toggle **Matcha Auto** on for MEV protection / gasless execution if offered.
5. Approve the token spend if prompted (first time per token), then confirm the swap in the wallet app.
6. Verify the transaction on the chain's explorer afterwards.

### 6. Verdict — **WATCH**
Legit, battle-tested aggregator, but mainnet-only and largely redundant with the Uniswap V3 swaps already in his wallet app — revisit when he wants limit orders or better-routed mainnet EVM swaps.

**Verified sources:**
- https://matcha.xyz/ (opened; stale JS-heavy crawl, title confirmed)
- https://www.coingecko.com/en/exchanges/matcha-optimism (opened live 2026-11-16)
- https://www.coingecko.com/en/exchanges/matcha-bsc
- https://news.dextools.io/article/what-is-matcha-dex-aggregator-0x-trading-guide-2026
- https://www.swappas.org/service/matcha.html
- https://stablecoininsider.org/best-stablecoin-aggregators/
- https://www.scamadviser.com/check-website/matcha.xyz
- https://app.blockworks.com/report/matcha-q2-2024-brief
- https://www.orkidlabs.com/blog/best-dex-aggregator-for-base-2026

---

## 8. Jupiter — jup.ag — USE (with care)

### 1. Official domain verification — ✅ CONFIRMED
- Official domain is `jup.ag`. Confirmed by: **CoinGecko / HTX / Phantom / AltcoinView** — all list `https://jup.ag/` as Jupiter's official website; JUP mint `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN` cross-verified on Solscan. **Official X: @JupiterExchange** (confirmed via Phantom's JUP page: "The official channels are jup.ag and @JupiterExchange on X"). Mobile app X: @jup_mobile. Official docs: docs.jup.ag / station.jup.ag; API at api.jup.ag; blog at blog.jup.ag. Homepage opened live 2026-11-16 15:05 UTC: "Jupiter: The Home of Onchain Finance" — Spot, Prediction Markets, Perps, Lend Vaults, Multiply, Send.
- Lookalike / phishing risk — ACTIVE SCAMS: **Fake "Jupuary" airdrop claim pages** (e.g. `jupuaryevent.live`) that drain wallets on connect — documented by MalwareTips (Aug 2026). Real Jupiter airdrop claims happen only on jup.ag itself. **Fake `$CJUP` dust tokens** airdropped to Solana wallets with a claim URL in the token name/metadata — the claim page is a drainer. Never interact with unsolicited tokens. **Google Play name collision:** "Jupiter: Cards, UPI, Banking" (by Amica Financial, India) is a completely different fintech company — not Jupiter Exchange. The real app is "Jupiter Mobile – Solana Wallet" by **Raccoon Labs**, package `ag.jup.jupiter.android`. Copycat JUP tokens circulate — always verify the mint `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN`.

### 2. What it is
- Solana-only DEX aggregator + DeFi superapp. Launched October 2021 by pseudonymous founder "Meow" + Siong Ong. Dominant on Solana: ~95% of aggregator market share, >50% of all Solana DEX volume (Nansen/CoinStats, 2026).
- Features: swap aggregation across all major Solana venues (Raydium, Orca, Meteora, Phoenix, etc.) via the Metis / Ultra V3 routing engine (Iris algorithm); **limit orders**; **DCA / recurring buys**; **perpetuals up to 250x leverage**; **Jupiter Lend** (lending/borrowing, launched Aug 2025); **prediction markets** (Polymarket integration, Feb 2026); **JupUSD** stablecoin (Jan 2026); portfolio tracker (300+ protocols); **Jupiter Send** (send crypto as a link); token discovery; onchain stocks.
- JUP token: governance token of the Jupiter DAO. Launched by airdrop 31 Jan 2024 (ATH $2.00); supply now capped at 6.86B (mint + freeze authority removed); ~$0.21–0.26, ~$700–850M market cap, rank ~#51–88 (Nov 2026). DAO votes paused since 20 Jun 2025.
- Non-custodial, open-source protocol. No account, no registration, no KYC. TVL across products >$2B (2026).
- **Jupiter Mobile app** (official, by Raccoon Labs): on Google Play since Nov 2024, ~720K installs, 4.0★, v3.26 (Nov 2026). Self-custody wallet + trading in one app.

### 3. Relevance to deco specifically
- Touches Solana only — his Solana mainnet + devnet. No EVM, no BTC, no TRON.
- Devnet: Jupiter's API works on devnet (Hummingbot connector lists `mainnet-beta` + `devnet`; devnet quote API is the same endpoint), but devnet liquidity is thin — routing is limited and mostly useful for testing, not real trading. The web UI at jup.ag is mainnet-focused. His devnet SOL (0.025 from the ZalalenA faucet) is test money, so devnet swaps are free play — but expect few/empty routes.
- His tokens: DECO + DM are EVM ERC-20s on testnets — **not on Solana, not tradeable on Jupiter**. DNFT likewise. No overlap.
- **Fills a gap in his wallet app:** his app swaps EVM chains via Uniswap V3 but has **no Solana swap**. Jupiter (web or mobile app, or its API) is the natural Solana swap venue when he does mainnet Solana. ~60% of Jupiter's routed volume hits Raydium pools, so using Jupiter also means using Raydium liquidity.
- Perps / Lend / prediction markets: real-money leveraged products — outside his free-play scope; ignore unless he explicitly wants them later.
- JUP token: he holds none; not a recommendation. JUP is down ~93% from its 2024 ATH.

### 4. Risks / caveats
- Fees: Jupiter itself charges **no protocol fee on basic swaps** — you pay only network fees + the underlying pool fees (typically 0.25–0.3%). Ultra mode / specific products may differ; check the current fee schedule before trading.
- MEV / sandwich risk: Solana has no public mempool, but sandwiching still happens (e.g. via Jito bundles). Jupiter's Ultra API has built-in MEV protection; standard swaps are exposed. Keep slippage tight (default 0.5–1%).
- Fake-token risk — HIGH on Solana: scam/meme tokens are everywhere. Jupiter flags mint authority, freeze authority, and low liquidity — do not click through those warnings without understanding them. Always verify a mint address on Solscan. Never touch unsolicited dust tokens (see $CJUP scam above).
- Wallet-connect safety: needs a Solana wallet connect (Phantom, Solflare, Backpack, Jupiter Mobile). **Never connect the burner wallet in a browser.** Use a fresh wallet; Jupiter Mobile creates its own self-custody wallet on-device.
- Audit status: at least one independent review (Nov 2026) could not confirm a full-scope independent audit of the whole product ecosystem — treat as unconfirmed, not as audited.
- Rules fit: no KYC, no account, free — fits deco's rules. Perps (250x leverage) and prediction markets are real-money gambling-adjacent products — skip.
- US geo-restrictions are reported for some Jupiter features — not relevant to deco (Indonesia).

### 5. Steps (Android phone)
**Option A — Jupiter Mobile app (easiest):**
1. Open Google Play, search "Jupiter Mobile – Solana Wallet". Verify publisher **Raccoon Labs** and package `ag.jup.jupiter.android` (NOT the Indian banking app "Jupiter"). Install.
2. Create a **new wallet** in the app (fresh — never import the burner seed). Write the recovery phrase down offline; there is no cloud backup.
3. Fund it with a small amount of SOL for fees (mainnet = real money — only with his go-ahead).
4. Use the Swap tab: pick SOL → USDC (or any SPL token), check the route/price impact, confirm.
**Option B — web:**
1. In Chrome, type `jup.ag` manually and bookmark it.
2. Connect Phantom or Solflare (mobile app via deep link) — fresh wallet only.
3. Swap, set a limit order, or set up DCA from the menus. Verify every token by mint address.

### 6. Verdict — **USE** (with care)
The default Solana swap venue — free, no KYC, official Android app — but mainnet only in practice, so real money: fresh wallet only, never the burner, verify every mint address.

**Verified sources:**
- https://jup.ag/ (opened live 2026-11-16 15:05 UTC)
- https://phantom.com/tokens/solana/JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN
- https://www.htx.com/en-in/tokens/JUP
- https://malwaretips.com/blogs/jupiter-airdrop-scam/
- https://orcacrypto.io/exchanges/dex-viewers/jupiter/
- https://coinstats.app/news/52203e685dd8d158257a6f96c7441b4e7416bcc8c57268549b28467717e0811d_Jupiter-Exchange-Review-2026-Solanas-DeFi-Superapp-Explained/
- https://www.appbrain.com/app/jupiter-mobile-solana-wallet/ag.jup.jupiter.android
- https://play.google.com/store/apps/details?id=ag.jup.jupiter.android&hl=en_US
- https://docs-cleanup.hummingbot-site.pages.dev/exchanges/gateway/jupiter/

---

## 9. Raydium — raydium.io — WATCH

### 1. Official domain verification — ✅ CONFIRMED
- Official domain is `raydium.io`. Confirmed by: **Official docs** (docs.raydium.io, opened live 2026-11-16): "Raydium.io is the official web app" — the docs explicitly state raydium.io is the only domain; apps/docs live on subdomains (perps.raydium.io, docs.raydium.io). "Any other variation is a scam site." **CoinGecko / CoinMarketCap / HTX** — all list raydium.io as the official website; RAY mint `4k3Dyjzvzp8eMZWUXbBCjEvwSkkk59S5iCNLY3QrkX6R` cross-verified across CoinGecko, Solscan, Messari, and project docs. **Official X: @RaydiumProtocol** (confirmed via HTX listing and project docs; note an older handle @Raydium also circulates — @RaydiumProtocol is the one the project links today). **GitHub:** github.com/raydium-io. Homepage opened live 2026-11-16 15:05 UTC ("Swap Raydium").
- Lookalike / phishing risk: **`raydiumdex.cc`** surfaced in search results presenting itself as Raydium — NOT official. Do not use. **"RADIUM" (no y)** tokens / sites are lookalikes — the project is Raydium, ticker RAY. A token calling itself RADIUM is not the official asset. Fake Solana DEX clones are common; type raydium.io yourself, never follow links from ads/DMs.

### 2. What it is
- Solana AMM / DEX (real pools, not an aggregator). Launched February 2021 by a pseudonymous team; Solana's largest-TVL DEX (~$1.8B TVL Apr 2026; ~$1.08B on DeFiLlama Nov 2026; ~$323M 24h volume in-app, 5 Nov 2026).
- Pool types: AMM v4 (original constant-product, ~$300M TVL, no longer recommended for new pools), **CPMM** (modern constant-product, Token-2022 native, recommended default for new pools, all swap fees to LPs), **CLMM** (Uniswap-V3-style concentrated liquidity, dominant for deep pools). The old OpenBook order-book integration is **deactivated** — all traffic now flows through AMM curves only.
- **LaunchLab** (Apr 2025): permissionless token launchpad — tokens launch on a bonding curve, then graduate automatically into a CPMM pool. Deployment cost cut to ~0.03 SOL (Sep 2026). StonkFun migrated all launches to LaunchLab (Sep 2026).
- Also: liquidity farms, RAY staking, **Raydium Perps** (UI powered by Orderly Network), a bridge screen, public API (api-v3.raydium.io), TypeScript SDK + Rust CPI for builders.
- RAY token: governance/utility, max supply 555M, mint authority disabled. ~$1.41, ~$380M market cap, rank ~#113 (16 Nov 2026).
- Ecosystem position: ~60% of Jupiter's routed volume hits Raydium pools; most Solana wallets' in-app swaps route through Raydium. Non-custodial, open-source contracts, audited, ImmuneFi bug bounty.
- Devnet: partial deployment exists (CPMM / AMM v4 / CLMM demo pools, Farm v6) for SDK testing — thin liquidity, stale state, "don't rely on devnet for price discovery". Devnet program IDs are published in Raydium's docs/SDK (e.g. CPMM devnet `CPMDWBwJDtYax9qW7AyRuVC19Cc4L4Vcy4n2BHAbHkCW`).

### 3. Relevance to deco specifically
- Touches Solana only — mainnet in practice; devnet only via SDK/test pools, not as a usable web swap venue. No EVM, no BTC, no TRON.
- His tokens: DECO + DM are EVM ERC-20s — **not on Solana, not tradeable on Raydium**. DNFT likewise. No overlap.
- Already using it indirectly: if he ever swaps on Jupiter or in a Solana wallet's in-app swap, ~60% of that volume routes through Raydium pools. Direct use adds little for plain swaps — Jupiter aggregates Raydium + everything else.
- Where it IS relevant to him as a builder:
  - **LaunchLab** is the most relevant piece: he plans to launch tokens. A future Solana SPL token launch via LaunchLab (~0.03 SOL deploy) is a real option — but mainnet only, real money, needs his go-ahead.
  - **LP / pool architecture reference:** his sniper trades his own SimpleAMM pools on EVM testnets; Raydium's CPMM/CLMM is the Solana analogue and a good reference design. The Raydium SDK + devnet pools let him test Solana pool mechanics for free.
  - **Bug bounty:** Raydium runs an ImmuneFi bounty — in his hunting lane, though payouts are in USD/RAY/SOL/USDC and the scope is the core programs.
- His wallet app: no Solana swap yet; if one is added, Jupiter's API (which routes through Raydium) is the simpler integration than Raydium's SDK directly.

### 4. Risks / caveats
- Fees: standard AMM pools charge **0.25% per swap** (0.22% to LPs, 0.03% to RAY buybacks/treasury); CPMM sends all swap fees to LPs by default. Plus Solana network fees (~$0.001–0.01).
- Slippage / thin pools: small/new pools have brutal price impact. LaunchLab graduates and fresh memecoins are the worst — check pool TVL and price impact before any swap.
- Impermanent loss: providing liquidity can lose vs holding, especially in volatile pairs. CLMM ranges need active management.
- Fake-token / rug risk — HIGH: Raydium hosts liquidity for many newly launched tokens, including LaunchLab launches. New tokens carry high scam risk — verify the mint address every time; never buy on ticker/name alone.
- MEV: Solana has no public mempool, but MEV/front-running patterns still exist (different mechanics than Ethereum). Keep slippage tight.
- Wallet-connect safety: needs a Solana wallet connect (Phantom, Solflare, etc.). **Never connect the burner wallet.**
- Rules fit: no KYC, no account, free — fits. BUT: **Raydium's support happens on Discord** — outside deco's platform rule (no Discord). If he ever needs help, he can't use their official support channel; GitHub issues/docs are the fallback.
- Geo disclaimer: Raydium's terms exclude the US and several sanctioned countries/regions — Indonesia is fine.
- Perps: leveraged perpetuals via Orderly — real-money risk, skip.

### 5. Steps (Android phone)
1. In Chrome, type `raydium.io` manually (check the address bar reads exactly raydium.io) and bookmark it. Agree to the terms/disclaimer on first visit.
2. Tap **Connect Wallet** → Phantom or Solflare (mobile app via deep link). Fresh wallet only — never the burner.
3. **Swap:** pick the token pair, check price impact + the 0.25% fee, confirm in the wallet app. Verify any non-major token's mint on Solscan first.
4. **Liquidity:** Liquidity tab → choose a pool (CPMM for new/simple pairs, CLMM for concentrated ranges) → deposit both sides of the pair → confirm. Track the position in the Portfolio tab.
5. **Launch a token (mainnet, real money, needs his go-ahead):** LaunchLab tab → create token → bonding curve → graduates to a CPMM pool automatically.
6. **Devnet testing (free, builder path):** not via the web UI — use the Raydium SDK with `cluster: "devnet"` and the published devnet program IDs, funded with devnet SOL from the faucet.

### 6. Verdict — **WATCH**
Solana's core liquidity layer and the venue behind most Jupiter volume, but deco already gets Raydium liquidity through Jupiter — direct use only matters if he provides liquidity or launches a Solana token via LaunchLab.

**Verified sources:**
- https://raydium.io/ (opened live 2026-11-16 15:05 UTC)
- https://docs.raydium.io/introduction/what-is-raydium (opened live 2026-11-16)
- https://community.stonkbuilder.com/raydium
- https://www.htx.com.pt/tokens/RAY/
- https://holder.io/coins/ray/
- https://www.altcoinbuzz.io/price/raydium
- https://everyinvestor.co.uk/research/radium-crypto-it-is-raydium-ray/
- https://github.com/raydium-io/raydium-docs-v1/blob/HEAD/solana-fundamentals/toolchain.mdx
- https://github.com/raydium-io/raydium-cp-swap/blob/HEAD/SECURITY.md

---

## 10. GeckoTerminal — geckoterminal.com — USE

### 1. Official domain verification — ✅ CONFIRMED
- Official domain is `geckoterminal.com` (also `www.geckoterminal.com`). Confirmed three ways: **CoinGecko's own knowledge base** calls GeckoTerminal "a DEX tracker built by CoinGecko" and links to `www.geckoterminal.com`. **Its own About page** (on geckoterminal.com): "Launched in 2021 by the team behind CoinGecko." **Official X:** `@GeckoTerminal` — https://twitter.com/GeckoTerminal — listed by CoinGecko's knowledge base as the official X account, alongside Telegram https://t.me/geckoterminal. (Both are on deco's allowed platforms: X and Telegram.)
- Operator: Gecko Labs Pte. Ltd., Singapore (per Flexe.io's Nov 2026 comparison, checked against the site's own pages).
- CoinMarketCap cross-check: CoinMarketCap's own academy article on DEX data APIs treats CoinGecko/GeckoTerminal as an established, legitimate provider ("best broad alternative… widest on-chain footprint"). No CMC "official link" page for GeckoTerminal was found, but CMC recognition plus the direct CoinGecko confirmation is strong.
- Lookalikes: No specific fake GeckoTerminal domain was found in this research — but fake screener domains are common across the whole category (see the DexScreener clone list below), and CoinGecko's knowledge base explicitly warns: "listing on GeckoTerminal is FREE… You should also not trust any DMs/links." Anyone charging for a GeckoTerminal listing (other than the official $199 Fast Pass verification, see §4) or DMing about it is a scammer.
- Historical caution: In Jan 2024 the official X accounts `@CoinGecko` and `@GeckoTerminal` were briefly compromised and used to push a fake "GCKO" token airdrop (phishing link). Lesson: even the real accounts can be hacked — never click airdrop/claim links from any post, even an official-looking one. GeckoTerminal has no token.

### 2. What it is
- Type: DEX analytics / pool tracker (by CoinGecko). NOT a DEX, NOT an aggregator — it does not execute trades.
- Coverage (checked 11 Nov 2026): 224 networks, ~2,037 DEXes, ~54.8M pools, millions of tokens. The widest chain coverage of any screener checked. Network IDs include `eth`, `base`, `arbitrum`, `optimism`, `polygon_pos`, `bsc`, `avax`, `solana`, `robinhood`, `arc`.
- Key features: Pool tables per network and per DEX: price, liquidity, volume, transactions, market cap, FDV, holders, age. TradingView-based candle charts + trade history per pool; OHLCV data (1m/5m/15m, 1h/4h/12h, daily). Trending pools, Top Gainers, New Pools feed, narrative Categories, "Revival Radar". DEX rankings and Chain rankings (TVL, 24h volume, transactions, pools, tokens). Watchlists and alerts (no account needed to browse; sign-in syncs across devices). **GT Security Score (0–100) per pool** — liquidity/activity, trader interest, supply concentration (top-10 holders, dev holdings, Solana cluster/sniper/bundler share), rug-risk checks (honeypot, buy/sell tax, proxy/unverified contract, mint & freeze authority, LP lock), identity/community. Bands: 70–100 healthy, 50–70 check by hand, 0–50 low. Plus 10 documented security indicators (honeypot, very low liquidity, high buy/sell fee, mintable, freezable, top-10 share, dev holdings, LP lock, address clusters, early bot buyers). Security data comes from GoPlus and De.Fi. Exact score weights are NOT published (deliberately, to make it harder to game). **Stock Pairs APR Tracker** — ranks fee APR, 24h fees and TVL across stock-paired pools on Uniswap DEXes on Robinhood Chain (launched ~11 Sep 2026). Free public REST API (beta, no key): networks, DEXes, pools, new/trending pools, token price/metadata, trades, OHLCV. Rate limit reported as ~10 calls/min on the API page; one independent doc check (Sep 2026) recorded 30 calls/min — treat ~10/min as the safe assumption.
- Swap/trade functionality: NONE natively. Reviews are explicit: "No trading. You research here and buy elsewhere." Pool pages say "You can buy and trade X on [Uniswap/PancakeSwap/…]" — those are outbound links to the actual DEX (or bots like Maestro/OKX DEX), not in-site execution. (Its disclaimer mentions "token swap functionalities" in passing, but no built-in swap was found — do not expect one.)

### 3. Relevance to deco specifically
Chain-by-chain (his chains):

| His chain | GeckoTerminal? |
|---|---|
| Ethereum mainnet | ✅ Yes (`eth`) |
| Sepolia | ✅ **YES — testnet indexed.** Live pool pages exist, e.g. Uniswap V3 (Sepolia Testnet) pools under `geckoterminal.com/sepolia-testnet/pools/…` (verified by opening one). This is the only testnet of his that either site covers. |
| Hoodi | ❌ No evidence found — treat as not indexed |
| Base mainnet | ✅ Yes (`base`) |
| Base Sepolia | ❌ No evidence found — treat as not indexed |
| Arbitrum One | ✅ Yes (`arbitrum`) |
| Arbitrum Sepolia | ❌ No evidence found |
| Optimism mainnet | ✅ Yes (`optimism`) |
| OP Sepolia | ❌ No evidence found |
| Polygon mainnet | ✅ Yes (`polygon_pos`) |
| BNB Chain | ✅ Yes (`bsc`) |
| Avalanche | ✅ Yes (`avax`) |
| Arc mainnet | ✅ **Yes** — network id `arc` (chain 5042). Confirmed by a Sep 2026 open-source integration ("GeckoTerminal lists the network… as `arc`") and a CoinGecko/GeckoTerminal API guide for Arc token prices. |
| Arc testnet | ❌ No evidence found — treat as not indexed |
| Robinhood Chain mainnet | ✅ **Yes** — network id `robinhood` (chain 4663); `new_pools` API verified working Jul 2026; plus the dedicated Stock Pairs APR Tracker for Uniswap stock pools. Directly relevant to the Robinhood stock tokens in his wallet app. |
| Robinhood Chain testnet | ❌ No evidence found |
| LitVM | ❌ No evidence found |
| Velana | ❌ No evidence found |
| Polygon Amoy | ❌ No evidence found |
| Bitcoin mainnet / testnet4 | ❌ N/A — no DEX pairs on Bitcoin L1; neither site covers BTC |
| Solana mainnet | ✅ Yes (`solana`) |
| Solana devnet | ❌ No evidence found |
| TRON mainnet | ⚠️ **UNCONFIRMED** — no TRON pool page or network listing was found for GeckoTerminal in this research. (DexScreener covers TRON — see below.) |
| TRON Nile | ❌ No evidence found |

- His tokens: DECO + DM live on Arc / Robinhood / LitVM / Velana **testnets** — none of those testnets are indexed, so **his tokens will NOT appear on GeckoTerminal today**. DNFT is an NFT, not a DEX pair — out of scope for both sites. His SimpleAMM pools are custom contracts on testnets — doubly out (unsupported network + not a tracked DEX).
- Concrete paths where he COULD appear: (a) If he ever deploys a DECO/DM pool on **Uniswap V3 on Sepolia**, GeckoTerminal would index it automatically (Sepolia testnet is supported, listing is automatic once a pool has trades). (b) If he launches on **Arc mainnet or Robinhood Chain mainnet** Uniswap pools, GeckoTerminal would chart them — but that is mainnet = real money = needs his explicit go-ahead first.
- Useful now: checking real mainnet tokens/pools before any mainnet move; GT Score as a second opinion on any token; tracking Robinhood stock-token pools (APR tracker); free API as a price-data source for his own tools (keyless, ~10 calls/min).

### 4. Risks / caveats
- Raw, unmoderated data. CoinGecko's own words: GeckoTerminal "provides raw and unmoderated data for millions of tokens and trading pairs. Please perform your own research and judgment before making any on-chain transactions." Listing ≠ legitimacy. Scam/honeypot pairs appear automatically.
- GT Score is a signal, not a guarantee. It can't see off-chain team behaviour or a planned dump; weights are unpublished; compare scores only within the same chain; scores are per-pool, not per-token.
- No trading on-site = no direct MEV/sandwich/slippage risk from GeckoTerminal itself. Those risks apply when he actually trades a thin pool found here, on mainnet, via his wallet/Uniswap. Thin pools + front-running bots = fills worse than the chart suggests.
- Fees: browsing is free; no account, no wallet, no KYC needed. Paid extras exist but are all outside deco's free-only rule — **skip them**: Fast Pass token verification $199 (only needed if he wants his token in Trending Cards), paid CoinGecko API plans from ~$29–35/mo (only raises API rate limits from ~10 to 250–300 calls/min). He doesn't need either.
- Wallet-connect safety: the real site never asks for a wallet connection to browse. Never connect the burner wallet to it (or any lookalike). No seed phrase, no signatures — ever.
- Ownership watch: in Jan 2026 CoinDesk reported CoinGecko was weighing a sale valued at ~$500M; no buyer announced as of Oct 2026. A new owner could change ranking/ad policies — recheck if a deal is announced.
- Data reliability: prices come from on-chain trades; testnet pool "USD" values are nonsense (test tokens have no value — e.g. a Sepolia USDT/USDT pool shows $874K "liquidity" in worthless test tokens). Never read testnet dollar figures as real money.

### 5. Steps (Android phone)
1. **Install the official app** (recommended): Google Play → "GeckoTerminal: DEX Tracker" by **CoinGecko** (package `com.geckoterminal.www.twa`, ~230K installs, updated 1 Nov 2026). It's a Trusted Web Activity — the site in an app shell. Or use mobile Chrome at `geckoterminal.com` — **type it yourself and bookmark it**; never follow a link from a DM, ad, or search ad.
2. **No account, no wallet.** Open the app/site — everything readable immediately. Do not sign in anywhere, do not connect any wallet.
3. **Pick a chain** from the network list (e.g. Ethereum, Base, Robinhood, Arc, or Sepolia Testnet).
4. **Search by contract address** (paste the exact address from the project's official X/GitHub — never search by name/ticker alone; copycats share names). Open the pool with the most liquidity.
5. **Read the pool page:** price chart, liquidity, 24h volume, transactions, holders — then the **GT Security Score + security indicators** (honeypot? mintable? LP locked? top-10 concentration?) before believing anything.
6. **Use Trending / New Pools only as a discovery feed**, and cross-check anything interesting on a second tool (DexScreener for a second chart, an explorer for the contract).
7. **Watchlist/alerts:** star pools to watch; set price alerts for levels in his plan. Keep lists small and per-chain.
8. **To trade (mainnet only, real money — his go-ahead required):** leave GeckoTerminal and use his own wallet app (Uniswap V3) or the DEX itself. GeckoTerminal never executes the trade.

### 6. Verdict — **USE**
Free, widest coverage of any screener, the only one of the two that touches a testnet he uses (Sepolia) plus confirmed Arc and Robinhood Chain mainnet, and its GT Score is a genuinely useful safety second opinion — with no paid trending tilting what he sees.

**Verified sources:**
- https://www.geckoterminal.com/about-us — About page: launched 2021 by the CoinGecko team (opened live)
- https://support.coingecko.com/articles/4321639679-what-is-geckoterminal — CoinGecko KB: "a DEX tracker built by CoinGecko… raw and unmoderated data… listing is FREE" (opened live)
- https://support.coingecko.com/articles/3155554329-does-geckoterminal-have-any-social-media-platforms — CoinGecko KB: official X https://twitter.com/GeckoTerminal, Telegram https://t.me/geckoterminal (opened live)
- https://www.geckoterminal.com/sepolia-testnet/pools/0xee78f4185b03bc2afc8c935730a24dd175834768 — live Sepolia testnet pool page, Uniswap V3 (Sepolia Testnet) (opened live)
- https://solbotrank.com/reviews/geckoterminal-review — GT Score mechanics, 10 security indicators (opened live; facts checked Oct 2026)
- https://flexe.io/blog/dex-screener-tools/ — 11-screener comparison, checked 11 Nov 2026: GT 224 networks / 2,037 DEXes, API ~10/min, Fast Pass $199 (opened live)
- https://github.com/pgen0x/azimuth/commit/4e5cae71d600c19c51650cb5df035451b63bc408 — GeckoTerminal `/networks/robinhood/new_pools` verified working, Jul 2026
- https://github.com/frogeth/opentrench/commit/d95f6fad3c17fc426bd03936573a45906498844b — "GeckoTerminal lists [Arc]… as `arc`; Dexscreener does not yet" (15 Sep 2026)
- https://blockchain.news/flashnews/geckoterminal-stock-pairs-apr-tracker-launches — Stock Pairs APR Tracker launch, 11 Sep 2026
- https://play.google.com/store/apps/details?id=com.geckoterminal.www.twa&hl=en — Google Play listing, by CoinGecko

---

## 11. DexScreener — dexscreener.com — USE (with strict rules)

### 1. Official domain verification — ✅ CONFIRMED (with one gap)
- Official domain is `dexscreener.com`. Confirmed by: **Official docs** at `docs.dexscreener.com` (opened live — FAQ page confirms the project, its no-token stance, its own indexer, and links the official iOS/Android apps). **Operator:** DEX Screener, Inc., a Delaware company (per its terms, last updated 26 Apr 2025; also the named developer on Google Play, support@dexscreener.com). **Official subdomains:** `docs.dexscreener.com` (docs), `marketplace.dexscreener.com` (paid products — Enhanced Token Info, Boosts). Paid products are ONLY bought there. **CoinMarketCap cross-check:** CoinMarketCap's academy article on DEX data APIs lists DexScreener as an established provider ("best lightweight option for fast search, pair lookups, and quick discovery"). CoinGecko does not publish a link page for DexScreener (it's a competitor's product), so the CMC recognition + docs + Play Store record carry the verification here.
- ⚠️ Gap — official X account NOT verified in this research. DexScreener's docs FAQ (opened live) lists no social accounts, and no authoritative source in this research confirmed an official X handle. Do NOT trust any X account claiming to be DexScreener — verify from links on dexscreener.com itself. (A post referencing `@dexscreener` was seen, but that is not verification.)
- No token — confirmed by its own docs: "No, DS doesn't have a token. If you come across a token or pre-sale claiming to be related to DEX Screener then it's likely a scam." Any "DexScreener token," airdrop, or presale = scam. (Ironic proof of the fake-token problem: a token literally named "GeckoTerminal" was spotted listed on DexScreener itself — automatic listing means brand-impersonator tokens appear on both sites.)
- Lookalike/phishing domains — HEAVY, documented evidence: Clones seen in Bing results for "dexscreener" (Nov 2026 check): `all-dexscreener.com`, `dex-srceener.ink`, `dexscerener.trade`, `dexscreenerv2.dev`, `sol-dex-screener.ink`, `dexscreenre.github.io`, plus a `sites.google.com` page titled "Official Site, Log In" — which Google's AI Overview even cited as a source. Neither search engine showed a warning next to any clone. PhishDestroy flagged `dexscreener.co.com` as **critical phishing** (first detected 26 Mar 2026, impersonating Trust Wallet) and `votedexscreener.app`, a fake "Dexscreener | Voting" page (21 Feb 2026). Same pattern: `dexscreener-lists`, `dexcreener-listing`, `dexcsreener` misspellings. Common lures: "vote for your token," "claim a free Boost," "verify your listing," "list your token" — pages that ask you to **connect a wallet and sign**. The real DexScreener never needs a wallet connection to browse, list, or vote.

### 2. What it is
- Type: DEX analytics / pair screener. NOT an exchange, NOT an aggregator — it does not hold funds or execute trades. Trades happen on the DEX itself, from your own wallet.
- Coverage: 64 chains in the sidebar (Oct 2026 count); 60+ chains per its Play listing; 80+ chains per API docs (figures vary by source — the sidebar count is the most concrete). Includes Solana, Ethereum, BSC, Base, Arbitrum, Polygon, Optimism, Avalanche, TON, Sui, **Tron** (`chainId: tron`), and Robinhood Chain (`chainId: robinhood`). Hundreds of DEXes (Uniswap, Raydium, PancakeSwap, Orca, Aerodrome, SushiSwap, Trader Joe, …). ~$10B 24h volume / ~40M 24h transactions across tracked pairs (Nov 2026 snapshots).
- Key features: Pair tables: market cap, price, age, transactions, volume, traders, price change (5m / 1h / 6h / 24h), liquidity. TradingView-based charts + recent trades, liquidity and token details per pair. New Pairs feed (filterable by liquidity, age, market cap), Trending, Gainers, **Metas** (themed token groups curated by moderators/community — e.g. Cat, AI, Dog, Stonks). Watchlists (available without an account; sign-in syncs across devices), price alerts, multicharts. Free keyless API: 300 req/min on pair/search endpoints, 60 req/min on profile/boost endpoints. No OHLCV candles, no trades feed, no historical data — live snapshots only. Terms prohibit using the API to build a competing product. iOS + Android apps (see §5).
- Swap/trade functionality: NONE. "DEX Screener is not an exchange. You execute trades on the DEX where the pair trades, from your own wallet, often through an aggregator." It is a research/discovery layer only.
- Side note — Moonshot: DexScreener launched Moonshot, a Solana token launchpad, in Jun 2024; Jupiter acquired a majority stake in Jan 2025. No documented preferential treatment of Moonshot tokens on DexScreener, but the history is worth knowing. Not something deco needs.

### 3. Relevance to deco specifically
Chain-by-chain (his chains):

| His chain | DexScreener? |
|---|---|
| Ethereum mainnet | ✅ Yes (`ethereum`) |
| Sepolia | ❌ **No** — no testnet indexing found. (Search hits for "Sepolia" on DexScreener are mainnet tokens *named* Sepolia ETH / ckSepoliaETH, not the Sepolia chain.) |
| Hoodi | ❌ No |
| Base mainnet | ✅ Yes (`base`) |
| Base Sepolia | ❌ No |
| Arbitrum One | ✅ Yes (`arbitrum`) |
| Arbitrum Sepolia | ❌ No |
| Optimism mainnet | ✅ Yes (`optimism`) |
| OP Sepolia | ❌ No |
| Polygon mainnet | ✅ Yes (`polygon`) |
| BNB Chain | ✅ Yes (`bsc`) |
| Avalanche | ✅ Yes (`avalanche`) |
| Arc mainnet | ⚠️ **LIKELY yes now, but mixed evidence.** Not listed as of 15 Sep 2026 (open-source integration note: "Dexscreener does not yet" list Arc). But a 1 Oct 2026 whitepaper states "DexScreener, GeckoTerminal and DEXTools all chart this pool" for an Arc Uniswap v4 pool, and an Oct 2026 Arc project README lists DexScreener as a pool-data source on Arc. Most likely added late Sep / Oct 2026 — **verify live before relying on it** (open dexscreener.com and check whether `arc` appears in the chain list). |
| Arc testnet | ❌ No |
| Robinhood Chain mainnet | ✅ **Yes** — `chainId: robinhood` confirmed working via its API (Jul 2026 spike test + Bitquery coverage check, Sep 2026). |
| Robinhood Chain testnet | ❌ No |
| LitVM | ❌ No |
| Velana | ❌ No |
| Polygon Amoy | ❌ No |
| Bitcoin mainnet / testnet4 | ❌ N/A — no DEX pairs on Bitcoin L1 |
| Solana mainnet | ✅ Yes (`solana`) — its strongest chain for new-pair discovery |
| Solana devnet | ❌ No |
| TRON mainnet | ✅ **Yes** — `chainId: tron`, in the sidebar chain list. **This is the one chain DexScreener covers that GeckoTerminal could not be confirmed to cover.** |
| TRON Nile | ❌ No |

- His tokens: DECO + DM are testnet-only (Arc/Robinhood/LitVM/Velana testnets) — DexScreener indexes no testnets, so **his tokens will NOT appear here at all**. DNFT (NFT) is out of scope. His SimpleAMM pools (custom contracts, testnets) will not appear either.
- Useful now: fastest chart for almost any **mainnet** pool — e.g. checking the real Uniswap V3 pools his wallet app swaps on (Ethereum/Base/Arbitrum/Optimism/Polygon), tracking Robinhood Chain mainnet pairs, checking TRON mainnet pairs (SunSwap), and new-pair discovery on Solana/mainnet EVM. Pairs appear within minutes of their first trade — faster than GeckoTerminal for brand-new launches.
- Not useful for: anything testnet, anything about his own tokens today, safety scoring (it has none — see §4).

### 4. Risks / caveats
- Trending is pay-to-play — the single biggest caveat. Projects buy **Boosts** ($99–$3,999; 12–24h packs that *multiply* a token's Trending Score; 500+ active Boosts = gold ticker) and **Enhanced Token Info** ($299; logo, description, socials — verified info also lifts the Trending Score). DexScreener's own docs say Boosts "temporarily increase a token's Trending Score." A polished profile + gold ticker = a marketing budget, not a safety check. Treat Trending as an ads board, never as a quality signal. (All of these are paid → outside deco's free-only rule anyway. He must not buy Boosts/ETI.)
- Automatic, unmoderated listing. A token appears "as soon as it is added to a liquidity pool and has at least one transaction" — with no human moderation. Scam tokens, honeypots (buy but can't sell), and copycat tickers sit next to real projects within seconds of launch. Being listed says nothing about legitimacy.
- No safety score. Unlike GeckoTerminal's GT Score, DexScreener documents no security scoring. Always cross-check a token on GeckoTerminal (GT Score) and/or a scanner like RugCheck before touching it: contract address vs the project's official X, liquidity + whether it's locked, buys AND sells in trade history (no sells = possible honeypot), top-holder concentration, mint/freeze authority (Solana).
- Wash trading / bot volume. Volume and transaction counts can be faked by bots; a big price move on a handful of transactions is often one wallet moving its own token. Watch makers and liquidity, not just volume.
- No trading on-site = no direct MEV/sandwich/slippage risk from DexScreener itself. Those hit when trading thin pools found here on mainnet: front-running/sandwich bots, slippage in low-liquidity pools. Use the filters (min liquidity, min age, min transactions) to cut the noise.
- Phishing is the main threat to the user (see §1). Type `dexscreener.com` yourself, bookmark it, treat any DexScreener page reached from an ad, DM, or Telegram link as hostile. Never connect a wallet to browse — the real site never asks. Never "vote," "verify," or "claim a Boost" by signing anything.
- Fees: browsing, charts, watchlists, alerts, apps, API are all free. No KYC for browsing. (Direct ad deals start at $100,000 and require KYC — irrelevant to deco; ignore.) In-app purchases exist in the Android app (paid visibility products) — do not buy.
- Ads on-site: DexScreener runs ads/sponsored placements (unlike GeckoTerminal, which showed none when checked). Don't click them.
- Platform rules fit: no Discord needed (its docs say it has no Discord bots); X/Telegram only where the *tokens* link them, not the site itself. No account needed to browse.

### 5. Steps (Android phone)
1. **Install the official app** (recommended): Google Play → "DEX Screener" by **DEX Screener, Inc.** (package `com.dexscreener`, 1M+ downloads / 3.1M installs per AppBrain, 4.4★ from ~12K reviews, updated 31 Oct 2026). Or mobile Chrome at `dexscreener.com` — **type it yourself and bookmark it**. Never search-and-click: clones occupy top search/ad slots.
2. **No account, no wallet.** Browse immediately. Do not sign in, do not connect any wallet, do not "vote" or "verify" anything.
3. **Pick a chain** from the sidebar (e.g. Ethereum, Base, Solana, Tron, Robinhood).
4. **Search by contract address** — paste the exact address from the project's official X/GitHub. Never trust a name/ticker match alone.
5. **Filter before browsing:** on New Pairs / Trending, set a minimum liquidity (e.g. >$50K on Solana is one guide's illustrative starting point), an age window (skip the first hours), and a minimum transaction count. This cuts thousands of junk pairs to a short list.
6. **Check before believing:** contract address match, liquidity size + lock status, both buys and sells in trades, holder concentration, and — always — a second opinion on GeckoTerminal (GT Score) before any mainnet action.
7. **Ignore gold tickers and Boost counts** as quality signals; ignore the Trending rank as a safety signal. Use watchlists + price alerts for pairs worth following.
8. **To trade (mainnet only, real money — his go-ahead required):** leave DexScreener and use his own wallet app (Uniswap V3) or the DEX itself. DexScreener never executes the trade.

### 6. Verdict — **USE** (with strict rules)
The fastest free chart for almost any mainnet pool, and the only one of the two confirmed to cover TRON — but Trending is paid advertising and phishing clones are everywhere, so: type the URL yourself, never connect a wallet, ignore Trending as a quality signal, and always cross-check on GeckoTerminal.

**Verified sources:**
- https://docs.dexscreener.com/ — official docs FAQ (opened live): no token, own indexer, no human moderation, official iOS/Android app links
- https://solbotrank.com/reviews/dexscreener-review — ETI $299, Boosts, Moonshot/Jupiter, PhishDestroy phishing domains (opened live; facts checked Oct 2026)
- https://www.altrady.com/blog/crypto-trading-tools/dexscreener-guide — 60+ chains incl. Tron, Trending/Boosts mechanics, pre-trade checks (opened live; checked 28 Oct 2026)
- https://www.mexc.com/crypto-glossary/article/dex-screener-170846 — auto-listing rule, no token, impersonation warning
- https://safemoonarmy.org/whitepaper.pdf — "DexScreener, GeckoTerminal and DEXTools all chart this pool" (Arc Uniswap v4, 1 Oct 2026)
- https://github.com/nhutqui23091/oneliq/blob/HEAD/README.md — Arc project using GeckoTerminal + DexScreener pool data
- https://play.google.com/store/apps/details?id=com.dexscreener — Google Play listing, DEX Screener, Inc.
- https://coinmarketcap.com/academy/ru/article/who-is-the-best-on-chain-dex-data-apis-for-developers-in-2026 — CoinMarketCap academy: DexScreener "best lightweight option"

---

## Cross-cutting notes for deco

- **None of the 11 trades his testnet tokens** (DECO/DM on Arc/Robinhood/LitVM/Velana testnets, DNFT). All trading venues are mainnet-first; only Uniswap's Sepolia web-app testnet offers free practice, and only GeckoTerminal indexes Sepolia.
- **None touches** Hoodi, Arbitrum Sepolia, OP Sepolia, Polygon Amoy, LitVM, Velana, or Bitcoin (no DEX pairs on BTC L1). TRON is covered only by DexScreener (mainnet) among the screeners; no trading venue here touches TRON.
- **Browser rule stands for all 11:** never connect the burner wallet in a browser. Any browser DEX use needs a fresh throwaway wallet. The mobile apps (Uniswap Wallet, 1inch Wallet, Jupiter Mobile, GeckoTerminal, DexScreener) are the safer phone-native paths — still with fresh wallets, not the burner seed.
- **Mainnet = real money:** every trading venue except the analytics sites costs real funds. Only the analytics sites (free browsing) and Uniswap's Sepolia testnet are free to use today.
- **Phishing is the #1 practical danger on all of them:** type URLs manually or use bookmarks; never click search ads (KyberSwap clones ranked #1 on Bing; PancakeSwap, QuickSwap, DexScreener clones documented too); never follow swap/staking/claim links from DMs.
- **If mainnet ever gets funded, the sensible order is:** Uniswap + 1inch for EVM swaps (Uniswap for depth, 1inch for best price + Robinhood RWA), KyberSwap for Arc/Robinhood aggregation + limit orders, PancakeSwap for BNB Chain depth, Jupiter for Solana swaps; GeckoTerminal as the primary screener + DexScreener for speed and TRON. Matcha, Sushi, Raydium, QuickSwap stay on watch.
- **How to use the two screeners together:** default to GeckoTerminal for research (widest coverage, GT Score, no paid trending, Sepolia, Arc + Robinhood mainnet); use DexScreener for speed (brand-new pairs, fastest indexing), TRON mainnet pairs, and a second chart when GT is slow or missing a pool. Never trust either site's listing as endorsement — both list automatically and without moderation. Contract address from the project's official X/GitHub is the only identity check that counts.

## What could NOT be verified (gaps)

- `app.uniswap.org` and `pancakeswap.finance` homepage fetches timed out on 2026-11-16 — both verified via corroborating sources (official docs, CoinGecko/CMC, Wikipedia) instead.
- Matcha's official X handle — not confirmed from any fetched source; verify from matcha.xyz's footer before trusting any handle.
- DexScreener's official X handle — not listed in its docs; do not assume any handle is official.
- DexScreener Arc support — evidence points to yes (Oct 2026), but it was "not yet" on 15 Sep 2026; confirm live on the site before relying on it.
- GeckoTerminal TRON support — no evidence found either way; DexScreener covers TRON, so use that for TRON pairs.
- Base Sepolia / Arbitrum Sepolia / OP Sepolia / Hoodi / Arc testnet / Robinhood testnet / Amoy / Solana devnet / TRON Nile on either screener — no evidence found; treat all as NOT indexed.
- Neither screener's chain list was fully enumerated (224 and 64 entries respectively); absence claims above mean "no evidence found in this research," not proof of absence. The Sepolia-testnet finding for GeckoTerminal is positive evidence (live pool page opened); the rest are absence-of-evidence.
