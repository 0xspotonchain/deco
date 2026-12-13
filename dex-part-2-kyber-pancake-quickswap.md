# DYOR — DEX Research Part 2: KyberSwap, PancakeSwap, QuickSwap

**Researched:** Mon 2026-11-16 (GMT+7), by deco.muse (subagent)
**Method:** public pages/docs only, via text fetch (`browser.open`) and web search. No logins, no wallet connects, no signatures, no spending, no joining anything. No live browser was used — findings come from fetched page text and search results, not website visits.
**For:** deco — motto "DYOR, don't trust — verify". Rules applied throughout: free only, no KYC, only X/GitHub/Telegram (no Discord/Facebook/Instagram); NEVER connect the burner wallet in a browser; testnet = free play, mainnet = real money (needs his go-ahead).

---

## 1. KyberSwap — kyberswap.com

### 1. Official domain verification — ✅ CONFIRMED

- **Official domain is `kyberswap.com`.** Verified live: the site's own about page opened successfully and shows the KyberSwap product (70+ DEXs, 27+ chains, 20,000+ tokens, KNC token info, chain logos incl. Robinhood and Arc).
- **Cross-checks:**
  - Official X: **@kybernetwork** (x.com/kybernetwork), official Telegram: t.me/kybernetwork / t.me/officialkybernetwork (announcement channel repeatedly points to KyberSwap.com).
  - Official docs: **docs.kyberswap.com**; official site of the parent project: kyber.network.
  - CoinGecko: KNC page at coingecko.com/en/coins/kyber-network-crystal lists kyberswap.com; CoinMarketCap: coinmarketcap.com/currencies/kyber-network-crystal-v2/.
  - GitHub: github.com/KyberNetwork (interface repo public).
  - ScamAdviser: kyberswap.com domain registered 2018-08-19, "seems legit and safe to use".
- **⚠️ Known phishing / lookalike domains (do NOT use):**
  - `kyberwsap.cc` — typosquat ("wsap" = transposed "swap"), was the **#1 Bing result** for "kyberswap" in March 2026; gate domain for a wallet drainer hosted at `app.kyberwsap.info`. Documented by Hostile Infra, March 2026.
  - `app.kyberwsap.bond` and `kyberswap-kyber-swap.com` — reported as phishing in uBlockOrigin/uAssets issue #31086.
  - `kyberswap.co` — ScamAdviser trust score 5/100, flagged as possible malware by Gridinsoft / DNSFilter.
  - Fake airdrop emails from `airdrop@kyber.network` — warned about by Kyber's own Telegram channel.
  - KyberSwap's own help center warns scammers buy Google Ads impersonating KyberSwap.com — **never click a search ad; type the URL or use a bookmark.**

### 2. What it is

- **DEX aggregator + liquidity platform** (not a single-pool DEX). Its Aggregator routes a swap across **650+ liquidity sources / 70+ DEXs** on **27+ chains** (homepage; docs/blog variously say 17–21 chains — coverage keeps growing), splitting orders across venues for the best rate.
- **Chains supported (mainnet, EVM):** Ethereum, BNB Chain, Base, Arbitrum, Optimism, Polygon, Avalanche, Linea, Scroll, zkSync, Mantle, Blast, Sonic, Berachain, **Robinhood Chain (chain ID 4663)** and **Arc (chain ID 5042)** — confirmed on the official homepage ("Powered by … Robinhood … Arc") and the official blog.
- **Key features:**
  - **Swap (aggregator)** — best-rate routing, no KyberSwap platform fee on swaps made directly on kyberswap.com (pool fees + gas still apply).
  - **Limit Orders** — set a target price; executes when hit.
  - **Stop Market** (launched Nov 2026) — stop-loss style orders, live on 9 chains incl. Ethereum, BNB, Base, Arbitrum, Optimism, Polygon, Avalanche, Robinhood Chain.
  - **Cross-chain Swap** — swap from a token on one chain to a different token on another; supports Solana, Bitcoin and NEAR as cross-chain endpoints, and routes into Arc from Ethereum, Robinhood Chain, Base, BNB, Arbitrum, etc.
  - **KyberEarn** — compares LP pools across protocols (on Robinhood Chain it surfaces Uniswap v3/v4 and PancakeSwap v3 pools, incl. FairFlow pools).
  - **KyberZap** — enter an LP position with a single token; **Smart Exit** — intent-based LP exit conditions.
  - **Honeypot + fee-on-transfer token detection** — warning pop-ups when buying/selling tax or honeypot tokens (14 chains).
