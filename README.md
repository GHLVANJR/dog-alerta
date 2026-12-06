# DOG Alerta

A small, free monitor for the Bitcoin rune **DOG•GO•TO•THE•MOON** (rune ID `840000:3`).

**This is not Dogecoin.**

It uses only the Python standard library and public, key-free APIs. It never places orders and stores no paid API keys in the repository.

This is a personal study project. The entry/invalidation rules are fixed thresholds, **not** investment advice.

## Why the GitHub Action often shows as failed

A red X on a `dog-alerta` run is often **intentional**, not a bug.

When at least one trigger fires, `dog_alerta.py` prints the reasons, writes them to the job summary, and exits with code `1`. The workflow then **fails the job on purpose** so GitHub will email the repository owner. That email is the main alert channel (Telegram and Discord are optional extras).

- Exit code `1` + a “DOG ALERTA” summary = a signal was found. The dedicated “Falhar o job se houve alerta” step fails the job so GitHub emails the owner.
- Exit code `0` = no alert; everything was calm.
- Exit code `2` (or any other crash) is **not** an alert. The Monitor step itself fails, with the annotation title “DOG script falhou (NAO e alerta)”. A GitHub email may still be sent, but it cites that technical step, not the alert step.

If you fork this project, do not “fix” the failure until you have read the log: you may be deleting the notification mechanism.

## What it checks

Each run evaluates six groups of rules:

