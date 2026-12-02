# CSharpCTrader

C# SDK for the MetaRPC CTrader API. **Demo accounts only for now.**

!!! warning "An open connection costs money"
    With an API key, a connection is billed from `ConnectAsync` until `DisconnectAsync`. The first hour is the minimum.
    Closing your program or disposing the object does **not** stop it. Call `DisconnectAllAsync` in a `finally` block.

Start with [Sign in](sign-in.md), then read [Trading](trading.md) before you send an order.

| Class | Use it for |
| :-- | :-- |
| `CTraderAccount` | every API call, one method each |
| `CTraderService` | plain decimals, symbol names, waiting for a result |
| `CTraderSugar` | one-line trading |
