# Tennis Heavy Favorites

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/tennis-heavy-favorites-d7fdf5b64e3c) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-456.62 |
| ROI on risk capital | -7610.33% |
| Sharpe | -0.06 |
| Win rate | 15.50% |
| Max drawdown | $-456.62 |
| Trades | 14397 |

Backtest window: `2026-04-08T17:11:00Z` to `2026-05-08T17:09:00Z`.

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
  max_position: 6
  price_floor: 0.75
  price_ceiling: 0.99
  max_loss: 7.00
loop:
  interval: 10
rules:
  - name: closing_time_entry
    when:
      all:
        - field: position_size
          op: "<"
          value: 6
        - field: price
          op: ">="
          value: 0.97
        - field: price
          op: "<="
          value: 0.99
        - field: spread
          op: "<"
          value: 0.02
    action: buy_yes
    size: 1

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
          op: "<"
          value: 6
        - field: price
          op: ">="
          value: 0.75
        - field: price
          op: "<"
          value: 0.97
        - field: spread
          op: "<"
          value: 0.03
    action: buy_yes
    size: 1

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
          value: -0.10
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/tennis-heavy-favorites-d7fdf5b64e3c
