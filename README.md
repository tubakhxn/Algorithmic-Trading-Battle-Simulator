# Algorithmic Trading Battle Simulator

## Developer: tubakhxn

This project simulates a competition between three trading strategies on historical stock data with animated equity curves and a live scoreboard.

## Strategies

1. **Momentum Strategy (Moving Average Crossover):**
   - Buys when a short-term moving average crosses above a long-term moving average, sells on the opposite cross.
2. **Mean Reversion Strategy (RSI-based):**
   - Buys when RSI indicates oversold, sells when overbought.
3. **Random Trading Baseline:**
   - Randomly buys or sells at each step, serving as a baseline for comparison.

## Features
- Downloads historical data (default: SPY)
- Modular strategy implementations
- Backtesting with performance metrics:
  - Cumulative returns
  - Sharpe ratio
  - Max drawdown
  - Win rate
- Animated equity curve race with live scoreboard
- Dark theme, smooth transitions, and celebration for the winner

## Usage
1. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Run the simulator:
   ```bash
   python main.py
   ```

## How to Fork
1. Click the **Fork** button at the top right of this repository on GitHub.
2. Clone your forked repo:
   ```bash
   git clone https://github.com/YOUR-USERNAME/Algorithmic-Trading-Battle-Simulator.git
   ```
3. Install requirements and start developing!

## File Structure
- `main.py`: Entry point, visualization, and animation
- `strategies.py`: Strategy implementations
- `backtester.py`: Backtesting engine and metrics
- `requirements.txt`: Dependencies
- `README.md`: This file

---

*For educational and demonstration purposes only. Not financial advice.*

---

Made by **tubakhxn**
