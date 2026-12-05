# Signal outcomes, as of 2026-12-05

2240 signals in the ledger, 2204 with at least one finished horizon, 36 with nothing finished yet.

Every signal is scored as an equal-weight paper trade whether or not it was taken: the ledger records what the tool claimed, so this measures the tool. Costs of 0.2% are deducted once from the trade and never from the benchmark.

**Entry is the first price that existed after the digest did.** A signal published before the opening bell fills at the next open; one published after it fills at that session's close, which is the next price a reader could actually have paid. Here that is 537 trades filled at an open and 1667 at a close. The split is computed per signal from the ledger's own clock, so it tracks whatever the scheduled scan actually does rather than what it is supposed to do.

**Read the median and the trimmed mean before the mean.** A mean that needs its best trades is a mean you cannot trade, because you do not know in advance which ones they are.

**No significance is claimed anywhere in this file.** Nothing here was pre-registered, no test was run, and the trades overlap heavily: dozens bought the same morning and held the same sessions are readings of one market move. Read it as a record of what happened, and look at the entry-day tables below before believing any average.

**The last row is a proxy and not your exit rule.** Page 107 says validation, the first candle holding below the 9 SMA, is not a concrete exit point: it is where you re-weigh the factors and decide. Selling on it is what can be scored without a person in the loop, so that is what the row measures. The rulebook's real exit needs a hard stop at a previous support level and a 5% trailing stop armed only after the price target is hit, and neither is decided yet: the support definition is the project's open question, and the tool deliberately publishes no price targets.

| horizon | trades | entry days | mean | median | trim best 5% | hit rate | SPY itself | excess vs SPY (mean / median) | VT itself | excess vs VT (mean / median) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 sessions | 2200 | 67 |   -3.40% |   -3.32% |   -4.59% | 36% |   -0.31% |   -3.09% /   -3.20% |   -0.45% |   -2.94% /   -2.94% |
| 20 sessions | 2126 | 56 |  -10.39% |  -11.60% |  -12.51% | 26% |   -0.78% |   -9.61% /  -10.97% |   -1.56% |   -8.83% /  -10.20% |
| 60 sessions | 851 | 18 |  -23.49% |  -26.13% |  -25.88% | 12% |   -3.51% |  -19.97% /  -22.75% |   -4.99% |  -18.50% /  -21.43% |
| sell on validation | 2204 | 70 |   -2.78% |   -2.32% |   -3.56% | 32% |   -0.10% |   -2.68% /   -2.22% |   -0.32% |   -2.46% /   -1.94% |

## The 20-session horizon, in words

These 2126 trades were entered on 56 mornings, 2026-08-14 to 2026-11-05, so this is one window of market rather than a track record. It will read differently every month until the ledger covers several.
The average one lost to SPY by 9.61 points; the median one lost to it by 10.97.

## Every entry day at 20 sessions

One row here is one morning's worth of signals, which is one market move. Read the number of rows, not the number of trades, when judging how much any average above is worth.

