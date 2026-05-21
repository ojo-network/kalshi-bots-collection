# Miami Heat Fade

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/miami-heat-fade-277cf9a7faf7) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $0.00 |
| ROI on risk capital | 0.00% |
| Sharpe | 0.00 |
| Win rate | 0.00% |
| Max drawdown | $0.00 |
| Trades | 0 |

Backtest window: `2026-04-13T23:58:00Z` to `2026-05-13T23:56:00Z`.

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
strategy_name: "Miami Heat Fade"
market:
  ticker: "KXHIGHMIA-26MAY14-T93"
risk:
  max_position: 20
  price_floor: 0.05
  price_ceiling: 0.95
  max_loss: 10.0
loop:
  interval: 60
edge:
  kmia:
    provider: nws
    station: KMIA
    fields:
      - forecast_high_f
      - temp_delta_from_forecast_high_f
    refresh: 60s
rules:
  - name: fade_extreme_spike
    when:
      all:
        - field: edge.kmia.forecast_high_f
          op: ">="
          value: 94
        - field: price
          op: ">"
          value: 0.20
        - field: position_size
          op: "<"
          value: 20
    action: buy_no
    size: 5

  - name: exit_profit
    when:
      any:
        - field: unrealized_pnl
          op: ">"
          value: 8.0
        - field: price
          op: "<"
          value: 0.05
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

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/miami-heat-fade-277cf9a7faf7
