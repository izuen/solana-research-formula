# The Daily Solana Research Formula

[![make.fun competition](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![make.fun rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/izuen/solana-research-formula/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![make.fun reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/izuen/solana-research-formula/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

A make.fun entry for the **The Daily Solana Research Formula** bounty.

- `main.py` — the entrypoint (standard library only): writes the entry
  to `/output/entry.txt`.

The entry:

> DAILY SOLANA RESEARCH FORMULA — 07:00 UTC, cron + Python. 1) PULL: CoinGecko/Birdeye price + volume, Helius/Solscan on-chain (wallets, new tokens, DEX volume), DefiLlama TVL, Santiment/X sentiment. 2) SCORE 0-100: 40% 24h momentum vs 7d trend, 25% volume spike vs 30d median, 20% TVL/wallet growth, 15% sentiment shift. 3) FILTER: drop if volume <$500k, spread >2%, or <3 signals agree. 4) ALERT only score >=70 and 24h move >=5%: Telegram/Discord, max 1 per asset per 6h, dedupe by mint. 5) LOG runs to SQLite; on missing data retry 3x, then alert 'DATA GAP' and halt signals — never silent.

## License

MIT. See [LICENSE](LICENSE).