| entry day | trades | mean | median | SPY itself | excess vs SPY |
|---|---:|---:|---:|---:|---:|
| 2026-08-14 | 94 |  -13.70% |  -15.28% |   -2.27% |  -11.43% |
| 2026-08-17 | 98 |  -15.32% |  -18.31% |   -2.42% |  -12.90% |
| 2026-08-18 | 105 |  -12.28% |  -15.15% |   -1.91% |  -10.37% |
| 2026-08-19 | 35 |   -7.50% |  -10.38% |   -1.01% |   -6.49% |
| 2026-08-20 | 28 |   -0.44% |   +1.96% |   -0.31% |   -0.13% |
| 2026-08-21 | 28 |   -1.85% |   -3.87% |   +1.22% |   -3.08% |
| 2026-08-24 | 30 |   +1.97% |   -0.72% |   +1.38% |   +0.60% |
| 2026-08-25 | 23 |   -2.21% |   -4.23% |   +0.46% |   -2.68% |
| 2026-08-26 | 26 |   -0.76% |   -7.01% |   +0.57% |   -1.33% |
| 2026-08-28 | 66 |   +2.04% |   +3.28% |   -0.55% |   +2.59% |
| 2026-08-31 | 60 |   +7.12% |   +6.63% |   -0.12% |   +7.25% |
| 2026-09-01 | 28 |   +6.18% |   +6.89% |   +0.36% |   +5.82% |
| 2026-09-02 | 14 |   +5.01% |   +9.77% |   +0.10% |   +4.91% |
| 2026-09-03 | 14 |   +6.13% |   +9.10% |   -0.21% |   +6.34% |
| 2026-09-04 | 28 |   -0.59% |   -3.80% |   +0.85% |   -1.45% |
| 2026-09-08 | 41 |   +3.25% |   +6.50% |   +1.97% |   +1.28% |
| 2026-09-09 | 64 |   +5.36% |   +5.69% |   +2.20% |   +3.16% |
| 2026-09-10 | 69 |   +3.83% |   +4.68% |   +2.38% |   +1.45% |
| 2026-09-11 | 42 |   +5.19% |   +3.20% |   +2.12% |   +3.07% |
| 2026-09-14 | 52 |   +8.42% |   +7.30% |   +2.52% |   +5.90% |
| 2026-09-15 | 15 |   +6.01% |   +5.12% |   +2.98% |   +3.03% |
| 2026-09-16 | 19 |   -0.67% |   -3.24% |   +2.32% |   -2.99% |
| 2026-09-17 | 24 |   -4.17% |   -5.91% |   +1.46% |   -5.62% |
| 2026-09-18 | 45 |  -12.41% |  -12.36% |   +0.20% |  -12.62% |
| 2026-09-21 | 50 |  -14.48% |  -14.37% |   -0.91% |  -13.57% |
| 2026-09-22 | 68 |  -15.69% |  -15.48% |   -0.56% |  -15.13% |
| 2026-09-23 | 75 |  -11.13% |  -11.73% |   +0.69% |  -11.81% |
| 2026-09-24 | 67 |  -18.84% |  -19.48% |   -0.42% |  -18.42% |
| 2026-09-25 | 53 |  -21.31% |  -21.11% |   -1.48% |  -19.83% |
| 2026-09-28 | 65 |  -19.10% |  -21.12% |   -0.03% |  -19.07% |
| 2026-09-29 | 60 |  -16.35% |  -17.54% |   +0.71% |  -17.06% |
| 2026-09-30 | 61 |  -13.25% |  -13.01% |   +1.27% |  -14.52% |
| 2026-10-01 | 58 |  -15.82% |  -17.56% |   +0.70% |  -16.52% |
| 2026-10-02 | 48 |  -23.25% |  -26.13% |   -1.81% |  -21.44% |
| 2026-10-06 | 81 |  -23.13% |  -25.70% |   -3.18% |  -19.96% |
| 2026-10-07 | 83 |  -22.99% |  -25.36% |   -1.34% |  -21.65% |
| 2026-10-08 | 48 |  -30.37% |  -35.31% |   -5.29% |  -25.08% |
| 2026-10-09 | 40 |  -28.46% |  -32.61% |   -5.56% |  -22.90% |
| 2026-10-13 | 33 |  -16.08% |  -16.52% |   -3.61% |  -12.47% |
| 2026-10-14 | 18 |   -1.27% |   -2.97% |   -1.27% |   -0.00% |
| 2026-10-15 | 7 |   -4.46% |   -1.21% |   -1.90% |   -2.56% |
| 2026-10-16 | 1 |   +4.13% |   +4.13% |   -1.16% |   +5.29% |
| 2026-10-19 | 8 |   -4.84% |   -4.08% |   -3.46% |   -1.38% |
| 2026-10-20 | 4 |   -5.99% |   -5.66% |   -4.76% |   -1.23% |
| 2026-10-21 | 2 |   +1.10% |   +1.10% |   -5.55% |   +6.65% |
| 2026-10-22 | 10 |  -16.52% |  -15.36% |   -6.29% |  -10.22% |
| 2026-10-23 | 7 |  -17.62% |  -15.49% |   -9.23% |   -8.39% |
| 2026-10-26 | 4 |  -23.28% |  -18.68% |   -5.63% |  -17.65% |
| 2026-10-27 | 6 |  -19.00% |  -19.83% |   -6.61% |  -12.38% |
| 2026-10-28 | 22 |  -26.31% |  -31.09% |   -7.20% |  -19.11% |
| 2026-10-29 | 27 |  -23.56% |  -28.37% |   -5.33% |  -18.23% |
| 2026-10-30 | 26 |  -14.67% |  -16.89% |   -3.02% |  -11.66% |
| 2026-11-02 | 13 |   -6.98% |   -9.90% |   -1.74% |   -5.25% |
| 2026-11-03 | 14 |   -8.09% |   -6.35% |   -2.05% |   -6.03% |
| 2026-11-04 | 11 |   -1.77% |   -1.47% |   -3.60% |   +1.83% |
| 2026-11-05 | 8 |   +6.64% |   +9.62% |   -0.67% |   +7.32% |

## Every entry day at sell on validation

One row here is one morning's worth of signals, which is one market move. Read the number of rows, not the number of trades, when judging how much any average above is worth.