- **Token:** KNC (Kyber Network Crystal) — governance/utility token, ERC-20 on Ethereum, contract `0xdeFA4e8a7bcBA345F687a2f1456F5Edd9CE97202`.
- **No testnet support found** — all documented chains and products are mainnet. No Sepolia / Base Sepolia / Arc testnet / Amoy presence.

### 3. Relevance to deco specifically

- **This is the most relevant of the three — the only aggregator here that covers Arc and Robinhood Chain.**
  - **Arc mainnet:** KyberSwap's Meta Aggregation Router V2 is deployed on Arc at `0x6131B5fae19EA4f9D964eAc0408E4408b66337b5` (same address as Ethereum). On Arc it offers Swap, Limit Orders and Cross-chain Swap — KyberSwap's own blog notes Uniswap on Arc does *not* currently offer limit orders or cross-chain swaps. Arc uses USDC as its native gas asset.
  - **Robinhood Chain mainnet:** full aggregator support; KyberEarn aggregates its pools (Uniswap v3/v4 ~90% of Robinhood DEX liquidity + PancakeSwap v3).
  - **Also covers:** Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain, Avalanche — i.e. every EVM mainnet in deco's list.
  - **Does NOT touch:** Sepolia, Hoodi, Base Sepolia, Arbitrum Sepolia, OP Sepolia, Amoy, Arc testnet, Robinhood testnet, LitVM, Velana, Bitcoin (except via cross-chain swap), Solana (except via cross-chain swap), TRON.
