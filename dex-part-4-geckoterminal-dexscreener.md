# DYOR Part 4 — GeckoTerminal & DexScreener

**Researched:** Mon 2026-11-16 (GMT+7) · **Method:** research only — public pages/docs read via text fetch (`browser.search` / `browser.open`). No logins, no wallet connects, no signatures, no spending, no joining anything. No live browser was used; no website "visits" are claimed, only text fetches.
**For:** deco — crypto builder. Motto: DYOR, don't trust — verify. Rules: free only, no KYC, only X/GitHub/Telegram; NEVER connect the burner wallet in a browser; testnet = free play, mainnet = real money (needs his go-ahead).

**Headline:** Both sites are analytics/charting tools, NOT exchanges — neither one executes swaps. Both are free to browse with no account and no wallet connection. GeckoTerminal is the stronger tool for deco: widest chain coverage (224 networks), the only one of the two that indexes a testnet he uses (Sepolia), confirmed Arc + Robinhood Chain mainnet coverage, and a built-in safety score. DexScreener is faster for brand-new pairs and is the only one of the two confirmed to cover TRON — but its Trending list is pay-to-play and it is heavily targeted by phishing clones.

---

## 1. GeckoTerminal — geckoterminal.com

### 1. Official domain verification — ✅ CONFIRMED

- **Official domain is `geckoterminal.com`** (also `www.geckoterminal.com`). Confirmed three ways:
  - **CoinGecko's own knowledge base** calls GeckoTerminal "a DEX tracker built by CoinGecko" and links to `www.geckoterminal.com`.
  - **Its own About page** (on geckoterminal.com): "Launched in 2021 by the team behind CoinGecko."
  - **Official X:** `@GeckoTerminal` — https://twitter.com/GeckoTerminal — listed by CoinGecko's knowledge base as the official X account, alongside Telegram https://t.me/geckoterminal. (Both are on deco's allowed platforms: X and Telegram.)
- **Operator:** Gecko Labs Pte. Ltd., Singapore (per Flexe.io's Nov 2026 comparison, checked against the site's own pages).
- **CoinMarketCap cross-check:** CoinMarketCap's own academy article on DEX data APIs treats CoinGecko/GeckoTerminal as an established, legitimate provider ("best broad alternative… widest on-chain footprint"). No CMC "official link" page for GeckoTerminal was found, but CMC recognition plus the direct CoinGecko confirmation is strong.
- **Lookalikes:** No specific fake GeckoTerminal domain was found in this research — but fake screener domains are common across the whole category (see the DexScreener clone list below), and CoinGecko's knowledge base explicitly warns: "listing on GeckoTerminal is FREE… You should also not trust any DMs/links." Anyone charging for a GeckoTerminal listing (other than the official $199 Fast Pass verification, see §4) or DMing about it is a scammer.
- **Historical caution:** In Jan 2024 the official X accounts `@CoinGecko` and `@GeckoTerminal` were briefly compromised and used to push a fake "GCKO" token airdrop (phishing link). Lesson: even the real accounts can be hacked — never click airdrop/claim links from any post, even an official-looking one. GeckoTerminal has no token.

### 2. What it is

- **Type:** DEX analytics / pool tracker (by CoinGecko). NOT a DEX, NOT an aggregator — it does not execute trades.
- **Coverage (checked 11 Nov 2026):** 224 networks, ~2,037 DEXes, ~54.8M pools, millions of tokens. The widest chain coverage of any screener checked. Network IDs include `eth`, `base`, `arbitrum`, `optimism`, `polygon_pos`, `bsc`, `avax`, `solana`, `robinhood`, `arc`.
- **Key features:**
  - Pool tables per network and per DEX: price, liquidity, volume, transactions, market cap, FDV, holders, age.
  - TradingView-based candle charts + trade history per pool; OHLCV data (1m/5m/15m, 1h/4h/12h, daily).
  - Trending pools, Top Gainers, New Pools feed, narrative Categories, "Revival Radar".
  - DEX rankings and Chain rankings (TVL, 24h volume, transactions, pools, tokens).
  - Watchlists and alerts (no account needed to browse; sign-in syncs across devices).
  - **GT Security Score (0–100) per pool** — liquidity/activity, trader interest, supply concentration (top-10 holders, dev holdings, Solana cluster/sniper/bundler share), rug-risk checks (honeypot, buy/sell tax, proxy/unverified contract, mint & freeze authority, LP lock), identity/community. Bands: 70–100 healthy, 50–70 check by hand, 0–50 low. Plus 10 documented security indicators (honeypot, very low liquidity, high buy/sell fee, mintable, freezable, top-10 share, dev holdings, LP lock, address clusters, early bot buyers). Security data comes from GoPlus and De.Fi. Exact score weights are NOT published (deliberately, to make it harder to game).
  - **Stock Pairs APR Tracker** — ranks fee APR, 24h fees and TVL across stock-paired pools on Uniswap DEXes on Robinhood Chain (launched ~11 Sep 2026).
  - Free public REST API (beta, no key): networks, DEXes, pools, new/trending pools, token price/metadata, trades, OHLCV. Rate limit reported as ~10 calls/min on the API page; one independent doc check (Sep 2026) recorded 30 calls/min — treat ~10/min as the safe assumption.
