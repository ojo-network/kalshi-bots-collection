# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1486353c0f6e) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-69.72 |
| ROI on risk capital | -6972.00% |
| Sharpe | -0.14 |
| Win rate | 24.08% |
| Max drawdown | $-71.03 |
| Trades | 4900 |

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
  max_loss: 1.00
loop:
  interval: 10
rules:
  - name: entry_buy_extreme
    when:
      all:
        - field: price
          op: "<="
          value: 0.10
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
          value: 0.90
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
          value: 0.03
    action: sell_all

  - name: exit_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -0.08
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-1486353c0f6e
