# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-e333528755b7) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | +$51.90 |
| ROI on risk capital | 519.00% |
| Sharpe | -0.01 |
| Win rate | 48.05% |
| Max drawdown | $-196.95 |
| Trades | 10375 |

Backtest window: `2026-04-09T23:15:00Z` to `2026-05-09T23:15:00Z`.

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
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95

loop:
  interval: 30

edge:
  btc:
    provider: coinbase
    symbol: BTC-USD
    fields: [change_4h]
    refresh: 10s

rules:
  - name: buy_yes_on_uptrend
    when:
      all:
        - field: edge.btc.change_4h
          op: ">"
          value: 0
        - field: price
          op: "<="
          value: 0.70
    action: buy_yes
    size: 3

  - name: buy_no_on_downtrend
    when:
      all:
        - field: edge.btc.change_4h
          op: "<"
          value: 0
        - field: price
          op: ">="
          value: 0.70
    action: buy_no
    size: 3

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 3.0
    action: sell_all

  - name: exit_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-e333528755b7