| # | Trigger | Fires when |
| --- | --- | --- |
| a | Volume | 24h volume is **> US$ 1,500,000** (at most one volume email every 24 hours while it stays above the limit) |
| b | Large transfers | A wallet on the watch list sends **≥ 50,000,000 DOG** to another wallet on the list |
| c | Price | 24h change of **±10%**, or a **15%** move since the last alerted price |
| d | Entry / invalidation | See the rules below |
| e | Light on-chain (optional) | The top-10 holders’ share of supply changes by **≥ 1 percentage point** (from [espo.sh](https://espo.sh/rune/840000:3)) |
| f | “Convicted” and dormant wallets | A watched wallet’s DOG balance changes by **≥ 5%** or **≥ 5 million DOG**, or a dormant wallet moves; if **3 or more** convicted wallets increase within 24h, it also raises **group accumulation** |

The watch lists live in `wallets.json` (top holders, a separate convicted/dormant list, and known exchange-deposit addresses). Labels are public-market notes, not statements about ownership.

### Entry and invalidation (group d)

Support zones (spot price inside the zone, **or** a Kraken 15-minute / 1-hour high/low since the last run touching the zone — this covers GitHub cron delays of several hours):

- 0.00059000–0.00060500 (stop: daily close < 0.00057230)
- 0.00055790–0.00058200 (stop: daily close < 0.00054116)
- 0.00052400–0.00055000 (stop: daily close < 0.00050828)

Resistance / targets: 0.00101, 0.00106, 0.00110, 0.00120

Zones were redrawn on 06/12/2026 from Kraken’s public DOGUSD daily OHLC (528 candles, 27/06/2025–06/12/2026, collected 06/12/2026 09:21 UTC−3).

- **Entry (support):** price is inside a support zone, or a wick since the last run touched it, **and** Bitcoin’s 24h change is **≥ −2%** (CoinGecko, or Kraken `XBTUSD` if CoinGecko is down). The alert also prints a stop: a daily close **3% below the bottom of that zone**.
- **Entry (breakout):** a **closed** Kraken DOGUSD daily candle above **0.00064900** **and** 24h volume **> US$ 1.5 million**.
- **Invalidation:** a closed Kraken DOGUSD daily candle below **0.00052400** (the low of that Kraken daily series, 05/12/2026).

Daily candles come from Kraken `OHLC` with `interval=1440`. The daily candle closes at **00:00 UTC** (21:00 UTC−3).

To avoid repeats:

- The same support zone will not alert again for **24 hours**, and it only becomes eligible after price has left the zone by a **1%** margin and later returned.
- A breakout alerts once per daily candle. Invalidation alerts once, and only again after a close back at or above 0.00088.

## How an alert is delivered

| Channel | When |
| --- | --- |
| Actions log and job summary | Always, when a trigger fires |
| GitHub email | Automatic, because the job is failed on purpose (see above). Keep Actions notifications enabled on your GitHub user |
| Telegram (optional) | Secrets `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` |
| Discord (optional) | Secret `DISCORD_WEBHOOK_URL` |

Already-alerted transfers are stored in `state.json` and are not repeated. The workflow commits an updated `state.json` by itself.

## How to run

### On GitHub Actions (intended use)

1. Fork or copy this repository (it can stay **public**).
2. In **Settings → Actions → General**, allow Actions and grant **Read and write** permissions (needed so the workflow can update `state.json`).
3. Open the **Actions** tab → **dog-alerta** → **Run workflow**.

The cron job is scheduled at minutes 7 and 37 of each hour (`7,37 * * * *`, off-peak). GitHub cron often runs late (minutes to hours). That is normal.

### On your computer

```bash
python3 dog_alerta.py
```

No packages to install. Exit code `1` means an alert was raised; `0` means no alert; `2` is a crash (not an alert).

### Optional Telegram / Discord

In **Settings → Secrets and variables → Actions**, add `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, and/or `DISCORD_WEBHOOK_URL`. **Never paste tokens into the code or the README.**

### Optional environment variables (workflow)

- `ONCHAIN=0` — skip the espo.sh page scrape.
- `CHECK_ALL_OUTPUTS=1` — also alert when a watched wallet sends ≥ 50 million DOG to **any** destination, not only to other wallets on the list.

## Updating the watch list

Edit `wallets.json` and commit. The next run uses the new list.

The file has four groups: `wallets` (top holders), `convictas`, `dormentes`, and `corretoras` (known exchange-deposit addresses, used to tag outbound transfers). Counts change when the list is edited; look at the file itself for the current set.

## Changing the thresholds

All numeric limits live at the top of `dog_alerta.py` (for example `VOL_LIMITE_USD`, `DOG_LIMITE`, `MOV_24H_PCT`, `SUPORTES`, `RESISTENCIAS`, `ROMPIMENTO`, `INVALIDACAO`, `BTC_MIN_24H`, `STOP_ZONA`). Edit and commit.

## Tech

- Python 3, standard library only
- GitHub Actions (`ubuntu-latest`, cron `7,37 * * * *`, plus manual `workflow_dispatch`, `actions/checkout@v5`)
- About 1.5 seconds between HTTP calls, typically around 13–25 requests per run (more if the convicted/dormant lists are long)
- Public APIs (no keys):

| Use | Source |
| --- | --- |
| DOG and BTC price, 24h volume and change | CoinGecko Simple Price |
| Price / volume fallback | Kraken `DOGUSD` ticker |
| BTC 24h change fallback | Kraken `XBTUSD` 1h OHLC |
| Zone-touch lookback | Kraken `DOGUSD` 15m and 1h OHLC since the last run (capped at 26h) |
| Daily candles (entry / invalidation) | Kraken OHLC, interval 1440 |
| Holders and top-10 share (optional) | HTML page at espo.sh (layout changes are skipped, not fatal) |
| Recent transactions | mempool.space address API |
| Confirm DOG on a UTXO when needed | ordinals.com (`Accept: application/json`) |
| Convicted / dormant balances | ordinals.com HTML pages |

Free tiers (CoinGecko, mempool.space, ordinals.com) can rate-limit or fail occasionally. The script retries and continues when it can.

## Limits (please read)

- The wallet list is **manual**. Addresses not in `wallets.json` are not monitored.
- A transfer through an intermediate wallet (A → X → B) can be missed.
- Only the most recent transactions returned by mempool.space (about 50 per address) are inspected, and only in a recent time window.
- DOG amounts come from the runestone (`OP_RETURN`); if that is ambiguous, the script may confirm on ordinals.com (which can fail or lag).
- Kraken covers one venue; CoinGecko is the primary market source.
- GitHub cron is **not** a millisecond-level real-time monitor.
- If CoinGecko fails, Bitcoin’s 24h change is taken from Kraken `XBTUSD`. If **both** CoinGecko and Kraken fail to return a DOG price for **6 runs in a row**, the job raises an alert so the gap is not silent.
- espo.sh is an HTML scrape and can break if the site changes; the script then skips that check.
- Entry rules are fixed numbers. They are not a recommendation to buy or sell.

## License

No license file is included in the repository today. Treat the code as a public study example until a license is added.
