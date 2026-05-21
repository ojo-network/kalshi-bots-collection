# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-86f2cdfb8220) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-601.04 |
| ROI on risk capital | -3005.20% |
| Sharpe | -0.02 |
| Win rate | 51.04% |
| Max drawdown | $-724.89 |
| Trades | 5662 |

Backtest window: `2026-03-30T20:30:00Z` to `2026-04-29T20:30:00Z`.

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
  series_ticker: "KXBTC15M"
risk:
  max_position: 20
  price_floor: 0.01
  price_ceiling: 0.99
loop:
  interval: 10
rules:
  - name: capture_arb
    when:
      all:
        - field: spread
          op: "<"
          value: 0.02
        - field: time_to_expiry
          op: ">"
          value: "30s"
    action: buy_yes
    size: 20

  - name: exit_flat
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 0.50
        - field: time_to_expiry
          op: "<"
          value: "30s"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-86f2cdfb8220
