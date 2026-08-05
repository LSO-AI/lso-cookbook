# LoneStarOracle Cookbook

Pay-per-call market, crypto, and real-economy data APIs. **No subscription. No API key. No signup.**

You pay a few cents per call in USDC on Base via [x402](https://x402.org) — the endpoint returns HTTP `402` with payment terms, your x402 client pays and retries automatically, and you get the data. 55+ endpoints: options flow, congressional trades, analyst ratings, DeFi risk, perp funding, wholesale power prices, and more.

Full catalog → **[lonestaroracle.xyz](https://lonestaroracle.xyz)**

---

## Try it free (no wallet needed)

Every endpoint tells you its price and shape before you pay. Just hit it:

```bash
curl -s "https://options.lonestaroracle.xyz/flow?ticker=IWM"
# 402 Payment Required — returns the accepted networks, price ($0.05 USDC),
# and pay-to address. Point any x402 client at it and you get the data.
```

You can also read what each service returns, free, at its manifest:
`https://<service>.lonestaroracle.xyz/openapi.json` · `.../llms.txt` · `.../.well-known/x402`

---

## Get data in a few lines

### JavaScript / TypeScript (x402-fetch)

```js
import { wrapFetchWithPayment } from "x402-fetch";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount("0xYOUR_FUNDED_BASE_WALLET_KEY");
const pay = wrapFetchWithPayment(fetch, account);

// Options flow for any ticker — no key, ~$0.05
const r = await pay("https://options.lonestaroracle.xyz/flow?ticker=IWM");
console.log(await r.json());
// { signal: "bearish", strength: "strong", put_call_ratio: 1.57,
//   conviction_trade: { type: "PUT", strike: 301, premium_usd: 506792, ... },
//   unusual_activity: [ ... ] }
```

### Python (x402)

```python
# pip install x402 eth-account
from x402.clients.requests import x402_requests
from eth_account import Account

session = x402_requests(Account.from_key("0xYOUR_FUNDED_BASE_WALLET_KEY"))
r = session.get("https://capitol.lonestaroracle.xyz/trades?symbol=NVDA")
print(r.json())   # recent congressional trades in $NVDA
```

Any x402 client (JS, Python, Go) works the same way — see [x402.org](https://x402.org).

**No wallet yet?** Fund any Base wallet with a few dollars of USDC. Payments are gasless for you (the facilitator covers gas). Every call is a few cents — you only pay for what you use.

---

## Recipes

| What you want | Call | Price |
|---|---|---|
| **Options flow, put/call ratio, unusual activity** (equities + crypto) | `GET options.lonestaroracle.xyz/flow?ticker=TSLA` | $0.05 |
| **Congressional stock trades** + 30d buy/sell signal | `GET capitol.lonestaroracle.xyz/trades?symbol=NVDA` · `/signal` | $0.05 |
| **Wall Street analyst consensus** (rating, target, upgrades) | `GET analyst.lonestaroracle.xyz/ratings?symbol=AAPL` | $0.05 |
| **Corporate insider trades** | `GET insider.lonestaroracle.xyz/trades?symbol=AMD` | $0.03 |
| **Equity signal** (fundamentals + buy/sell + upside) | `GET equity.lonestaroracle.xyz/equity?ticker=AMD` | $0.05 |
| **Technical-analysis scan** (18 indicators + signal) | `GET ta.lonestaroracle.xyz/scan?symbol=BTC-USD` | $0.05 |
| **Perp funding rates** (OKX/Hyperliquid/dYdX) | `GET funding.lonestaroracle.xyz/rates` · `/signal` | $0.05 |
| **Open interest** + extremes | `GET oi.lonestaroracle.xyz/oi` · `/signal` | $0.05 |
| **Liquidations** (long/short cascades) | `GET liq.lonestaroracle.xyz/liquidations` · `/biggest` | $0.10 |
| **Token due-diligence** (honeypot/rug, EVM + Solana) | `GET token.lonestaroracle.xyz/report?address=<addr>&chain=base` | $0.15 |
| **DeFi protocol risk** + yields | `GET defi.lonestaroracle.xyz/risk?protocol=<name>` | $0.10 |
| **Wallet risk / OFAC sanctions screen** | `GET wallet.lonestaroracle.xyz/score?address=<addr>` · `sanctions.../screen?name=` | $0.15 / $0.05 |
| **Wholesale power prices** (CAISO + ERCOT, real-time + day-ahead) | `GET spark.lonestaroracle.xyz/power` | $0.05 |
| **US macro / labor / consumer** signals | `macro.../macro` · `labor.../labor` · `consumer.../consumer` | $0.05 |
| **Geopolitical & conflict risk** (by country) | `geo.../risk?country=` · `conflict.../conflict?country=` | $0.05–0.07 |

Full list (55+) and live prices at [lonestaroracle.xyz](https://lonestaroracle.xyz).

---

## Why pay-per-call?

- **No subscription** — you're not locked into a monthly bill for data you might not use.
- **No API key, no signup** — the payment *is* the credential.
- **Agent-native** — built so an autonomous agent (or your bot) can discover and pay for exactly the call it needs, when it needs it.
- **Micro-priced** — most calls are $0.03–$0.15. Audits and premium reports run higher.

Built by [LoneStarOracle](https://lonestaroracle.xyz).
