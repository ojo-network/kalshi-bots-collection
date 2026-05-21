# Custom on KXBTC15M

[Open this strategy on Turbine](https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0f802a54b489) | [Browse the full Turbine strategy library](https://www.turbinefi.com/strategies)

This is a custom rule-based bot tuned to specific entry and exit conditions.

## Backtest Snapshot

| Metric | Value |
| --- | ---: |
| Net PnL | $-466.77 |
| ROI on risk capital | -491.34% |
| Sharpe | -0.04 |
| Win rate | 79.19% |
| Max drawdown | $-748.82 |
| Trades | 6798 |

Backtest window: `2026-03-29T04:11:00Z` to `2026-04-20T04:11:00Z`.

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
  max_position: 95
  price_floor: 0.01
  price_ceiling: 0.99
loop:
  interval: 10
rules:
  - name: chase_top_buy_yes
    when:
      all:
        - field: price
          op: ">="
          value: 0.90
    action: buy_yes
    size: 40

  - name: chase_bottom_buy_no
    when:
      all:
        - field: price
          op: "<="
          value: 0.10
    action: buy_no
    size: 40

  - name: panic_add_on_loss
    when:
      all:
        - field: unrealized_pnl
          op: "<"
          value: -5.0
    action: buy_yes
    size: 15

  - name: never_exit_early
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "30m"
        - field: unrealized_pnl
          op: "<"
          value: 0.0
    action: skip

  - name: last_resort_exit
    when:
      all:
        - field: time_to_expiry
          op: "<"
          value: "1m"
    action: sell_all

```

## Notes

Backtests are hypothetical research results, not investment advice. Past performance does not predict future results. Prediction-market trading can result in total loss.

The canonical, interactive version of this strategy lives on Turbine: https://www.turbinefi.com/backtest/custom-on-kxbtc15m-0f802a54b489
