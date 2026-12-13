# DYOR — DEX / Aggregator Research, Part 3: Matcha, Jupiter, Raydium

**Researched:** Mon 2026-11-16, ~22:05–22:20 GMT+7
**Method:** public pages/docs only, via `browser.search` + `browser.open` text fetches. No logins, no wallet connects, no signatures, no spending, no joining anything. No live browser was used — these are text fetches, not website visits.
**For:** deco — crypto builder. Motto: DYOR, don't trust — verify. Rules: free only, no KYC, only X / GitHub / Telegram (no Discord / Facebook / Instagram). NEVER connect the burner wallet in a browser. Testnet = free play, mainnet = real money.

**Fetch notes (honest limits):**
- `matcha.xyz` opened, but the text fetch returned a stale crawl (2026-05-21) and the page is JS-heavy, so most content was empty tables. Matcha facts below are cross-checked against CoinGecko (opened live 2026-11-16), the DEXTools 2026 guide, Swappas, Blockworks, and Stablecoin Insider.
- `jup.ag` opened live 2026-11-16 15:05 UTC — homepage confirmed.
- `raydium.io` opened live 2026-11-16 15:05 UTC — title "Swap Raydium" confirmed; the fetch showed an "Invalid rpc node" error (a text-fetch artifact, not proof the site is down). Raydium facts are cross-checked against the official docs (opened live) and multiple independent sources.

---

## 1. Matcha — matcha.xyz

### 1. Official domain verification — ✅ CONFIRMED
- **Official domain is `matcha.xyz`.** Confirmed by:
  - **CoinGecko** — lists `matcha.xyz` as the website on its Matcha exchange pages (Optimism, BSC, Avalanche, etc.), opened live 2026-11-16. CoinGecko's own description: "Matcha is a DEX aggregator, built by 0x."
  - **0x.org** — 0x (the builder) links matcha.xyz as its consumer product.
  - **Scamadviser** — rates matcha.xyz "very likely not a scam but legit and reliable", Tranco top-20 popularity.
  - **Official X:** Matcha's X account is linked from CoinGecko's Matcha pages, but **the exact handle was not confirmed from any fetched source** — do NOT trust a handle from memory or search ads. Verify it from the footer of matcha.xyz or from 0x's official X before following/interacting.
- **Lookalike / phishing risk:** phishing clones of Matcha are a persistent problem across DeFi front ends (DEXTools guide warns to bookmark the real site and avoid links from social media or search ads). One suspicious lookalike domain surfaced in research: **`matcha-dex.xyz`** — NOT official, do not use. Type `matcha.xyz` yourself; never click a Matcha link from an ad, DM, or search result.

### 2. What it is
- **DEX aggregator** (not a DEX with its own pools) built by **0x Labs** (founders Will Warren and Amir Bandeali, 0x Protocol since 2017; Matcha launched 2020, San Francisco).
- Routes swaps across **100+ liquidity sources** (Uniswap, Curve, Balancer, 0x RFQ market makers like Wintermute/GSR, etc.) and **9M+ tokens** on **16–17 EVM chains**: Ethereum, Polygon, BNB Smart Chain, Avalanche, Optimism, Arbitrum, Base, Fantom, Linea, Scroll, Mantle, zkSync Era, Blast, Mode, Celo, Polygon zkEVM.
- **Features:** swaps, limit orders, cross-chain trades, token discovery/charts, **Matcha Auto** (premium mode: gasless swaps, MEV protection, gas bundled into the trade), RFQ quotes from professional market makers, Settler smart router (MEV-resistant, launched 2024).
- Non-custodial: Matcha never holds funds; settlement is on-chain via 0x contracts. No account, no email, no KYC.
- Scale claimed: $62B+ enabled, 3.5M+ trades (CoinGecko); ~$9–10B/month routed by the 0x aggregator per DefiLlama (Oct 2026).

