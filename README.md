# SenjaCheck 🌇 — Is this Solana token safe to buy?

**Paste a Solana token address. Get a plain-language safety verdict in seconds.**

SenjaCheck is a consumer pre-swap safety checker for Solana's long tail. Most people meet a new token through a screenshot on X or Telegram, then ape in within a minute — with no idea whether the pool is deep enough to exit, how old it is, or whether sellers are already taking over. SenjaCheck turns CoinGecko onchain data into a traffic-light score (0–100) with the reasons behind it, in English or Bahasa Indonesia, without asking the user to connect a wallet or sign anything.

Built during the **Long Tail hackathon** (CoinGecko × Superteam Earn, Consumer Apps track), December 2026.

![SenjaCheck home](screenshots/1-home.png)
![Safety verdict](screenshots/2-verdict.png)
![Mobile](screenshots/3-mobile.png)

## What it does

1. **Paste** any Solana token mint address (or tap a demo token / trending pool).
2. **Check** — SenjaCheck pulls the token's pools, liquidity, volume, price change and buy/sell activity.
3. **Verdict** — a 0–100 safety score with a traffic light (🟢 established / 🟡 caution / 🔴 high risk), the five checks behind the score, key stats, and a "before you swap" checklist.
4. **Share** — copy a one-line summary to send to a friend before they ape in.
5. **Discover** — a live "Trending on Solana" strip; tap any trending pool to check its token instantly.

The score is transparent and explainable:

| Check | Weight | What it measures |
|---|---|---|
| Liquidity | 30 | Total reserve across the token's pools — can you exit? |
| Pool age | 20 | How long the top pool has survived — most rugs happen early |
| Trading activity | 20 | Unique traders in 24h — real people or a ghost town? |
| Buy/sell balance | 15 | Sell pressure in the last 24h |
| Price sanity | 15 | Extreme 24h moves flag pump/collapse entries |

## How CoinGecko API is used

CoinGecko data is the core of the product — every number on the verdict screen comes from it:

- **Token + pools (onchain):** `GET /onchain/networks/solana/tokens/{address}` and `GET /onchain/networks/solana/tokens/{address}/pools` — price, FDV/market cap, image, CoinGecko coin id, and every pool's reserve, volume, price change and buy/sell transactions.
- **Trending discovery:** `GET /onchain/networks/solana/trending_pools` powers the live trending strip.
- **Two access modes:**
  - *Out of the box:* the app calls CoinGecko's public onchain endpoints (GeckoTerminal API, `api.geckoterminal.com`) so anyone can use it with zero setup.
  - *With a key:* paste a CoinGecko Demo or hackathon Analyst API key in the optional field and the app switches to the CoinGecko API onchain endpoints (`api.coingecko.com` / `pro-api.coingecko.com`). The key is stored only in the browser's localStorage and sent only to CoinGecko. It is never committed to this repo (see `.env.example`).
- **Attribution:** "Data by CoinGecko API · Onchain pools via GeckoTerminal" is shown in the footer of every screen, per the CoinGecko attribution guide.
- **Graceful fallback:** if the network fails, a clearly-labelled sample verdict renders so the demo never breaks.

## How Solana is used

- The entire product is about **Solana tokens**: it reads Solana onchain pool data (network id `solana`) for any SPL token mint address.
- It covers the long tail where Solana actually lives — PumpSwap/Raydium/Orca pools, memecoins and brand-new mints — not just top-100 coins.
- It is deliberately **read-only**: no wallet connection, no signing, no custody. That is a feature for a safety tool aimed at newcomers: checking a token should never put a wallet at risk. Deep links hand off to GeckoTerminal/CoinGecko for anyone who wants to go further.

## Run it

No build step, no dependencies. It is one static file:

```bash
# Option A: just open it
open index.html

# Option B: serve it (recommended, so fetch behaves like production)
npx serve .
# or
python3 -m http.server 8000
```

Then open the page, tap **BONK** (or paste any Solana mint address), and read the verdict. Add `?token=<mint-address>` to the URL to deep-link a check.

Optional: copy `.env.example` to `.env` for local tooling, or paste your CoinGecko API key into the app's optional key field. **Never commit a real key.**

## Deploy

Any static host works (GitHub Pages, Vercel, Netlify, Cloudflare Pages): publish `index.html` as-is. No environment variables are required for the public-data mode.

## Honest limitations

- The score uses pool-level signals (liquidity, age, activity, pressure, volatility). It does not yet read mint/freeze authority or holder concentration — the checklist tells users to verify those in an explorer, and they are the first items on the roadmap with Analyst-plan token-security endpoints.
- A green score is not a guarantee. SenjaCheck is an information tool, not financial advice.

## Roadmap

- Token security signals (mint/freeze authority, holder concentration) via CoinGecko Analyst endpoints
- Telegram bot + Solana Blink/Action version ("check before you swap" inside the chat where the token was shared)
- Watchlist alerts when a checked token's liquidity drops sharply
- More languages for the markets where long-tail trading is booming

## License

MIT
