# Tennis Heavy Favorites

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/tennis-heavy-favorites-89b80bee68c6) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-32.93 |
| ROI on risk capital | -470.43% |
| Sharpe | 0.00 |
| Win rate | 62.55% |
| Max drawdown | $-60.01 |
| Trades | 1928 |

Backtest window: `2026-04-08T21:02:00Z` to `2026-05-07T07:01:00Z`.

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
  series_ticker: "KXWTAMATCH"
risk:
  max_position: 7
  price_floor: 0.75
  price_ceiling: 0.99
  max_loss: 7.00
loop:
  interval: 30
rules:
  - name: closing_time_entry
    when:
      all:
        - field: position_size
          op: "<"
          value: 7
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

  - name: heavy_fav_entry
    when:
      all:
        - field: position_size
          op: "<"
          value: 7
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

  - name: stop_loss
    when:
      all:
        - field: price
          op: "<"
          value: 0.49
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/tennis-heavy-favorites-89b80bee68c6