| entry day | trades | mean | median | SPY itself | excess vs SPY |
|---|---:|---:|---:|---:|---:|
| 2026-08-14 | 94 |   -4.94% |   -6.00% |   -1.29% |   -3.66% |
| 2026-08-17 | 98 |   -7.83% |   -8.42% |   -1.11% |   -6.73% |
| 2026-08-18 | 105 |   -4.44% |   -3.99% |   -0.15% |   -4.29% |
| 2026-08-19 | 35 |   -4.51% |   -5.09% |   -0.58% |   -3.93% |
| 2026-08-20 | 28 |   -0.07% |   -0.29% |   -0.02% |   -0.05% |
| 2026-08-21 | 28 |   -4.87% |   -4.76% |   -0.09% |   -4.77% |
| 2026-08-24 | 30 |   -4.09% |   -4.21% |   -0.01% |   -4.08% |
| 2026-08-25 | 23 |   -3.45% |   -3.84% |   -0.24% |   -3.20% |
| 2026-08-26 | 26 |   -5.20% |   -5.14% |   -0.02% |   -5.18% |
| 2026-08-28 | 66 |   -6.08% |   -5.68% |   -1.02% |   -5.06% |
| 2026-08-31 | 60 |   -2.83% |   -2.49% |   -0.55% |   -2.28% |
| 2026-09-01 | 28 |   -0.47% |   -0.19% |   +0.28% |   -0.75% |
| 2026-09-02 | 14 |   -2.28% |   -0.83% |   +0.04% |   -2.32% |
| 2026-09-03 | 14 |   -1.20% |   -0.03% |   -1.21% |   +0.01% |
| 2026-09-04 | 28 |   -3.03% |   -2.30% |   -0.87% |   -2.16% |
| 2026-09-08 | 41 |   -4.21% |   -4.55% |   -0.53% |   -3.68% |
| 2026-09-09 | 64 |   -4.67% |   -4.51% |   -0.10% |   -4.56% |
| 2026-09-10 | 69 |   -1.12% |   -0.20% |   +0.60% |   -1.72% |
| 2026-09-11 | 42 |   -4.98% |   -5.41% |   -0.46% |   -4.52% |
| 2026-09-14 | 52 |   +1.71% |   +1.19% |   -0.02% |   +1.73% |
| 2026-09-15 | 15 |   +1.87% |   +1.60% |   +0.77% |   +1.10% |
| 2026-09-16 | 19 |   +5.24% |   +1.68% |   +1.99% |   +3.25% |
| 2026-09-17 | 24 |   +2.02% |   +0.20% |   +1.07% |   +0.94% |
| 2026-09-18 | 45 |   +2.84% |   +1.47% |   +1.01% |   +1.83% |
| 2026-09-21 | 50 |   -0.16% |   -0.89% |   -0.44% |   +0.28% |
| 2026-09-22 | 68 |   -2.11% |   -1.97% |   -0.48% |   -1.63% |
| 2026-09-23 | 75 |   +0.31% |   -0.27% |   +0.24% |   +0.06% |
| 2026-09-24 | 67 |   -0.15% |   +0.46% |   +0.37% |   -0.52% |
| 2026-09-25 | 53 |   -1.28% |   -0.71% |   -0.08% |   -1.20% |
| 2026-09-28 | 65 |   +0.47% |   +1.29% |   +0.74% |   -0.27% |
| 2026-09-29 | 60 |   -0.42% |   +0.32% |   +1.02% |   -1.44% |
| 2026-09-30 | 61 |   -0.91% |   -0.05% |   +1.26% |   -2.17% |
| 2026-10-01 | 58 |   -2.36% |   -1.06% |   +1.26% |   -3.62% |
| 2026-10-02 | 48 |   -6.67% |   -6.46% |   +0.63% |   -7.30% |
| 2026-10-06 | 81 |   -6.24% |   -5.50% |   -0.50% |   -5.74% |
| 2026-10-07 | 83 |   -4.63% |   -2.72% |   -0.25% |   -4.38% |
| 2026-10-08 | 48 |   -2.85% |   -1.54% |   +0.21% |   -3.05% |
| 2026-10-09 | 40 |   -6.18% |   -5.46% |   -0.41% |   -5.77% |
| 2026-10-13 | 33 |   -5.12% |   -3.49% |   -0.84% |   -4.28% |
| 2026-10-14 | 18 |   -0.78% |   -2.78% |   -0.11% |   -0.67% |
| 2026-10-15 | 7 |   +0.64% |   +0.22% |   +0.11% |   +0.53% |
| 2026-10-16 | 1 |   +6.57% |   +6.57% |   +0.73% |   +5.84% |
| 2026-10-19 | 8 |   -0.62% |   -0.87% |   -0.09% |   -0.53% |
| 2026-10-20 | 4 |   -0.14% |   +0.64% |   -0.09% |   -0.05% |
| 2026-10-21 | 2 |   -1.06% |   -1.06% |   -0.98% |   -0.08% |
| 2026-10-22 | 10 |   +0.23% |   -0.24% |   -0.43% |   +0.66% |
| 2026-10-23 | 7 |   +1.13% |   +0.55% |   +0.23% |   +0.91% |
| 2026-10-26 | 4 |   +2.80% |   +1.25% |   -0.37% |   +3.17% |
| 2026-10-27 | 6 |   -1.32% |   -0.05% |   -0.69% |   -0.63% |
| 2026-10-28 | 22 |   -9.13% |   -9.03% |   -1.61% |   -7.52% |
| 2026-10-29 | 27 |   -7.32% |   -7.59% |   -1.41% |   -5.91% |
| 2026-10-30 | 26 |   -1.39% |   +0.27% |   +0.23% |   -1.63% |
| 2026-11-02 | 13 |   +0.15% |   -0.20% |   +0.60% |   -0.45% |
| 2026-11-03 | 14 |   -5.12% |   -1.18% |   +0.02% |   -5.14% |
| 2026-11-04 | 11 |   -4.84% |   -4.56% |   -2.14% |   -2.70% |
| 2026-11-05 | 8 |   +3.25% |   +2.09% |   +0.32% |   +2.93% |
| 2026-11-06 | 5 |   +2.78% |   +2.65% |   +1.18% |   +1.60% |
| 2026-11-10 | 5 |   -3.12% |   -2.79% |   -0.11% |   -3.02% |
| 2026-11-11 | 10 |   -6.91% |   -6.44% |   -1.98% |   -4.93% |
| 2026-11-12 | 16 |   -3.46% |   -2.46% |   -1.14% |   -2.32% |
| 2026-11-13 | 10 |   -2.00% |   -1.61% |   -1.71% |   -0.29% |
| 2026-11-16 | 9 |   +0.37% |   +0.50% |   -0.25% |   +0.62% |
| 2026-11-17 | 3 |   +3.44% |   +3.77% |   +0.69% |   +2.75% |
| 2026-11-18 | 6 |   +3.26% |   +1.90% |   +0.69% |   +2.56% |
| 2026-11-19 | 1 |   +5.05% |   +5.05% |   +1.18% |   +3.87% |
| 2026-11-20 | 6 |  +11.11% |  +10.61% |   +5.00% |   +6.11% |
| 2026-11-24 | 3 |   -5.76% |   -5.37% |   -2.17% |   -3.59% |
| 2026-12-01 | 2 |   +4.80% |   +4.80% |   +0.00% |   +4.80% |
| 2026-12-02 | 1 |  +10.76% |  +10.76% |   -0.66% |  +11.42% |
| 2026-12-03 | 1 |   +0.52% |   +0.52% |   +0.14% |   +0.38% |

