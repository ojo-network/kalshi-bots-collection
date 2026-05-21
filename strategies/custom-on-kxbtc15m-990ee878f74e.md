# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-990ee878f74e) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-5,013.95 |
| ROI on risk capital | -5013.95% |
| Sharpe | 0.02 |
| Win rate | 48.94% |
| Max drawdown | $-5,405.86 |
| Trades | 5736 |

Backtest window: `2026-03-27T23:59:00Z` to `2026-04-19T23:59:00Z`.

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
        - field: price
          op: <
          value: 0.5
    action: buy_yes
    size: 50
  - name: exit
    when:
      any:
        - field: price
          op: ">"
          value: 0.7
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-990ee878f74e
