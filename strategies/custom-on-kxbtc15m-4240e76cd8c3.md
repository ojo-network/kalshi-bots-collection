# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4240e76cd8c3) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-1,203.18 |
| ROI on risk capital | -1203.18% |
| Sharpe | 0.00 |
| Win rate | 36.03% |
| Max drawdown | $-1,387.99 |
| Trades | 8345 |

Backtest window: `2026-03-29T00:00:00Z` to `2026-04-20T00:00:00Z`.

## Strategy Spec

- **Platform:** kalshi
- **Kind:** custom
- **Markets:** See DSL
- No structured parameters returned by the public API.

## DSL

```yaml
version: 1
platform: kalshi
strategy: custom
market:
  series_ticker: KXBTC15M
risk:
  max_position: 100
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 30
rules:
  - name: entry
    when:
      all:
        - field: time_to_expiry
          op: <
          value: 2h
        - field: price
          op: ">"
          value: 0.65
    action: buy_no
    size: 5
  - name: exit
    when:
      any:
        - field: price
          op: <
          value: 0.45
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-4240e76cd8c3
