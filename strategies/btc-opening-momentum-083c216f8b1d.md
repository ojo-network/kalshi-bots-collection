# BTC Opening Momentum

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/btc-opening-momentum-083c216f8b1d) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-633.92 |
| ROI on risk capital | -6339.20% |
| Sharpe | 0.03 |
| Win rate | 43.17% |
| Max drawdown | $-636.76 |
| Trades | 4948 |

Backtest window: `2026-04-11T14:15:00Z` to `2026-05-11T14:15:00Z`.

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
strategy_name: "BTC Opening Momentum"
market:
  series_ticker: "KXBTC15M"
risk:
  max_position: 10
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 10
rules:
  - name: bullish_entry
    when:
      all:
        - field: time_to_expiry
          op: ">"
          value: "12m"
        - field: price
          op: ">"
          value: 0.55
        - field: position_size
          op: "=="
          value: 0
    action: buy_yes
    size: 5

  - name: bearish_entry
    when:
      all:
        - field: time_to_expiry
          op: ">"
          value: "12m"
        - field: price
          op: "<"
          value: 0.45
        - field: position_size
          op: "=="
          value: 0
    action: buy_no
    size: 5

  - name: take_profit
    when:
      all:
        - field: unrealized_pnl
          op: ">="
          value: 0.60
    action: sell_all

  - name: stop_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<="
          value: -0.50
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/btc-opening-momentum-083c216f8b1d