- **Swap/trade functionality:** NONE natively. Reviews are explicit: "No trading. You research here and buy elsewhere." Pool pages say "You can buy and trade X on [Uniswap/PancakeSwap/…]" — those are outbound links to the actual DEX (or bots like Maestro/OKX DEX), not in-site execution. (Its disclaimer mentions "token swap functionalities" in passing, but no built-in swap was found — do not expect one.)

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

- **His tokens:** DECO + DM live on Arc / Robinhood / LitVM / Velana **testnets** — none of those testnets are indexed, so **his tokens will NOT appear on GeckoTerminal today**. DNFT is an NFT, not a DEX pair — out of scope for both sites. His SimpleAMM pools are custom contracts on testnets — doubly out (unsupported network + not a tracked DEX).
- **Concrete paths where he COULD appear:** (a) If he ever deploys a DECO/DM pool on **Uniswap V3 on Sepolia**, GeckoTerminal would index it automatically (Sepolia testnet is supported, listing is automatic once a pool has trades). (b) If he launches on **Arc mainnet or Robinhood Chain mainnet** Uniswap pools, GeckoTerminal would chart them — but that is mainnet = real money = needs his explicit go-ahead first.
- **Useful now:** checking real mainnet tokens/pools before any mainnet move; GT Score as a second opinion on any token; tracking Robinhood stock-token pools (APR tracker); free API as a price-data source for his own tools (keyless, ~10 calls/min).

### 4. Risks / caveats

- **Raw, unmoderated data.** CoinGecko's own words: GeckoTerminal "provides raw and unmoderated data for millions of tokens and trading pairs. Please perform your own research and judgment before making any on-chain transactions." Listing ≠ legitimacy. Scam/honeypot pairs appear automatically.
- **GT Score is a signal, not a guarantee.** It can't see off-chain team behaviour or a planned dump; weights are unpublished; compare scores only within the same chain; scores are per-pool, not per-token.
- **No trading on-site = no direct MEV/sandwich/slippage risk from GeckoTerminal itself.** Those risks apply when he actually trades a thin pool found here, on mainnet, via his wallet/Uniswap. Thin pools + front-running bots = fills worse than the chart suggests.
- **Fees:** browsing is free; no account, no wallet, no KYC needed. Paid extras exist but are all outside deco's free-only rule — **skip them**: Fast Pass token verification $199 (only needed if he wants his token in Trending Cards), paid CoinGecko API plans from ~$29–35/mo (only raises API rate limits from ~10 to 250–300 calls/min). He doesn't need either.
- **Wallet-connect safety:** the real site never asks for a wallet connection to browse. Never connect the burner wallet to it (or any lookalike). No seed phrase, no signatures — ever.
- **Ownership watch:** in Jan 2026 CoinDesk reported CoinGecko was weighing a sale valued at ~$500M; no buyer announced as of Oct 2026. A new owner could change ranking/ad policies — recheck if a deal is announced.
- **Data reliability:** prices come from on-chain trades; testnet pool "USD" values are nonsense (test tokens have no value — e.g. a Sepolia USDT/USDT pool shows $874K "liquidity" in worthless test tokens). Never read testnet dollar figures as real money.

### 5. Steps (Android phone)