## Data check: are these the prices the digest printed?

**No, and every number above is suspect.** 114 of 2240 signals (5.1%) disagree with the close the digest recorded on the same date, so the returns are measured from prices the tool never claimed.

First ten:

| ticker | date | digest said | bars say | gap |
|---|---|---:|---:|---:|
| SNDK | 2026-08-13 | 1,528.11 | 191.01 | -87.50% |
| HMY | 2026-08-13 | 19.26 | 18.84 | -2.18% |
| ADEA | 2026-08-13 | 28.69 | 28.52 | -0.59% |
| SNDK | 2026-08-14 | 1,641.11 | 205.14 | -87.50% |
| ADEA | 2026-08-14 | 29.83 | 29.66 | -0.57% |
| VSH | 2026-08-14 | 35.08 | 34.84 | -0.68% |
| POWI | 2026-08-14 | 62.75 | 62.18 | -0.91% |
| AUGO | 2026-08-14 | 76.02 | 74.51 | -1.99% |
| HMY | 2026-08-14 | 19.44 | 19.02 | -2.16% |
| SNDK | 2026-08-17 | 1,786.85 | 223.36 | -87.50% |

## By screen, at 20 sessions

Descriptive. A screen looking better here is not a reason to promote it: these are overlapping subsets of one small sample, and choosing among them after the fact is the search that the September pre-registration exists to prevent.

| screen | n | mean | median | trim best 5% | excess vs SPY | excess vs VT |
|---|---:|---:|---:|---:|---:|---:|
| breakout | 67 |  -13.98% |  -14.18% |  -15.76% |  -13.33% |  -12.38% |
| tradability | 1593 |  -11.18% |  -12.27% |  -13.36% |  -10.53% |   -9.65% |
| trend | 2086 |  -10.35% |  -11.63% |  -12.47% |   -9.57% |   -8.79% |

---

Benchmarks: **SPY**, like for like: US large caps over the same sessions; **VT**, the tracker gate: buy the world instead, proxy for VWRP.

Nothing here is financial advice or a verdict on any screen. It is a record of what the tool claimed and what happened next.
