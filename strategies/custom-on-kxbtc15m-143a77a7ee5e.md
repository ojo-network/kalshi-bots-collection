# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-143a77a7ee5e) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-70.76 |
| ROI on risk capital | -471.73% |
| Sharpe | -0.02 |
| Win rate | 9.90% |
| Max drawdown | $-125.10 |
| Trades | 2999 |

Backtest window: `2026-04-18T16:05:00Z` to `2026-05-18T16:05:00Z`.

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
  max_position: 15
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 10
rules:
  - name: fade_optimism
    when:
      all:
        - field: price
          op: ">="
          value: 0.90
        - field: position_size
          op: "<"
          value: 15
        - field: time_to_expiry
          op: "<"
          value: "12m"
    action: buy_no
    size: 5

  - name: take_profit
    when:
      all:
        - field: price
          op: "<="
          value: 0.50
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -10.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-143a77a7ee5e