- **His tokens:** DECO + DM live on Arc/Robinhood/LitVM/Velana **testnets** — KyberSwap is mainnet-only, so it cannot trade them. If DECO/DM ever launch on Arc or Robinhood **mainnet** with liquidity in any DEX pool, KyberSwap would route to them automatically (aggregators don't need a listing — any pool with liquidity is routable).
- **His wallet app:** already swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon. KyberSwap would be a *better-rate alternative* on those same chains (it routes across Uniswap + everything else) and would **add swap coverage his app lacks: BNB Chain, Avalanche, Arc mainnet, Robinhood Chain mainnet**.
- **His sniper:** trades his own SimpleAMM pools — KyberSwap doesn't touch those. But its aggregator API (api.kyberswap.com/swap) is a public, documented API a builder could use for price discovery / route quotes.
- **Bottom line:** zero testnet use today; the mainnet value is real but only activates once deco funds mainnet (which needs his go-ahead).

### 4. Risks / caveats

- **Nov 2023 exploit:** KyberSwap Elastic (concentrated-liquidity AMM) was drained of ~**$48.8M** via a tick-boundary precision exploit. The **aggregator itself was never exploited** and traders were not drained, but LP funds were hit and compensation was only partial; Kyber cut its workforce ~50% afterwards. Elastic was wound down; the aggregator is the focus now. Audits by ChainSecurity, Omniscia, Spearbit, Hexens.
- **Fees:** no KyberSwap platform fee on swaps; you still pay the underlying pools' fees + network gas. Cross-chain swaps add bridge/provider fees — check the quote.
- **Slippage / MEV:** aggregator splitting reduces slippage vs a single pool, but thin/long-tail pairs still suffer price impact and sandwich risk, especially on Arc/Robinhood where liquidity is young. Use limit orders for size.
- **Fake tokens:** any token can have a pool; always paste the exact contract address, never trust a same-name search result. The built-in honeypot/tax-token warnings help but don't catch everything.
- **Wallet-connect safety:** non-custodial, no KYC, no account — fits deco's rules. But **NEVER connect the burner wallet**; use a fresh wallet if ever trading here. Phishing clones are aggressive (see §1) — bookmark the real domain.
- **Geo-blocking:** kyberswap.com + its aggregator API return HTTP 403 for BY, CU, IR, MM, RU, VE, VN. **Indonesia is NOT blocked.** Wallet screening is also applied (sanctioned addresses).
- **No rule conflicts:** no KYC, no Discord/Facebook/Instagram needed (it has them, but they're optional), free to use. Mainnet trades are real money — needs deco's go-ahead per his standing rule.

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

**Sources (all verified live via text fetch or search-result text):**
- https://kyberswap.com/about/kyberswap (opened live 2026-11-16)
- https://blog.kyberswap.com/best-place-to-buy-meme-coins-at-the-best-rate-in-2026/
- https://blog.kyberswap.com/what-is-the-best-place-to-trade-meme-tokens-on-arc/
- https://blog.kyberswap.com/what-is-the-best-place-to-provide-liquidity-on-robinhood-chain/
- https://blog.kyberswap.com/how-to-swap-on-kyberswap-com-a-beginner-friendly-guide-to-best-rate-token-swaps/
- https://docs.eco.com/sauce-sdk/reference/protocols/kyberswap (Arc router deployment)
- https://www.coingecko.com/en/coins/kyber-network-crystal (via Kyber blog + CoinEx listing)
- https://coinmarketcap.com/currencies/kyber-network-crystal-v2/
- https://www.hostileinfra.com/blog/invisible-to-everyone (kyberwsap.cc phishing)
- https://github.com/uBlockOrigin/uAssets/issues/31086 (phishing domains)
- https://www.scamadviser.com/fr/check-website/kyberswap.co
- https://support.kyberswap.com/hc/en-us/articles/14607069401625-How-to-Report-Scam-or-Phishing-Google-Ads
- https://restricted.cp0x.com/monitor/kyberswap (geo-blocking)
- https://www.swappas.org/service/kyberswap.html (2023 exploit summary, no-KYC)
- https://t.me/s/officialkybernetwork?before=2189 (official Telegram)

---

## 2. PancakeSwap — pancakeswap.finance

### 1. Official domain verification — ✅ CONFIRMED (with one fetch caveat)

- **Official domain is `pancakeswap.finance`** — confirmed by Wikipedia (Website: pancakeswap.finance, repo github.com/pancakeswap), CoinGecko/CoinMarketCap listings (official website field), the official docs at docs.pancakeswap.finance, developer docs at developer.pancakeswap.finance, and every independent review checked.
- **Cross-checks:**
  - Official X: **@PancakeSwap** (twitter.com/pancakeswap), Reddit r/pancakeswap, Telegram community.
  - CAKE token: BEP-20 on BNB Chain, contract `0x0e09fabb73bd3ade0a17ecc321fd13a19e81ce82` (BscScan).
  - GitHub: github.com/pancakeswap (open-source contracts + frontend).
- **⚠️ Fetch caveat:** a direct text fetch of https://pancakeswap.finance/ timed out on 2026-11-16, so the homepage itself was verified through the sources above rather than a live open. The domain's official status is not in doubt — it is corroborated by Wikipedia, CoinGecko/CMC, and the project's own docs subdomains.
- **⚠️ Known phishing / lookalike domains (do NOT use):**
  - Any `.com` / `.org` / other-TLD variant — the real site is **`.finance` only**. Multiple guides warn "dozens of fake PancakeSwap sites" and fake copies in search ads.
  - `v3-pancake.pro` and `bsc-pacnakefi.pro` ("pacnake" = transposed "pancake") surfaced in search results dressed as PancakeSwap guides — **not official domains, avoid**.
  - No official mobile app exists — any "PancakeSwap app" in a store is fake; the only legitimate access is the website.

### 2. What it is

- **Multi-chain AMM DEX** — the largest DEX on BNB Chain, launched September 2020 as a Uniswap fork; now one of the top DEXs by volume overall.
- **Chains supported (11 mainnet, per Nov 2026 review):** BNB Chain, Ethereum, Base, Arbitrum, **Solana**, **Robinhood Chain**, Monad, Aptos, zkSync, Linea, opBNB — **plus Arc**: PancakeSwap's own developer docs list Infinity contract addresses for Arc, and the Oct 2026 governance "fee flip" switched Arc on 2026-11-12. **No Optimism, no Polygon.**
- **Key features:**
  - **Swap + Smart Router** — splits/routes orders across V2, V3, StableSwap and Infinity pools, plus integrated market makers on BNB Chain/Ethereum.
  - **Pools:** V2 (flat 0.25% fee), V3 (concentrated liquidity, tiers 0.01% / 0.05% / 0.25% / 1%), **Infinity** (launched April 2025 — hook-based, custom/dynamic fees, concentrated-liquidity + Liquidity Book pool types; live on BNB Chain and Base, contracts also on Robinhood/Arc/Sepolia).
  - **Limit orders** — fee-earning, built on Infinity (launched Sept 2025); $50 minimum size on BNB Chain, maker earns 0.1% when filled.
  - **Farms + staking** — stake LP tokens / CAKE (note: farm emissions ended April 2025; revenue now goes to CAKE buy-and-burn).
  - **Perpetuals, Prediction market, Lottery, NFT marketplace, tokenized stocks** — extra products; perps/prediction/lottery are leveraged/gambling products (see Risks).
  - **PancakeSwap X** — intent-based / Dutch-auction order fills (gasless-style swaps via solvers).
- **Token:** CAKE — governance + utility; ~$1.86, ~$610M market cap, ~328M circulating, 400M max supply (Nov 2026); net deflationary since Sept 2023.
- **Testnet:** PancakeSwap's **developer docs list real testnet deployments** — V3 Universal Router on Sepolia (`0x6A3d58cc25a92d90Fa3a8f0f5d5e75AD01ccd7a6`), Arbitrum Sepolia, Base Sepolia, BSC testnet, Scroll Sepolia; Infinity contracts on BNB Testnet + Sepolia. The frontend changelog also added Sepolia / Base Sepolia / Arbitrum Sepolia support. **Caveat:** these are developer-facing contract deployments — no source confirmed the public web UI offers a usable testnet swap flow with liquidity, so treat testnet use as "contracts exist, UI/liquidity unverified".

### 3. Relevance to deco specifically

- **Touches these of deco's chains (mainnet):** BNB Chain ✅, Ethereum ✅, Base ✅, Arbitrum ✅, Solana ✅, Robinhood Chain ✅, Arc ✅. **Does NOT touch:** Optimism, Polygon, Amoy, Hoodi, LitVM, Velana, TRON, Bitcoin.
- **Fills a real gap in his wallet app:** his app swaps via Uniswap V3 on Ethereum/Base/Arbitrum/Optimism/Polygon but has **no swap on BNB Chain or Avalanche**. PancakeSwap is *the* default DEX on BNB Chain — the deepest BNB liquidity anywhere. (Avalanche still uncovered by all three sites' swap UIs except KyberSwap's aggregator.)
- **Robinhood Chain + Arc:** PancakeSwap v3 pools exist on Robinhood Chain (surfaced by KyberEarn) and Infinity contracts are deployed on Arc — but for these two chains KyberSwap's aggregator routes across PancakeSwap *plus* Uniswap, so KyberSwap is the better front door there.
- **Solana:** PancakeSwap runs on Solana mainnet too (v3 tiers 0.01%–4%) — a second Solana DEX option alongside whatever his app uses. But his Solana activity is devnet-focused; mainnet SOL swaps are real money.
- **Testnet angle:** the Sepolia / Arbitrum Sepolia / Base Sepolia / BSC-testnet router deployments are the most testnet-friendly of the three sites — but with no confirmed public UI or testnet liquidity, this is a builder lead (e.g. deploy a DECO pool against a testnet router via script) rather than something deco can tap on his phone today.
- **His tokens:** DECO/DM/DNFT are on Arc/Robinhood/LitVM/Velana testnets — not tradeable on PancakeSwap's mainnet UI. If DECO/DM ever go to BNB Chain mainnet, PancakeSwap would be the natural home (deepest BNB liquidity, permissionless pool creation).
- **His sniper:** unrelated — it trades his own SimpleAMM pools.

### 4. Risks / caveats

- **Fees:** V2 0.25% flat; V3 0.01–1% by tier; Infinity custom/dynamic (static CLAMM fees technically capped at 100%, LBAMM at 10% — caps, not defaults; always read the pool's fee before swapping). No separate interface fee. Multi-hop routes charge a fee per hop. Gas is separate and cheap on BNB Chain (well under a cent; 0.05 gwei min gas price).
- **Slippage / MEV:** BNB Chain is notorious for sandwich bots and sniper bots on new/low-liquidity pairs. Keep slippage tight (0.5–1% default), avoid large trades on thin pairs, and never ape a just-launched token.
- **Fake-token risk — HIGH on BNB Chain:** anyone can create a token and pool with any name/ticker. Countless scam/honeypot tokens impersonate real projects. Only swap by pasting the verified contract address from BscScan/CoinGecko; never trust the token search list on name alone.
- **Perps / Prediction / Lottery:** leveraged and gambling products — easy ways to lose money fast. Not part of any sensible plan; skip them.
- **Wallet-connect safety:** non-custodial, no registration, no KYC — fits deco's rules. **NEVER connect the burner wallet.** Note BNB Chain runs on 21 active validators and has been halted before — it trades decentralisation for speed.
- **Security record:** audited by CertiK, PeckShield, SlowMist; no core-contract exploit on the scale of Kyber's Elastic incident in the sources checked. Not licensed/regulated; team is anonymous (founded 2020 by anonymous developers).
- **No rule conflicts:** free, no KYC, no Discord/Facebook/Instagram needed. Mainnet = real money, needs his go-ahead.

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

**Sources (all verified live via text fetch or search-result text):**
- https://en.wikipedia.org/wiki/PancakeSwap (official website field)
- https://blockchainreporter.net/pancakeswap-review/ (fees, chains, CAKE, Infinity — updated 2026-11-04)
- https://dexsheet.com/pancakeswap/ (11 chains, fee flip incl. Arc — checked 2026-11-13)
- https://dexwatch.com/guides/best-dex-on-bnb-chain/ (fees, audits, gas)
- https://developer.pancakeswap.finance/contracts/universal-router/addresses (testnet routers)
- https://developer.pancakeswap.finance/contracts/infinity/resources/addresses (Infinity on Arc/Robinhood/Sepolia)
- https://developer.pancakeswap.finance/contracts/permit2/addresses (testnet list)
- https://www.cryptonav.top/en/site/pancakeswap-finance.html
- https://www.chainsec.io/pancakeswap-mobile-app (no official app)
- https://baltex.io/dapps/pancakeswap (chains incl. Robinhood, docs)
- Note: direct fetch of https://pancakeswap.finance/ timed out 2026-11-16; official status corroborated by the sources above.

---

## 3. QuickSwap — dapp.quickswap.exchange

### 1. Official domain verification — ✅ CONFIRMED

- **Official app is `dapp.quickswap.exchange`** (the marketing site is quickswap.exchange, which routes to the dapp). Verified live: a text fetch of https://dapp.quickswap.exchange returned the page titled "Swap Tokens on Polygon & Base | QuickSwap" (body is JS-rendered, so only the title/shell text was readable — normal for a React dapp).
- **Cross-checks:**
  - Official X: **@QuickswapDEX** (x.com/QuickswapDEX), official Telegram: t.me/QuickSwapDEX.
  - Official docs: **docs.quickswap.exchange**; GitHub: github.com/QuickSwap (interface-v2 public); analytics: info.quickswap.exchange.
  - CoinGecko exchange page: coingecko.com/en/exchanges/quickswap; CoinMarketCap: coinmarketcap.com/exchanges/quickswap/ — both list quickswap.exchange as the official website.
  - QUICK token contract: `0xd2ba23de8a19316a638dc1e7a9adda1d74233368` (Ethereum/Polygon).
- **⚠️ Known phishing / lookalike domains (do NOT use):**
  - `connect-layer3[.]com` — documented fake QuickSwap site (PCRisk, Dec 2025) built to imitate dapp.quickswap.exchange and steal crypto via wallet connect.
  - `quikcswap.cc` ("quikc" = transposed "quick") — typosquat-style clone site surfacing in search results, dressed as QuickSwap; **not official, avoid**.
  - `quick-swap.co` — third-party site using the QuickSwap name; not the official domain.
  - General rule from the community: find the QuickSwap link via CoinGecko, not via a Google search, to dodge scam clones.

### 2. What it is

- **AMM DEX, Polygon-native** — launched 2020/2021 as a Uniswap V2 fork on Polygon (then Matic); long the flagship DEX of the Polygon ecosystem, now the hub of the "DragonFi" suite.
- **Chains supported (mainnet, EVM):** Polygon PoS (home chain), Base, Polygon zkEVM, Manta Pacific, Immutable zkEVM, Soneium, X Layer, Somnia (+ Dogechain historically). **No Ethereum, BNB, Arbitrum, Optimism, Avalanche, Solana, Arc, Robinhood.**
- **Key features:**
  - **Swaps** — V2 pools (0.3% flat fee) and V3 concentrated-liquidity pools (Algebra-based, **dynamic fees** that adjust with volatility — no fixed tiers).
  - **Liquidity provision + farming** — stake LP tokens in farms to earn QUICK on top of trading fees.
  - **Dragon's Lair** — stake QUICK to earn a share of protocol revenue.
  - **QuickPerps** — decentralised perpetuals exchange on Polygon zkEVM (leveraged trading).
  - **Gaming Hub** and fiat on-ramps.
  - Gas on Polygon is paid in **POL** (MATIC auto-converted to POL).
- **Token:** QUICK — governance + fee-sharing. ⚠️ There are **two QUICKs**: the original token ("QUICK [OLD]") and "New QUICK" after a **1:1000 split in 2022** — check which one a listing/pool refers to before touching it. QUICK is near all-time lows (~$0.006–0.008 mid-2026) with weak value capture.
- **Testnet:** no Amoy or any current testnet support found. The only testnet reference is the old Hummingbot connector listing Polygon **Mumbai** (deprecated testnet, shut down) — effectively **no testnet presence**.

### 3. Relevance to deco specifically

- **Touches only 2 of deco's chains — Polygon mainnet and Base mainnet.** Both are already covered by Uniswap V3 swaps in his wallet app, and Uniswap is the deeper venue for Polygon majors (QuickSwap is secondary to Uniswap on Polygon majors per a Nov 2026 review). **No unique chain coverage at all.**
- **Does NOT touch:** Ethereum, Sepolia, Hoodi, Arbitrum (+Sepolia), Optimism (+Sepolia), BNB Chain, Avalanche, Arc (testnet or mainnet), Robinhood Chain (testnet or mainnet), LitVM, Velana, Amoy, Bitcoin, Solana, TRON.
- **His tokens:** DECO/DM/DNFT are not on Polygon or Base mainnet — nothing to trade here. No testnet, so no free-play use either.
- **His sniper:** unrelated — it trades his own SimpleAMM pools.
- **Polygon activity has declined** as other L2s grew — check price impact on anything sizeable; thin pools are common now.
- **Bottom line:** everything QuickSwap offers on deco's chains, his wallet app already does via Uniswap V3 — with deeper liquidity. There is no gap it fills.

### 4. Risks / caveats

- **Fees:** V2 0.3% per swap (to LPs, pro-rata); V3 dynamic fees (0.01%–1% range, volatility-driven). Polygon gas is near-zero (fractions of a cent in POL).
- **Slippage / MEV:** declining Polygon liquidity means higher price impact on sizeable trades; long-tail Polygon pairs are thin and sandwich-prone.
- **Fake-token risk:** permissionless listing like every AMM — verify contract addresses via Polygonscan/CoinGecko; never trust name/ticker alone.
- **QUICK token confusion:** old vs new QUICK (1:1000 split) — easy to buy the wrong one; the token itself has near-zero value capture and is not something to hold.
- **QuickPerps:** leveraged perpetuals — high-risk product; skip.
- **Security record:** no core-contract exploit on record (audited by CertiK and Hacken per project materials); governance by QUICK holders. ToS lists a long set of restricted jurisdictions in writing, but no technical geo-block was found (rating A on the cp0x restriction monitor).
- **Wallet-connect safety:** non-custodial, no account, no KYC — fits deco's rules. **NEVER connect the burner wallet.** Phishing clones exist (see §1).
- **No rule conflicts:** free, no KYC, no Discord/Facebook/Instagram needed. Mainnet = real money, needs his go-ahead.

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

**Sources (all verified live via text fetch or search-result text):**
- https://dapp.quickswap.exchange (opened live 2026-11-16 — title confirmed; body JS-rendered)
- https://www.pcrisk.com/removal-guides/34666-fake-polygon-quickswap-website-scam (connect-layer3[.]com fake site; confirms real domain)
- https://pi.cp0x.com/restricted/quickswap (official app, chains, no geo-block)
- https://nansen.ai/post/what-is-quickswap (chains, fees)
- https://docs.eco.com/sauce-sdk/reference/protocols/quickswap (V2/V3 contracts on Polygon)
- https://hummingbot.org/exchanges/gateway/quickswap/ (website, CoinGecko/CMC links, 0.3% fee)
- https://www.htx.com/en-in/tokens/QUICK (official links, X, Telegram)
- https://coinranking.com/exchange/SYrrqGo61nB3+quickswap (no KYC, fees)
- https://www.traderindicators.net/crypto/dex/quickswap (no core exploit, secondary to Uniswap)
- https://www.ainvest.com/news/quickswap-quick-bounces-15-10-day-atl-noise-2606/ (QUICK identity, official links)

---

## Summary table

| | KyberSwap | PancakeSwap | QuickSwap |
|---|---|---|---|
| **Type** | DEX aggregator | AMM DEX | AMM DEX |
| **Official domain** | kyberswap.com ✅ | pancakeswap.finance ✅ | dapp.quickswap.exchange ✅ |
| **Deco's chains touched** | ETH, Base, Arb, OP, Polygon, BNB, Avax, **Arc**, **Robinhood** (all mainnet) | BNB, ETH, Base, Arb, Solana, **Robinhood**, **Arc** (mainnet) | Polygon, Base (mainnet) |
| **Testnet** | None found | Contracts on Sepolia / Arb Sepolia / Base Sepolia / BSC testnet (dev-facing, UI unverified) | None (old Mumbai ref only) |
| **Swap fee** | $0 platform fee (pool fees + gas still apply) | V2 0.25%; V3 0.01–1%; Infinity dynamic | V2 0.3%; V3 dynamic |
| **KYC / cost** | No KYC, free | No KYC, free | No KYC, free |
| **Biggest risk** | 2023 Elastic exploit ($48.8M, aggregator untouched); aggressive phishing clones | Fake/honeypot tokens on BNB Chain; sandwich bots | Duplicates Uniswap on its only chains; declining Polygon liquidity |
| **Verdict** | **WATCH** | **WATCH** | **SKIP** |

**Cross-cutting notes for deco:**
- All three are mainnet-first. None of them trades his testnet DECO/DM/DNFT — his testnet tokens live outside all three venues.
- All three fit his platform rules (free, no KYC, no Discord/Facebook/Instagram needed) — the binding constraint is his own rule: mainnet = real money, needs his go-ahead, and the burner wallet never connects in a browser.
- Phishing is the #1 practical danger on all three: type URLs manually or use bookmarks; never click search ads (KyberSwap clones have ranked #1 on Bing; PancakeSwap and QuickSwap clones are documented too).
- If mainnet ever gets funded, the sensible order is: KyberSwap first (best rates via aggregation + Arc/Robinhood coverage), PancakeSwap for BNB Chain depth, QuickSwap not at all.
