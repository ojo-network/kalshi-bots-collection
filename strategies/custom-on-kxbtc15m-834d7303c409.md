# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-834d7303c409) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-520.87 |
| ROI on risk capital | -5787.44% |
| Sharpe | -0.01 |
| Win rate | 28.73% |
| Max drawdown | $-528.87 |
| Trades | 8297 |

Backtest window: `2026-04-01T21:08:00Z` to `2026-05-01T21:08:00Z`.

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
  max_position: 9
  price_floor: 0.10
  price_ceiling: 0.90
  max_loss: 6.0
loop:
  interval: 10
rules:
  - name: fade_yes_spike
    when:
      all:
        - field: price
          op: ">"
          value: 0.75
        - field: position_size
          op: "<"
          value: 6
    action: buy_no
    size: 3

  - name: fade_no_crash
    when:
      all:
        - field: price
          op: "<"
          value: 0.25
        - field: position_size
          op: "<"
          value: 6
    action: buy_yes
    size: 3

  - name: exit_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">"
          value: 1.0
    action: sell_all

  - name: exit_close
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1m"
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -6.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-834d7303c409
