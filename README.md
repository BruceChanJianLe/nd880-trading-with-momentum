# Trading with Momentum

This project implements a momentum-based trading strategy on S&P 500 stocks using end-of-day price data from Quotemedia.

## Overview

The strategy ranks stocks each month by their previous month's returns, goes long on the top 50 performers, and shorts the bottom 50. The goal is to determine whether this momentum signal generates statistically significant positive returns.

## Pipeline

1. **Resample prices** — Convert daily adjusted closing prices to month-end prices.
2. **Compute log returns** — Calculate `log(P_t) - log(P_{t-1})` for each stock.
3. **Shift returns** — Align previous-month and lookahead-month returns for signal generation and evaluation.
4. **Generate trading signal** — Identify the top and bottom `n` stocks by prior-month return.
5. **Compute portfolio returns** — Average the lookahead returns across long and short positions (equal-weighted).
6. **Statistical test** — Run a one-sided t-test against the null hypothesis that mean return is zero (α = 0.05).

## Result

The strategy yielded an annualized return of `~3.9%`, with a t-value of `1.476` and a p-value of `0.073.` Since `p` > `0.05`, we fail to reject the null hypothesis — the signal does not show statistically significant alpha at this confidence level.
