<div align="center">

<img src="assets/banner.png" alt="Croza" width="100%" />

### Your agent, above the weather.

**The Croza terminal — chat, discover, trade, and launch on X Layer.**

![X Layer](https://img.shields.io/badge/X_Layer-196-ff6b00?style=flat-square)
![Uniswap v4](https://img.shields.io/badge/Uniswap-v4-ff007a?style=flat-square)
![Wallet](https://img.shields.io/badge/wallet-Privy_embedded-38bdf8?style=flat-square)
![Keys](https://img.shields.io/badge/keys-never_held-f5c542?style=flat-square)

**[Launchpad repo](https://github.com/crozafun/croza-deploy)** · **[Croza profile](https://github.com/crozafun)**

<img src="assets/logo.png" alt="Croza cloud mascot" width="120" />

</div>

---

One page, everything on X Layer: ask the agent, watch the live board, get pinged on fresh launches, trade with an exact preview, and launch your own token in two steps. Croza prepares and explains — **you sign, always.**

## Highlights

- **☁️ Agent chat** — ask about a contract, the fee maths, or what just launched. Answers come from live data, in plain words.
- **📡 Live board** — trending, newest, and fresh X Layer tokens with liquidity, 24h volume, FDV, and age.
- **🔔 Fresh Alerts** — one tap, then a ping once per brand-new token while your tab is open. Filters for pool age and minimum liquidity; tokens already on the board never spam you.
- **🔁 Trade** — live Uniswap v4 quotes with an exact preview before you sign: token, amount, minimum out, route, approval, gas, total. Exact-amount approvals only.
- **🚀 Launch** — two steps like the launchpads you know: image, name, ticker, description, links, then your tax. Default 1% total (**0.7% creator / 0.3% Croza**), extra creator tax 0–10% if you want it — and it's 100% yours.
- **🔐 Wallet** — Privy embedded wallet on X Layer (196). Your keys, your signature, always.

## Launching, the Croza way

The token deploys straight into a Uniswap v4 pool. The full 1B supply starts one-sided with **0 OKB** of quote liquidity, so creators need no LP capital — buys bring OKB into the pool and the price climbs the range. The LP position locks in the Croza locker with no withdraw function, so liquidity cannot be rugged.

Every trade pays the pool fee: 1% base tax split 0.7% creator / 0.3% Croza, plus any extra tax the creator chose at launch.

| Extra creator tax | Traders pay | Creator keeps | Croza keeps |
| --- | --- | --- | --- |
| **0% (default)** | 1% | 0.7% | 0.3% |
| 2% | 3% | 2.7% | 0.3% |
| 6% | 7% | 6.7% | 0.3% |

## Run it

The terminal is a single self-contained page.

```bash
git clone https://github.com/crozafun/croza-site
cd croza-site
python3 -m http.server 8000
# open http://localhost:8000
```

Live token data comes from public indexers (GeckoTerminal + DexScreener fallback); wallet and signing run through Privy on X Layer chain 196.

## Honest status

| Status | What |
| --- | --- |
| ✅ Built | Agent chat, live board, Fresh Alerts, trade preview, two-step launch flow |
| 🧪 Preview | Launch signing — the factory is built and tested locally; mainnet deployment follows a fork test and audit. Until then the launch button previews honestly and asks for no signature |
| 🗺️ Planned | Automations, marketplace, staking |
| 🪙 $CROZA | Coming soon — no official contract yet; anything trading under the name today is not us |

## Related

- [croza-deploy](https://github.com/crozafun/croza-deploy) — launchpad contracts + deploy API
- [crozafun](https://github.com/crozafun) — profile and overview

---

<div align="center">

**Croza** · your agent, above the weather ☁️

</div>
