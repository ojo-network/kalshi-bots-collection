# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0b269a61070f) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-639.84 |
| ROI on risk capital | -673.52% |
| Sharpe | -0.05 |
| Win rate | 2.44% |
| Max drawdown | $-683.73 |
| Trades | 1096 |

Backtest window: `2026-03-29T04:12:00Z` to `2026-04-20T04:12:00Z`.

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
  max_position: 95
  price_floor: 0.01
  price_ceiling: 0.99
loop:
  interval: 10
rules:
  - name: buy_no_into_certain_yes
    when:
      all:
        - field: price
          op: ">="
          value: 0.92
        - field: time_to_expiry
          op: "<"
          value: "3m"
    action: buy_no
    size: 90

  - name: never_recover
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0b269a61070f
