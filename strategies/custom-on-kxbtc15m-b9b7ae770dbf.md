# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-b9b7ae770dbf) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-162.62 |
| ROI on risk capital | -813.10% |
| Sharpe | 0.01 |
| Win rate | 42.27% |
| Max drawdown | $-319.56 |
| Trades | 3335 |

Backtest window: `2026-03-28T16:20:00Z` to `2026-04-20T16:20:00Z`.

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

edge:
  btc: { provider: coinbase, symbol: BTC-USD, fields: [change_4h, price], refresh: 10s }

risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0

loop:
  interval: 10

rules:
  - name: fade_upside_in_downtrend
    when:
      all:
        - field: edge.btc.change_4h
          op: "<"
          value: 0
        - field: price
          op: ">"
          value: 0.60
    action: buy_no
    size: 5

  - name: take_profit
    when:
      all:
        - field: edge.btc.change_4h
          op: "<"
          value: 0
        - field: price
          op: "<"
          value: 0.35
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-b9b7ae770dbf