1. **Install the official app** (recommended): Google Play → "GeckoTerminal: DEX Tracker" by **CoinGecko** (package `com.geckoterminal.www.twa`, ~230K installs, updated 1 Nov 2026). It's a Trusted Web Activity — the site in an app shell. Or use mobile Chrome at `geckoterminal.com` — **type it yourself and bookmark it**; never follow a link from a DM, ad, or search ad.
2. **No account, no wallet.** Open the app/site — everything readable immediately. Do not sign in anywhere, do not connect any wallet.
3. **Pick a chain** from the network list (e.g. Ethereum, Base, Robinhood, Arc, or Sepolia Testnet).
4. **Search by contract address** (paste the exact address from the project's official X/GitHub — never search by name/ticker alone; copycats share names). Open the pool with the most liquidity.
5. **Read the pool page:** price chart, liquidity, 24h volume, transactions, holders — then the **GT Security Score + security indicators** (honeypot? mintable? LP locked? top-10 concentration?) before believing anything.
6. **Use Trending / New Pools only as a discovery feed**, and cross-check anything interesting on a second tool (DexScreener for a second chart, an explorer for the contract).
7. **Watchlist/alerts:** star pools to watch; set price alerts for levels in his plan. Keep lists small and per-chain.
8. **To trade (mainnet only, real money — his go-ahead required):** leave GeckoTerminal and use his own wallet app (Uniswap V3) or the DEX itself. GeckoTerminal never executes the trade.

### 6. Verdict — ✅ USE

Free, widest coverage of any screener, the only one of the two that touches a testnet he uses (Sepolia) plus confirmed Arc and Robinhood Chain mainnet, and its GT Score is a genuinely useful safety second opinion — with no paid trending tilting what he sees.

---

## 2. DexScreener — dexscreener.com

### 1. Official domain verification — ✅ CONFIRMED (with one gap)

- **Official domain is `dexscreener.com`**. Confirmed by:
  - **Official docs** at `docs.dexscreener.com` (opened live — FAQ page confirms the project, its no-token stance, its own indexer, and links the official iOS/Android apps).
  - **Operator:** DEX Screener, Inc., a Delaware company (per its terms, last updated 26 Apr 2025; also the named developer on Google Play, support@dexscreener.com).
  - **Official subdomains:** `docs.dexscreener.com` (docs), `marketplace.dexscreener.com` (paid products — Enhanced Token Info, Boosts). Paid products are ONLY bought there.
  - **CoinMarketCap cross-check:** CoinMarketCap's academy article on DEX data APIs lists DexScreener as an established provider ("best lightweight option for fast search, pair lookups, and quick discovery"). CoinGecko does not publish a link page for DexScreener (it's a competitor's product), so the CMC recognition + docs + Play Store record carry the verification here.
- **⚠️ Gap — official X account NOT verified in this research.** DexScreener's docs FAQ (opened live) lists no social accounts, and no authoritative source in this research confirmed an official X handle. Do NOT trust any X account claiming to be DexScreener — verify from links on dexscreener.com itself. (A post referencing `@dexscreener` was seen, but that is not verification.)
- **No token — confirmed by its own docs:** "No, DS doesn't have a token. If you come across a token or pre-sale claiming to be related to DEX Screener then it's likely a scam." Any "DexScreener token," airdrop, or presale = scam. (Ironic proof of the fake-token problem: a token literally named "GeckoTerminal" was spotted listed on DexScreener itself — automatic listing means brand-impersonator tokens appear on both sites.)
- **Lookalike/phishing domains — HEAVY, documented evidence:**
  - Clones seen in Bing results for "dexscreener" (Nov 2026 check): `all-dexscreener.com`, `dex-srceener.ink`, `dexscerener.trade`, `dexscreenerv2.dev`, `sol-dex-screener.ink`, `dexscreenre.github.io`, plus a `sites.google.com` page titled "Official Site, Log In" — which Google's AI Overview even cited as a source. Neither search engine showed a warning next to any clone.
  - PhishDestroy flagged `dexscreener.co.com` as **critical phishing** (first detected 26 Mar 2026, impersonating Trust Wallet) and `votedexscreener.app`, a fake "Dexscreener | Voting" page (21 Feb 2026). Same pattern: `dexscreener-lists`, `dexcreener-listing`, `dexcsreener` misspellings.
  - Common lures: "vote for your token," "claim a free Boost," "verify your listing," "list your token" — pages that ask you to **connect a wallet and sign**. The real DexScreener never needs a wallet connection to browse, list, or vote.

### 2. What it is

- **Type:** DEX analytics / pair screener. NOT an exchange, NOT an aggregator — it does not hold funds or execute trades. Trades happen on the DEX itself, from your own wallet.
- **Coverage:** 64 chains in the sidebar (Oct 2026 count); 60+ chains per its Play listing; 80+ chains per API docs (figures vary by source — the sidebar count is the most concrete). Includes Solana, Ethereum, BSC, Base, Arbitrum, Polygon, Optimism, Avalanche, TON, Sui, **Tron** (`chainId: tron`), and Robinhood Chain (`chainId: robinhood`). Hundreds of DEXes (Uniswap, Raydium, PancakeSwap, Orca, Aerodrome, SushiSwap, Trader Joe, …). ~$10B 24h volume / ~40M 24h transactions across tracked pairs (Nov 2026 snapshots).
- **Key features:**
  - Pair tables: market cap, price, age, transactions, volume, traders, price change (5m / 1h / 6h / 24h), liquidity.
  - TradingView-based charts + recent trades, liquidity and token details per pair.
  - New Pairs feed (filterable by liquidity, age, market cap), Trending, Gainers, **Metas** (themed token groups curated by moderators/community — e.g. Cat, AI, Dog, Stonks).
  - Watchlists (available without an account; sign-in syncs across devices), price alerts, multicharts.
  - Free keyless API: 300 req/min on pair/search endpoints, 60 req/min on profile/boost endpoints. No OHLCV candles, no trades feed, no historical data — live snapshots only. Terms prohibit using the API to build a competing product.
  - iOS + Android apps (see §5).
- **Swap/trade functionality:** NONE. "DEX Screener is not an exchange. You execute trades on the DEX where the pair trades, from your own wallet, often through an aggregator." It is a research/discovery layer only.
- **Side note — Moonshot:** DexScreener launched Moonshot, a Solana token launchpad, in Jun 2024; Jupiter acquired a majority stake in Jan 2025. No documented preferential treatment of Moonshot tokens on DexScreener, but the history is worth knowing. Not something deco needs.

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

- **His tokens:** DECO + DM are testnet-only (Arc/Robinhood/LitVM/Velana testnets) — DexScreener indexes no testnets, so **his tokens will NOT appear here at all**. DNFT (NFT) is out of scope. His SimpleAMM pools (custom contracts, testnets) will not appear either.
- **Useful now:** fastest chart for almost any **mainnet** pool — e.g. checking the real Uniswap V3 pools his wallet app swaps on (Ethereum/Base/Arbitrum/Optimism/Polygon), tracking Robinhood Chain mainnet pairs, checking TRON mainnet pairs (SunSwap), and new-pair discovery on Solana/mainnet EVM. Pairs appear within minutes of their first trade — faster than GeckoTerminal for brand-new launches.
- **Not useful for:** anything testnet, anything about his own tokens today, safety scoring (it has none — see §4).

### 4. Risks / caveats

- **Trending is pay-to-play — the single biggest caveat.** Projects buy **Boosts** ($99–$3,999; 12–24h packs that *multiply* a token's Trending Score; 500+ active Boosts = gold ticker) and **Enhanced Token Info** ($299; logo, description, socials — verified info also lifts the Trending Score). DexScreener's own docs say Boosts "temporarily increase a token's Trending Score." A polished profile + gold ticker = a marketing budget, not a safety check. Treat Trending as an ads board, never as a quality signal. (All of these are paid → outside deco's free-only rule anyway. He must not buy Boosts/ETI.)
- **Automatic, unmoderated listing.** A token appears "as soon as it is added to a liquidity pool and has at least one transaction" — with no human moderation. Scam tokens, honeypots (buy but can't sell), and copycat tickers sit next to real projects within seconds of launch. Being listed says nothing about legitimacy.
- **No safety score.** Unlike GeckoTerminal's GT Score, DexScreener documents no security scoring. Always cross-check a token on GeckoTerminal (GT Score) and/or a scanner like RugCheck before touching it: contract address vs the project's official X, liquidity + whether it's locked, buys AND sells in trade history (no sells = possible honeypot), top-holder concentration, mint/freeze authority (Solana).
- **Wash trading / bot volume.** Volume and transaction counts can be faked by bots; a big price move on a handful of transactions is often one wallet moving its own token. Watch makers and liquidity, not just volume.
- **No trading on-site = no direct MEV/sandwich/slippage risk from DexScreener itself.** Those hit when trading thin pools found here on mainnet: front-running/sandwich bots, slippage in low-liquidity pools. Use the filters (min liquidity, min age, min transactions) to cut the noise.
- **Phishing is the main threat to the user (see §1).** Type `dexscreener.com` yourself, bookmark it, treat any DexScreener page reached from an ad, DM, or Telegram link as hostile. Never connect a wallet to browse — the real site never asks. Never "vote," "verify," or "claim a Boost" by signing anything.
- **Fees:** browsing, charts, watchlists, alerts, apps, API are all free. No KYC for browsing. (Direct ad deals start at $100,000 and require KYC — irrelevant to deco; ignore.) In-app purchases exist in the Android app (paid visibility products) — do not buy.
- **Ads on-site:** DexScreener runs ads/sponsored placements (unlike GeckoTerminal, which showed none when checked). Don't click them.
- **Platform rules fit:** no Discord needed (its docs say it has no Discord bots); X/Telegram only where the *tokens* link them, not the site itself. No account needed to browse.

### 5. Steps (Android phone)

1. **Install the official app** (recommended): Google Play → "DEX Screener" by **DEX Screener, Inc.** (package `com.dexscreener`, 1M+ downloads / 3.1M installs per AppBrain, 4.4★ from ~12K reviews, updated 31 Oct 2026). Or mobile Chrome at `dexscreener.com` — **type it yourself and bookmark it**. Never search-and-click: clones occupy top search/ad slots.
2. **No account, no wallet.** Browse immediately. Do not sign in, do not connect any wallet, do not "vote" or "verify" anything.
3. **Pick a chain** from the sidebar (e.g. Ethereum, Base, Solana, Tron, Robinhood).
4. **Search by contract address** — paste the exact address from the project's official X/GitHub. Never trust a name/ticker match alone.
5. **Filter before browsing:** on New Pairs / Trending, set a minimum liquidity (e.g. >$50K on Solana is one guide's illustrative starting point), an age window (skip the first hours), and a minimum transaction count. This cuts thousands of junk pairs to a short list.
6. **Check before believing:** contract address match, liquidity size + lock status, both buys and sells in trades, holder concentration, and — always — a second opinion on GeckoTerminal (GT Score) before any mainnet action.
7. **Ignore gold tickers and Boost counts** as quality signals; ignore the Trending rank as a safety signal. Use watchlists + price alerts for pairs worth following.
8. **To trade (mainnet only, real money — his go-ahead required):** leave DexScreener and use his own wallet app (Uniswap V3) or the DEX itself. DexScreener never executes the trade.

### 6. Verdict — ✅ USE (with strict rules)

The fastest free chart for almost any mainnet pool, and the only one of the two confirmed to cover TRON — but Trending is paid advertising and phishing clones are everywhere, so: type the URL yourself, never connect a wallet, ignore Trending as a quality signal, and always cross-check on GeckoTerminal.

---

## Side-by-side

| | GeckoTerminal | DexScreener |
|---|---|---|
| Official domain | geckoterminal.com ✅ | dexscreener.com ✅ |
| Run by | CoinGecko team (Gecko Labs Pte. Ltd., Singapore) | DEX Screener, Inc. (Delaware, US) |
| Type | DEX analytics — no trading | DEX analytics — no trading |
| Chains | 224 networks (verified count, Nov 2026) | 64 in sidebar / 60–80+ claimed |
| Arc mainnet | ✅ Confirmed (`arc`) | ⚠️ Likely (added ~late Sep/Oct 2026 — verify live) |
| Robinhood Chain mainnet | ✅ Confirmed + Stock APR tracker | ✅ Confirmed (`robinhood`) |
| TRON mainnet | ⚠️ Unconfirmed | ✅ Confirmed (`tron`) |
| Testnets | ✅ Sepolia only (of his chains) | ❌ None found |
| His tokens (DECO/DM/DNFT) | ❌ Not listed (testnet + NFT) | ❌ Not listed (testnet + NFT) |
| Safety scoring | ✅ GT Score 0–100 + 10 indicators | ❌ None documented |
| Paid influence on rankings | None documented (Trending = verified tokens only) | Yes — Boosts $99–$3,999 + ETI $299 tilt Trending |
| Free API (no key) | ✅ ~10 calls/min, incl. OHLCV + trades | ✅ 300/min pairs/search, 60/min profile; snapshots only, no OHLCV |
| Android app | ✅ Play: `com.geckoterminal.www.twa` (CoinGecko) | ✅ Play: `com.dexscreener` (DEX Screener, Inc.) |
| Cost to browse | Free, no account, no wallet, no KYC | Free, no account, no wallet, no KYC |
| Phishing pressure | Category-wide risk; no specific GT clone found | Severe — many documented clones |
| Verdict | **USE** (primary) | **USE** (secondary, with strict rules) |

## How deco should use them together

1. **Default to GeckoTerminal** for research: widest coverage, GT Score safety check, no paid trending, Sepolia testnet, Arc + Robinhood mainnet.
2. **Use DexScreener for speed**: brand-new pairs (fastest indexing), TRON mainnet pairs, and a second chart when GT is slow or missing a pool.
3. **Never trust either site's listing as endorsement.** Both list automatically and without moderation. Contract address from the project's official X/GitHub is the only identity check that counts.
4. **Never connect a wallet to either site.** Both are read-only by design; any page asking for a connection or signature is a clone or a scam.
5. **His own tokens won't show up on either** until/unless there's a pool on a supported network + DEX (Sepolia Uniswap V3 would appear on GT; Arc/Robinhood mainnet Uniswap pools would appear on GT and likely DexScreener — mainnet needs his go-ahead).

## What could NOT be verified (gaps)

- DexScreener's official X handle — not listed in its docs; do not assume any handle is official.
- GeckoTerminal TRON support — no evidence found either way; DexScreener covers TRON, so use that for TRON pairs.
- DexScreener Arc support — evidence points to yes (Oct 2026), but it was "not yet" on 15 Sep 2026; confirm live on the site before relying on it.
- Base Sepolia / Arbitrum Sepolia / OP Sepolia / Hoodi / Arc testnet / Robinhood testnet / Amoy / Solana devnet / TRON Nile on either site — no evidence found; treat all as NOT indexed.
- Neither site's chain list was fully enumerated (224 and 64 entries respectively); absence claims above mean "no evidence found in this research," not proof of absence. The Sepolia-testnet finding for GeckoTerminal is positive evidence (live pool page opened); the rest are absence-of-evidence.

## Verified sources (all opened live via text fetch or returned by search — no guessed URLs)

**GeckoTerminal — official / primary**
- https://www.geckoterminal.com/about-us — About page: launched 2021 by the CoinGecko team; features, milestones (opened live)
- https://support.coingecko.com/articles/4321639679-what-is-geckoterminal — CoinGecko KB: "a DEX tracker built by CoinGecko… raw and unmoderated data… listing is FREE" (opened live)
- https://support.coingecko.com/articles/3155554329-does-geckoterminal-have-any-social-media-platforms — CoinGecko KB: official X https://twitter.com/GeckoTerminal, Telegram https://t.me/geckoterminal (opened live)
- https://www.geckoterminal.com/sepolia-testnet/pools/0xee78f4185b03bc2afc8c935730a24dd175834768 — live Sepolia testnet pool page, Uniswap V3 (Sepolia Testnet) (opened live)
- https://www.geckoterminal.com/dex-api?ref=blog.colosseum.org — GeckoTerminal API page (search result)

**GeckoTerminal — coverage / reviews**
- https://solbotrank.com/reviews/geckoterminal-review — GT Score mechanics, 10 security indicators, no-trading, safety (opened live; facts checked Oct 2026)
- https://flexe.io/blog/dex-screener-tools/ — 11-screener comparison, checked 11 Nov 2026: GT 224 networks / 2,037 DEXes, API ~10/min, Fast Pass $199 (opened live)
- https://cryptomarkets.tools/tools/geckoterminal — 228 networks counted from API (Sep 2026); Stock APR tracker on Robinhood Chain; GT Security Score (search result)
- https://blockchain.news/flashnews/geckoterminal-stock-pairs-apr-tracker-launches — Stock Pairs APR Tracker launch, 11 Sep 2026 (search result)
- https://github.com/pgen0x/azimuth/commit/4e5cae71d600c19c51650cb5df035451b63bc408 — GeckoTerminal `/networks/robinhood/new_pools` verified working, Jul 2026 (search result)
- https://bitquery.io/blockchains/robinhood-chain-api — GT network id `robinhood`, DexScreener chainId `robinhood` (checked 7 Sep 2026) (search result)
- https://github.com/frogeth/opentrench/commit/d95f6fad3c17fc426bd03936573a45906498844b — "GeckoTerminal lists [Arc]… as `arc`; Dexscreener does not yet" (15 Sep 2026) (search result)
- https://www.cryptowalletbasics.com/arc-chain-price-market-data-api-guide/ — CoinGecko/GeckoTerminal API guide for Arc token prices (search result)
- https://coinpaprika.com/education/best-free-dex-api-2025-dexpaprika-vs-dextools-vs-geckoterminal-vs-dexscreener-vs-birdeye — API comparison, checked 18 Sep 2026: GT 229 networks, 30 calls/min documented (search result)
- https://wiki.bitsy.services/wiki/economics/defi/token-registration/geckoterminal/ — GT network IDs (`eth`, `base`, `arbitrum`, `optimism`, `polygon_pos`, `bsc`); 229 networks via API (search result)
- https://play.google.com/store/apps/details?id=com.geckoterminal.www.twa&hl=en — Google Play listing, by CoinGecko (search result)
- https://www.appbrain.com/app/geckoterminal-dex-tracker/com.geckoterminal.www.twa — 230K installs, updated 1 Nov 2026 (search result)
- http://cointelegraph.com/news/coingecko-x-accounts-compromised-phishing-attack?ref=news.risky.biz — Jan 2024 compromise of @CoinGecko + @GeckoTerminal, fake GCKO airdrop (search result)

**DexScreener — official / primary**
- https://docs.dexscreener.com/ — official docs FAQ (opened live): no token, own indexer, no human moderation, official iOS/Android app links
- https://dexscreener.com/page-19 — live DexScreener trending page snapshot (search result)

**DexScreener — coverage / reviews**
- https://solbotrank.com/reviews/dexscreener-review — ETI $299, Boosts, Moonshot/Jupiter, PhishDestroy phishing domains (opened live; facts checked Oct 2026)
- https://www.altrady.com/blog/crypto-trading-tools/dexscreener-guide — 60+ chains incl. Tron, Trending/Boosts mechanics, pre-trade checks (opened live; checked 28 Oct 2026)
- https://www.weex.com/help/articles/ifqk2yqrex0y1ry17a3wlo9a — data tool not exchange, no token, lookalike warning (search result)
- https://www.mexc.com/crypto-glossary/article/dex-screener-170846 — auto-listing rule, no token, impersonation warning (search result)
- https://moneywiki.app/wiki/d/dex-screener — DEX Screener Inc., free, no vetting, honeypots (search result)
- https://wiki.bitsy.services/wiki/economics/defi/token-registration/dexscreener/ — ETI $299, marketplace order form (search result)
- https://wiki.bitsy.services/wiki/economics/defi/token-registration/aggregators/ — aggregators vs pool trackers; CoinGecko upstream of GT (search result)
- https://safemoonarmy.org/whitepaper.pdf — "DexScreener, GeckoTerminal and DEXTools all chart this pool" (Arc Uniswap v4, 1 Oct 2026) (search result)
- https://github.com/nhutqui23091/oneliq/blob/HEAD/README.md — Arc project using GeckoTerminal + DexScreener pool data (search result)
- https://play.google.com/store/apps/details?id=com.dexscreener — Google Play listing, DEX Screener, Inc. (search result)
- https://www.appbrain.com/app/dex-screener/com.dexscreener — 3.1M installs, 4.42★, v2.9.45, updated 31 Oct 2026 (search result)

**Cross-checks (both)**
- https://coinmarketcap.com/academy/ru/article/who-is-the-best-on-chain-dex-data-apis-for-developers-in-2026 — CoinMarketCap academy: CoinGecko/GeckoTerminal "best broad alternative", DexScreener "best lightweight option" (search result)
- https://www.cryptowalletbasics.com/dexscreener-api-alternatives/ — DexScreener API: 9 endpoints, no OHLCV/history, 300/60 req/min, ToS competition clause (search result)
