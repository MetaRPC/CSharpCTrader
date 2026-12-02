# Account data

The code on this page needs:

```csharp
using MetaRPC.CTrader;
using MetaRPC.CTrader.Api;
```

| Method of `CTraderAccount` | What you get |
| :-- | :-- |
| `AccountSummaryAsync` | balance, equity, margin, profit |
| `OpenedOrdersAsync` | open positions and pending orders |
| `HistoryAsync` | deals |
| `BalanceOperationsAsync` | deposits, withdrawals and other balance changes |
| `JournalAsync` | recent events of this connection |
| `SymbolsAsync`, `SymbolInfoAsync` | instruments |
| `QuoteAsync` | bid and ask |
| `BarsAsync` | price bars: M1 M5 M15 M30 H1 H4 D1 W1 MN1 |
| `RequiredMarginAsync` | margin an order needs, if the provider can tell |
| `GetCapabilitiesAsync` | what the service supports right now |

Numbers arrive as exact decimal text. `CTraderAccount.Dec(value)` turns one into a `decimal?`. `null` means "not available", never zero.

## History and bars

```csharp
var service = new CTraderService(account);
var deals = await service.HistoryAsync(DateTimeOffset.UtcNow.AddDays(-7), DateTimeOffset.UtcNow);
var bars = await service.BarsAsync("EURUSD", "H1", DateTimeOffset.UtcNow.AddDays(-7), DateTimeOffset.UtcNow);
```

* A range is at most 31 days, for bars too. So one call gives about 4 weekly bars.
* `limit` is 1 to 1000. The helpers use 1000. `CTraderAccount.HistoryAsync` and `BarsAsync` need you to set it.
* `HasMore` true means there is more in this range: ask again for a smaller range.

## Symbol names

`SymbolAsync` looks for the name in exact case first, then in any case. If several names fit it throws `SYMBOL_AMBIGUOUS` and lists the ids. If no name fits it looks for an id. `SymbolByIdAsync` looks only for ids.
Symbol ids belong to one account: the same id can be another instrument on the next account. The SDK keeps one list per connection.
