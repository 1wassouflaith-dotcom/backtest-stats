# backtest-stats

A small Python tool that reads my practice backtest trades from a CSV file and reports win rate, average R, max drawdown, and an equity curve chart. I'm writing it myself while I learn Python through CS50x.

## Goal

Turn the trades I log during my weekend backtests into numbers I can trust, so I know what my edge really is.

## Trade log format

A file called trades.csv with one row per trade and these columns:

date, direction, entry, exit, result_r

## Build steps

- [ ] 1. Create trades.csv and log at least 20 practice trades
- [ ] 2. Read the CSV with Python's csv module and print how many trades there are
- [ ] 3. Calculate the win rate
- [ ] 4. Calculate the average R and the total R
- [ ] 5. Build the running equity curve (cumulative R) and find the max drawdown
- [ ] 6. Plot the equity curve with matplotlib and save it as equity_curve.png
- [ ] 7. Handle bad input: an empty file, a missing column, or a value that isn't a number
- [ ] 8. Write usage instructions and add a screenshot of the chart to this README
- [ ] 9. Commit after every step

## Rules

- I type all of the code myself. AI is for hints, explanations, and code review only.
- Practice data only. No live trading.