### 3. Relevance to deco specifically
- **Touches his EVM mainnets only:** Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Chain, Avalanche — all supported. **No testnets at all** (no Sepolia, Hoodi, Base Sepolia, Arbitrum Sepolia, OP Sepolia, Polygon Amoy, Arc, Robinhood Chain, LitVM, or Velana). Matcha is mainnet-only, so there is no free testnet play here.
- **His tokens:** DECO + DM are ERC-20s on **Arc / Robinhood / LitVM / Velana testnets** — none of those chains are on Matcha, so his tokens cannot be traded there. DNFT likewise untouched.
- **Overlap with what he already has:** his wallet app already swaps via Uniswap V3 on Ethereum / Base / Arbitrum / Optimism / Polygon. Matcha would add: aggregation across 100+ sources (potentially better prices than Uniswap alone), **limit orders**, and **MEV-protected Auto mode**. It does not add any new chain he lacks.
- **No Solana / BTC / TRON** — EVM only.
- **Bottom line:** a mainnet-only upgrade path for his EVM swaps, not a testnet tool.

### 4. Risks / caveats
- **Fees — read the fine print:** the front page advertises "zero fees", but Matcha's own help centre documents a **0.25% taker fee on most pairs** (stablecoin-to-stablecoin: 0%; stablecoin cross-chain: 0.04%; other cross-chain: 0.4%; limit orders on stable pairs: 0.02%). CoinGecko also notes "0.25bps on some trade modes and monetizable pairs" — the 0.25% figure is the one multiple sources confirm for normal swaps. On top of that, **Matcha captures trade surplus**: if execution beats the quote, you get the quoted amount and Matcha keeps the extra.
- **MEV / sandwich risk:** partial protection only. RFQ routes and Matcha Auto mode are MEV-protected; standard mempool swaps are still sandwichable. One Base-focused comparison rates Matcha's MEV protection "Partial (RFQ only)" and notes it does not return surplus.
- **Fake-token risk:** 9M+ indexed tokens means endless fakes. Always verify a token by contract address against a reliable source, never by ticker. Watch for address-poisoning.
- **Wallet-connect safety:** needs a wallet connect (MetaMask / Coinbase Wallet / WalletConnect). **Never connect the burner wallet.** Use a fresh wallet if ever used on mainnet.
- **Rules fit:** no KYC, no account, free to browse — fits deco's rules. But the front end is **not open source**, and programmatic access via the 0x Swap API needs an account + metered API key (not free-tier friendly for heavy use).
- **Mainnet = real money.** Every swap here costs real gas + real fees. No testnet mode to practice in.

### 5. Steps (from his Android phone)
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

## 2. Jupiter — jup.ag

