# Tennis Heavy Favorites

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/tennis-heavy-favorites-6e90c1887e3d) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-14.78 |
| ROI on risk capital | -492.67% |
| Sharpe | -0.01 |
| Win rate | 78.37% |
| Max drawdown | $-15.91 |
| Trades | 638 |

Backtest window: `2026-04-19T13:54:00Z` to `2026-05-05T13:36:00Z`.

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
strategy_name: "Tennis Heavy Favorites"
market:
  series_ticker: "KXATPMATCH"
risk:
  max_position: 3
  price_floor: 0.80
  price_ceiling: 0.99
  max_loss: 3.50
loop:
  interval: 30
rules:
  - name: closing_time_entry
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: price
          op: ">="
          value: 0.97
        - field: price
          op: "<="
          value: 0.99
        - field: spread
          op: "<"
          value: 0.02
        - field: volume
          op: ">"
          value: 5000
    action: buy_yes
    size: 3

  - name: closing_scalp
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 0.03
    action: sell_all

  - name: heavy_fav_entry
    when:
      all:
        - field: position_size
          op: "=="
          value: 0
        - field: price
          op: ">="
          value: 0.80
        - field: price
          op: "<"
          value: 0.97
        - field: spread
          op: "<"
          value: 0.03
        - field: volume
          op: ">"
          value: 1000
    action: buy_yes
    size: 3

  - name: scalp_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 0.06
    action: sell_all

  - name: cut_loser
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -0.30
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/tennis-heavy-favorites-6e90c1887e3d
