QuantTerminal uses a modular realtime streaming architecture.

```text
Exchange Streams
        ↓
WebSocket Hooks
        ↓
Zustand Global Stores
        ↓
Realtime UI Components
        ↓
Terminal Dashboard

## Current Data Sources
Binance Futures
Realtime websocket streams
Kline streams
Orderbook depth streams

## Planned Sources
Hyperliquid
Coinness
Jin10 / Chinese macro news
Polymarket
Kalshi
Onchain APIs