# MarketLab — Stock Market Simulator

A responsive, browser-based stock trading simulator for learning how portfolios, orders, and market movements work. It uses fictional companies and simulated prices only; it is not connected to a brokerage or a real market.

## Run it

Open `index.html` in any modern browser. No build step, dependencies, API keys, or server are required.

## Features

- Start with **$100,000** in virtual cash.
- Explore eight fictional companies and see automatically changing simulated prices.
- Buy and sell whole shares with cash and position checks before each order.
- Track cash, invested value, portfolio value, open positions, and unrealized gains or losses.
- View a responsive price chart, recent trades, and occasional random market events.
- Automatically save prices and portfolio state in browser `localStorage` so progress is restored on the same device.

## Notes

The chart's 1D, 1W, and 1M buttons adjust the displayed simulation history; the simulation creates fictional price data and does not provide real historical market data. Clearing browser storage resets the simulator to its starting state.