### 1. Official domain verification — ✅ CONFIRMED
- **Official domain is `jup.ag`.** Confirmed by:
  - **CoinGecko / HTX / Phantom / AltcoinView** — all list `https://jup.ag/` as Jupiter's official website; JUP mint `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN` cross-verified on Solscan.
  - **Official X: @JupiterExchange** (confirmed via Phantom's JUP page: "The official channels are jup.ag and @JupiterExchange on X"). Mobile app X: @jup_mobile.
  - **Official docs:** docs.jup.ag / station.jup.ag; API at api.jup.ag; blog at blog.jup.ag.
  - Homepage opened live 2026-11-16 15:05 UTC: "Jupiter: The Home of Onchain Finance" — Spot, Prediction Markets, Perps, Lend Vaults, Multiply, Send.
- **Lookalike / phishing risk — ACTIVE SCAMS:**
  - **Fake "Jupuary" airdrop claim pages** (e.g. `jupuaryevent.live`) that drain wallets on connect — documented by MalwareTips (Aug 2026). Real Jupiter airdrop claims happen only on jup.ag itself.
  - **Fake `$CJUP` dust tokens** airdropped to Solana wallets with a claim URL in the token name/metadata — the claim page is a drainer. Never interact with unsolicited tokens.
  - **Google Play name collision:** "Jupiter: Cards, UPI, Banking" (by Amica Financial, India) is a completely different fintech company — not Jupiter Exchange. The real app is "Jupiter Mobile – Solana Wallet" by **Raccoon Labs**, package `ag.jup.jupiter.android`.
  - Copycat JUP tokens circulate — always verify the mint `JUPyiwrYJFskUPiHa7hkeR8VUtAeFoSYbKedZNsDvCN`.

### 2. What it is
- **Solana-only DEX aggregator + DeFi superapp.** Launched October 2021 by pseudonymous founder "Meow" + Siong Ong. Dominant on Solana: ~95% of aggregator market share, >50% of all Solana DEX volume (Nansen/CoinStats, 2026).
- **Features:** swap aggregation across all major Solana venues (Raydium, Orca, Meteora, Phoenix, etc.) via the Metis / Ultra V3 routing engine (Iris algorithm); **limit orders**; **DCA / recurring buys**; **perpetuals up to 250x leverage**; **Jupiter Lend** (lending/borrowing, launched Aug 2025); **prediction markets** (Polymarket integration, Feb 2026); **JupUSD** stablecoin (Jan 2026); portfolio tracker (300+ protocols); **Jupiter Send** (send crypto as a link); token discovery; onchain stocks.
- **JUP token:** governance token of the Jupiter DAO. Launched by airdrop 31 Jan 2024 (ATH $2.00); supply now capped at 6.86B (mint + freeze authority removed); ~$0.21–0.26, ~$700–850M market cap, rank ~#51–88 (Nov 2026). DAO votes paused since 20 Jun 2025.
- Non-custodial, open-source protocol. No account, no registration, no KYC. TVL across products >$2B (2026).
- **Jupiter Mobile app** (official, by Raccoon Labs): on Google Play since Nov 2024, ~720K installs, 4.0★, v3.26 (Nov 2026). Self-custody wallet + trading in one app.

### 3. Relevance to deco specifically
- **Touches Solana only** — his Solana mainnet + devnet. No EVM, no BTC, no TRON.
- **Devnet:** Jupiter's API works on devnet (Hummingbot connector lists `mainnet-beta` + `devnet`; devnet quote API is the same endpoint), but devnet liquidity is thin — routing is limited and mostly useful for testing, not real trading. The web UI at jup.ag is mainnet-focused. His devnet SOL (0.025 from the ZalalenA faucet) is test money, so devnet swaps are free play — but expect few/empty routes.
- **His tokens:** DECO + DM are EVM ERC-20s on testnets — **not on Solana, not tradeable on Jupiter**. DNFT likewise. No overlap.
- **Fills a gap in his wallet app:** his app swaps EVM chains via Uniswap V3 but has **no Solana swap**. Jupiter (web or mobile app, or its API) is the natural Solana swap venue when he does mainnet Solana. ~60% of Jupiter's routed volume hits Raydium pools, so using Jupiter also means using Raydium liquidity.
- **Perps / Lend / prediction markets:** real-money leveraged products — outside his free-play scope; ignore unless he explicitly wants them later.
- **JUP token:** he holds none; not a recommendation. JUP is down ~93% from its 2024 ATH.

### 4. Risks / caveats
- **Fees:** Jupiter itself charges **no protocol fee on basic swaps** — you pay only network fees + the underlying pool fees (typically 0.25–0.3%). Ultra mode / specific products may differ; check the current fee schedule before trading.
- **MEV / sandwich risk:** Solana has no public mempool, but sandwiching still happens (e.g. via Jito bundles). Jupiter's Ultra API has built-in MEV protection; standard swaps are exposed. Keep slippage tight (default 0.5–1%).
- **Fake-token risk — HIGH on Solana:** scam/meme tokens are everywhere. Jupiter flags mint authority, freeze authority, and low liquidity — do not click through those warnings without understanding them. Always verify a mint address on Solscan. Never touch unsolicited dust tokens (see $CJUP scam above).
- **Wallet-connect safety:** needs a Solana wallet connect (Phantom, Solflare, Backpack, Jupiter Mobile). **Never connect the burner wallet in a browser.** Use a fresh wallet; Jupiter Mobile creates its own self-custody wallet on-device.
- **Audit status:** at least one independent review (Nov 2026) could not confirm a full-scope independent audit of the whole product ecosystem — treat as unconfirmed, not as audited.
- **Rules fit:** no KYC, no account, free — fits deco's rules. Perps (250x leverage) and prediction markets are real-money gambling-adjacent products — skip.
- **US geo-restrictions** are reported for some Jupiter features — not relevant to deco (Indonesia).

### 5. Steps (from his Android phone)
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
- https://www.altcoinview.com/coin/jupiter
- https://malwaretips.com/blogs/jupiter-airdrop-scam/
- https://orcacrypto.io/exchanges/dex-viewers/jupiter/
- https://crypto-ranking.net/dex/jupiter/
- https://coinstats.app/news/52203e685dd8d158257a6f96c7441b4e7416bcc8c57268549b28467717e0811d_Jupiter-Exchange-Review-2026-Solanas-DeFi-Superapp-Explained/
- https://tradingagentstack.com/check/jupiter/
- https://www.appbrain.com/app/jupiter-mobile-solana-wallet/ag.jup.jupiter.android
- https://play.google.com/store/apps/details?id=ag.jup.jupiter.android&hl=en_US
- https://docs-cleanup.hummingbot-site.pages.dev/exchanges/gateway/jupiter/
- https://solana.codeguides.io/defi-integrations/swaps-with-jupiter/

---

## 3. Raydium — raydium.io

### 1. Official domain verification — ✅ CONFIRMED
- **Official domain is `raydium.io`.** Confirmed by:
  - **Official docs** (docs.raydium.io, opened live 2026-11-16): "Raydium.io is the official web app" — the docs explicitly state raydium.io is the only domain; apps/docs live on subdomains (perps.raydium.io, docs.raydium.io). "Any other variation is a scam site."
  - **CoinGecko / CoinMarketCap / HTX** — all list raydium.io as the official website; RAY mint `4k3Dyjzvzp8eMZWUXbBCjEvwSkkk59S5iCNLY3QrkX6R` cross-verified across CoinGecko, Solscan, Messari, and project docs.
  - **Official X: @RaydiumProtocol** (confirmed via HTX listing and project docs; note an older handle @Raydium also circulates — @RaydiumProtocol is the one the project links today).
  - **GitHub:** github.com/raydium-io.
  - Homepage opened live 2026-11-16 15:05 UTC ("Swap Raydium").
- **Lookalike / phishing risk:**
  - **`raydiumdex.cc`** surfaced in search results presenting itself as Raydium — NOT official. Do not use.
  - **"RADIUM" (no y)** tokens / sites are lookalikes — the project is Raydium, ticker RAY. A token calling itself RADIUM is not the official asset.
  - Fake Solana DEX clones are common; type raydium.io yourself, never follow links from ads/DMs.

### 2. What it is
- **Solana AMM / DEX** (real pools, not an aggregator). Launched February 2021 by a pseudonymous team; Solana's largest-TVL DEX (~$1.8B TVL Apr 2026; ~$1.08B on DeFiLlama Nov 2026; ~$323M 24h volume in-app, 5 Nov 2026).
- **Pool types:** AMM v4 (original constant-product, ~$300M TVL, no longer recommended for new pools), **CPMM** (modern constant-product, Token-2022 native, recommended default for new pools, all swap fees to LPs), **CLMM** (Uniswap-V3-style concentrated liquidity, dominant for deep pools). The old OpenBook order-book integration is **deactivated** — all traffic now flows through AMM curves only.
- **LaunchLab** (Apr 2025): permissionless token launchpad — tokens launch on a bonding curve, then graduate automatically into a CPMM pool. Deployment cost cut to ~0.03 SOL (Sep 2026). StonkFun migrated all launches to LaunchLab (Sep 2026).
- **Also:** liquidity farms, RAY staking, **Raydium Perps** (UI powered by Orderly Network), a bridge screen, public API (api-v3.raydium.io), TypeScript SDK + Rust CPI for builders.
- **RAY token:** governance/utility, max supply 555M, mint authority disabled. ~$1.41, ~$380M market cap, rank ~#113 (16 Nov 2026).
- **Ecosystem position:** ~60% of Jupiter's routed volume hits Raydium pools; most Solana wallets' in-app swaps route through Raydium. Non-custodial, open-source contracts, audited, ImmuneFi bug bounty.
- **Devnet:** partial deployment exists (CPMM / AMM v4 / CLMM demo pools, Farm v6) for SDK testing — thin liquidity, stale state, "don't rely on devnet for price discovery". Devnet program IDs are published in Raydium's docs/SDK (e.g. CPMM devnet `CPMDWBwJDtYax9qW7AyRuVC19Cc4L4Vcy4n2BHAbHkCW`).

### 3. Relevance to deco specifically
- **Touches Solana only** — mainnet in practice; devnet only via SDK/test pools, not as a usable web swap venue. No EVM, no BTC, no TRON.
- **His tokens:** DECO + DM are EVM ERC-20s — **not on Solana, not tradeable on Raydium**. DNFT likewise. No overlap.
- **Already using it indirectly:** if he ever swaps on Jupiter or in a Solana wallet's in-app swap, ~60% of that volume routes through Raydium pools. Direct use adds little for plain swaps — Jupiter aggregates Raydium + everything else.
- **Where it IS relevant to him as a builder:**
  - **LaunchLab** is the most relevant piece: he plans to launch tokens. A future Solana SPL token launch via LaunchLab (~0.03 SOL deploy) is a real option — but mainnet only, real money, needs his go-ahead.
  - **LP / pool architecture reference:** his sniper trades his own SimpleAMM pools on EVM testnets; Raydium's CPMM/CLMM is the Solana analogue and a good reference design. The Raydium SDK + devnet pools let him test Solana pool mechanics for free.
  - **Bug bounty:** Raydium runs an ImmuneFi bounty — in his hunting lane, though payouts are in USD/RAY/SOL/USDC and the scope is the core programs.
- **His wallet app:** no Solana swap yet; if one is added, Jupiter's API (which routes through Raydium) is the simpler integration than Raydium's SDK directly.

### 4. Risks / caveats
- **Fees:** standard AMM pools charge **0.25% per swap** (0.22% to LPs, 0.03% to RAY buybacks/treasury); CPMM sends all swap fees to LPs by default. Plus Solana network fees (~$0.001–0.01).
- **Slippage / thin pools:** small/new pools have brutal price impact. LaunchLab graduates and fresh memecoins are the worst — check pool TVL and price impact before any swap.
- **Impermanent loss:** providing liquidity can lose vs holding, especially in volatile pairs. CLMM ranges need active management.
- **Fake-token / rug risk — HIGH:** Raydium hosts liquidity for many newly launched tokens, including LaunchLab launches. New tokens carry high scam risk — verify the mint address every time; never buy on ticker/name alone.
- **MEV:** Solana has no public mempool, but MEV/front-running patterns still exist (different mechanics than Ethereum). Keep slippage tight.
- **Wallet-connect safety:** needs a Solana wallet connect (Phantom, Solflare, etc.). **Never connect the burner wallet.**
- **Rules fit:** no KYC, no account, free — fits. BUT: **Raydium's support happens on Discord** — outside deco's platform rule (no Discord). If he ever needs help, he can't use their official support channel; GitHub issues/docs are the fallback.
- **Geo disclaimer:** Raydium's terms exclude the US and several sanctioned countries/regions — Indonesia is fine.
- **Perps:** leveraged perpetuals via Orderly — real-money risk, skip.

### 5. Steps (from his Android phone)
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
- https://www.coinwy.com/p/raydium-review-2026.webm
- https://www.htx.com.pt/tokens/RAY/
- https://holder.io/coins/ray/
- https://www.altcoinbuzz.io/price/raydium
- https://everyinvestor.co.uk/research/radium-crypto-it-is-raydium-ray/
- https://github.com/raydium-io/raydium-docs-v1/blob/HEAD/solana-fundamentals/toolchain.mdx
- https://github.com/raydium-io/raydium-cp-swap/blob/HEAD/SECURITY.md

---

## Quick comparison

| | Matcha | Jupiter | Raydium |
|---|---|---|---|
| Type | DEX aggregator (0x) | DEX aggregator (Solana) | AMM / DEX (Solana) |
| Official domain | matcha.xyz ✅ | jup.ag ✅ | raydium.io ✅ |
| Chains | 16–17 EVM mainnets | Solana only | Solana only |
| Testnet usable? | No | Devnet via API only, thin liquidity | Devnet via SDK only, thin liquidity |
| Deco's chains touched | ETH, Base, Arb, OP, Polygon, BNB, Avax (mainnet only) | Solana mainnet/devnet | Solana mainnet/devnet |
| Deco's tokens touched | None | None | None |
| Fee | 0.25% most pairs (0% stable↔stable) + surplus capture | No protocol fee on basic swaps; pool fees 0.25–0.3% | 0.25% swap (0.22% LP / 0.03% buyback) |
| KYC / account | None | None | None |
| Android app | No (web only) | Yes — Jupiter Mobile, Raccoon Labs | No (web only) |
| Verdict | **WATCH** | **USE** (with care) | **WATCH** |

**Cross-cutting note for deco:** none of the three touches his DECO/DM/DNFT tokens (all on EVM testnets those sites don't support) or his BTC/TRON chains. All three are mainnet-first — real money, fresh wallet only, never the burner. Jupiter is the only one with a real Android app and the only one that fills a gap in his wallet app (Solana swaps).
