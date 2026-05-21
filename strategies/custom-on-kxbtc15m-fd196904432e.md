# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-fd196904432e) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-63.33 |
| ROI on risk capital | -6333.00% |
| Sharpe | -0.01 |
| Win rate | 30.43% |
| Max drawdown | $-73.20 |
| Trades | 6256 |

Backtest window: `2026-04-10T19:31:00Z` to `2026-05-10T19:31:00Z`.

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
  price_ceiling: 0.99
  max_loss: 0.50
loop:
  interval: 10

rules:
  - name: buy_yes_cheap
    when:
      all:
        - field: price
          op: "<="
          value: 0.50
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 1

  - name: sell_at_expiry
    when:
      all:
        - field: time_to_expiry
          op: "<="
          value: "30s"
        - field: position_size
          op: ">"
          value: 0
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -0.30
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-fd196904432e
