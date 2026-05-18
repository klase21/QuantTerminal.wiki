# Architecture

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