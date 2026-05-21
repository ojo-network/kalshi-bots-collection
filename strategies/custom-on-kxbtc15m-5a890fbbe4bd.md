# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5a890fbbe4bd) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-57.12 |
| ROI on risk capital | -5712.00% |
| Sharpe | -0.16 |
| Win rate | 19.99% |
| Max drawdown | $-57.12 |
| Trades | 3742 |

Backtest window: `2026-04-10T18:30:00Z` to `2026-05-10T18:30:00Z`.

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
  max_position: 1
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 0.50
loop:
  interval: 10
rules:
  - name: entry_buy_extreme
    when:
      all:
        - field: price
          op: "<="
          value: 0.08
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 1

  - name: entry_short_extreme
    when:
      all:
        - field: price
          op: ">="
          value: 0.92
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 1

  - name: exit_profit
    when:
      all:
        - field: position_size
          op: ">"
          value: 0
        - field: unrealized_pnl
          op: ">="
          value: 0.02
    action: sell_all

  - name: exit_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -0.05
    action: sell_all

  - name: exit_near_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "2m"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-5a890fbbe4bd
