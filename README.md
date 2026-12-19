# Grid Trading Calculator

An AI-agent skill that works out a trading grid before any order is placed:
every level, the percent gap between levels, capital and units per level,
what one completed buy-low/sell-high round trip returns, and what your own
trading fees take out of it.

**Get the skill:** https://agensi.io/skills/grid-trading-calculator

## What it does

- Arithmetic and geometric grid spacing, compared side by side on request
- Level-by-level table: buy, sell, gap percent, capital, units, gross and
  net return per completed round trip
- Your fee percent applied to both the buy and the sell, with a warning
  when a gap is too thin to clear the fee
- Plain explanation of what the position looks like if price leaves the
  range, in either direction
- Numbers from a tested standard-library Python script, not estimates

## What it does not do

This is a calculator, not a signal service. It does not recommend a range,
a grid count or an asset, does not predict prices, does not connect to any
exchange, and does not promise returns. Grid trading can lose money,
especially in a strong trend. Slippage, spread, funding and taxes are not
included unless you fold a rough allowance into the fee figure.

## Example

Range 100 to 200, 10 grids, capital 1,000, arithmetic spacing, 0.1% fee per
trade: 11 levels in steps of 10, 100 capital per interval, gaps from
10.000% at the bottom down to 5.263% at the top. The bottom round trip nets
9.79 after fees, the top one 5.06. If every interval completes exactly one
round trip, gross is 71.88 and net after fees is 69.81, before slippage and
any move outside the range. That total is an arithmetic reference point,
not expected income.
