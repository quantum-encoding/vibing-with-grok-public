# Trading Extension

The Trading extension connects Vibing with Grok to Alpaca Markets for stock and crypto trading. You can view your portfolio, place trades, track market data, and even let the AI agent trade on your behalf.

## Setup

1. Create an account at [Alpaca Markets](https://alpaca.markets).
2. Generate API keys from your Alpaca dashboard (both a key and a secret).
3. In Vibing with Grok, go to **Settings** and enter your Alpaca API Key and Secret.
4. Go to the **Extensions Hub** and enable the Trading extension.
5. Click **Open Dashboard** to access the trading interface.

## Paper vs Live Trading

A toggle at the top of the dashboard switches between **Paper** and **Live** mode:

- **Paper mode** uses Alpaca's simulated environment. Trades are not real and no money is at risk. Use this to test strategies and get comfortable with the interface.
- **Live mode** uses real money. A confirmation dialog with a red warning appears before every live trade.

> Start with paper mode. Switch to live only when you are confident in what you are doing.

## Dashboard Tabs

### Overview

Shows your account summary and current positions:

- **Account Overview** -- Equity, buying power, cash, and portfolio value.
- **Positions Table** -- All open positions with symbol, quantity, market value, unrealized P&L, and current price.

### Trade

A focused order entry panel:

1. **Search** for a symbol (e.g., AAPL, BTC/USD). The search provides autocomplete suggestions.
2. Choose **BUY** or **SELL**.
3. Select order type: **Market** (execute immediately at current price) or **Limit** (execute only at your specified price or better).
4. Enter **Quantity** in shares or dollar amount -- toggle between the two with the arrow button.
5. For limit orders, set your **Limit Price**.
6. Choose **Time in Force**: Day, Good Till Cancelled, Immediate or Cancel, or Fill or Kill.
7. Review the estimated cost, then click the submit button.
8. A confirmation dialog shows all order details. Confirm to place the order.

### Market Data

Browse market data and manage your watchlist. Add symbols to track prices and trends.

### Orders

View your order history -- filled, pending, and cancelled orders.

## Crypto Ticker

A scrolling ticker bar at the top of the dashboard shows live crypto prices. Click any symbol to add it to your watchlist and jump to the Market Data tab.

## Agent Trading

When the Trading extension is enabled, the AI agent gains access to 11 trading tools. It can:

- Check your account balance and positions
- Look up quotes and search for assets
- Place buy and sell orders
- View order history

Most trading tools run without additional approval. However, **live trading** (when paper mode is off) is classified as high-risk and triggers a red confirmation modal that requires your explicit permission before the agent can execute real trades.

> The agent always asks for confirmation before placing live trades. You remain in control.

## Tips

- Use paper mode to test the agent's trading capabilities risk-free.
- The agent can execute multi-step trading strategies -- describe what you want in natural language.
- Check the Orders tab to verify what the agent has done after a trading session.
- Alpaca supports fractional shares, so you can buy dollar amounts of expensive stocks.
