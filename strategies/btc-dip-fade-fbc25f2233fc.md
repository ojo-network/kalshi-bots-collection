# BTC Dip Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-dip-fade-fbc25f2233fc) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-343.00 |
| ROI on risk capital | -857.50% |
| Sharpe | -0.02 |
| Win rate | 54.52% |
| Max drawdown | $-410.97 |
| Trades | 4604 |

Backtest window: `2026-03-28T21:02:00Z` to `2026-04-27T21:02:00Z`.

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
strategy_name: "BTC Dip Fade"
market:
  ticker: "KXBTCD-25APR07-T143000"
risk:
  max_position: 40
  price_floor: 0.05
  price_ceiling: 0.95
loop:
  interval: 30
rules:
  - name: buy_dip_no
    when:
      all:
        - field: price
          op: "<"
          value: 0.40
        - field: position_size
          op: "<"
          value: 20
    action: buy_no
    size: 4
  - name: take_profit_or_stop
    when:
      any:
        - field: price
          op: "<"
          value: 0.15
        - field: unrealized_pnl
          op: ">"
          value: 5.0
        - field: unrealized_pnl
          op: "<"
          value: -10.0
    action: sell_all
```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-dip-fade-fbc25f2233fc
