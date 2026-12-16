# CSharpCTrader SDK: C# / .NET SDK for the MetaRPC CTrader API

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Read accounts, stream prices and trade on CTrader from any .NET app. You talk to the MetaRPC cloud over gRPC, so you run no trading terminal.

> **Demo accounts only for now.** The production service currently accepts CTrader demo accounts, not live ones.

> **An open connection costs money.** With an API key, a connection is billed from `ConnectAsync` until `DisconnectAsync`. The first hour is the minimum. Closing your program or disposing the object does **not** stop it. Call `DisconnectAllAsync` in a `finally` block, as all examples here do.

**Before you connect.** [Estimate the cost](https://mrpc.pro/tools/terminal-cost?lang=en&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_en). Select **cTrader / TradeLocker**, set the number of connected accounts and enter zero copiers for an API-only estimate. [Preview the C# REST request](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22ct--csharp%22) without credentials. [Check the public cTrader REST contract](https://mrpc.pro/openapi/ct.json) or [run the Postman and Bruno checks](https://github.com/MetaRPC/MetaRPC/tree/main/api-clients). The SDK below uses gRPC.

<details>
<summary>Cost calculator in 16 languages</summary>

[English](https://mrpc.pro/tools/terminal-cost?lang=en&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_en) · [Español](https://mrpc.pro/tools/terminal-cost?lang=es&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_es) · [Português](https://mrpc.pro/tools/terminal-cost?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_pt) · [Français](https://mrpc.pro/tools/terminal-cost?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_fr) · [Русский](https://mrpc.pro/tools/terminal-cost?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_ru) · [中文](https://mrpc.pro/tools/terminal-cost?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_zh) · [日本語](https://mrpc.pro/tools/terminal-cost?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_ja) · [한국어](https://mrpc.pro/tools/terminal-cost?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_ko) · [العربية](https://mrpc.pro/tools/terminal-cost?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_ar) · [हिन्दी](https://mrpc.pro/tools/terminal-cost?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_hi) · [Bahasa Indonesia](https://mrpc.pro/tools/terminal-cost?lang=id&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_id) · [Türkçe](https://mrpc.pro/tools/terminal-cost?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_tr) · [Tiếng Việt](https://mrpc.pro/tools/terminal-cost?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_vi) · [ไทย](https://mrpc.pro/tools/terminal-cost?lang=th&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_th) · [বাংলা](https://mrpc.pro/tools/terminal-cost?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_bn) · [اردو](https://mrpc.pro/tools/terminal-cost?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=provider_sdk_setup&utm_content=csharpctrader_ur)

</details>

## Install

In an empty folder: clone this repository, make your own project **next to it** (not inside it, and do not clone into your project folder: .NET would compile both as one program), and add the reference.

```bash
git clone https://github.com/MetaRPC/CSharpCTrader.git
dotnet new console -o MyApp
cd MyApp
dotnet add reference ../CSharpCTrader/package/MetaRPC.CTrader.csproj
```

Put the quick start into `MyApp/Program.cs` and start it with `dotnet run`.

## Quick start

```csharp
using MetaRPC.CTrader;

// Get your API key at https://mrpc.pro/my
using var account = new CTraderAccount(apiKey: "your_mrpc_api_key");
var stop = new CancellationTokenSource();
Console.CancelKeyPress += (_, e) => { e.Cancel = true; stop.Cancel(); };   // without this, Ctrl+C skips the finally block
try
{
    // Sign in through your browser (or use AuthenticateWithTokensAsync if you already have a Spotware access token)
    var signIn = await account.BeginBrowserSignInAsync(stop.Token);
    Console.WriteLine(signIn.AuthorizeUrl);              // open this in your own browser, never send it to anybody
    await account.CompleteBrowserSignInAsync(signIn, null, stop.Token);

    for (var i = 0; i < account.Accounts.Count; i++)
        Console.WriteLine($"{i + 1}) {account.Accounts[i].AccountNumber} {account.Accounts[i].Name} {(account.Accounts[i].Live ? "LIVE" : "demo")}");
    Console.Write("Which account? ");
    var answer = Console.ReadLine();
    stop.Token.ThrowIfCancellationRequested();
    if (!int.TryParse(answer, out var n) || n < 1 || n > account.Accounts.Count || account.Accounts[n - 1].Live)
        throw new InvalidOperationException("Choose a demo account from the list.");

    await account.ConnectAsync(account.Accounts[n - 1].AccountId, null, stop.Token);
    var summary = await account.AccountSummaryAsync(stop.Token);
    Console.WriteLine($"{summary.Balance?.Value} {summary.Currency}");
}
catch (OperationCanceledException) { Console.WriteLine("Stopped."); }
finally
{
    foreach (var id in await account.DisconnectAllAsync())                     // ends the billing
        Console.WriteLine($"WARNING: connection {id} may still be open and billed.");
}
```

Run the examples with `dotnet run -- 1` (quick start), `2` (streaming) or `3` (trading, demo only).
They read `CTRADER_ACCESS_TOKEN`. Without it they use the browser.

**Ctrl+C.** Without a handler, .NET ends your program at once and skips every `finally` block. The connection then stays open and is billed. The examples catch Ctrl+C and SIGTERM (class `Stopper`): before the buy nothing is sent any more; after the buy the example tries once to close it, disconnects, and prints a `WARNING` if a position or a connection may still be open.

**A closed window** gives less time: Windows ends a program about 5 seconds after its window is closed. The example prints its warnings first, then sends the close, and disconnects when the close is answered or 2 seconds later. On a slow link, or when the close waits behind another trade, the position or the connection can stay open. Use Ctrl+C when you can.

## Three layers

| Class | Use it for |
| :-- | :-- |
| `CTraderAccount` | every API call, one method each |
| `CTraderService` | plain decimals, symbol names, waiting for a result |
| `CTraderSugar` | one-line trading: `BuyMarketAndWaitAsync`, `ProtectAsync`, `CloseAsync`, `CloseAllAsync` |

## Trade

```csharp
using MetaRPC.CTrader.Api;

var service = new CTraderService(account);
var sugar = new CTraderSugar(service);

if ((await service.PositionsAsync("EURUSD")).Count > 0) return;       // some accounts merge positions: do not touch an older one
var bought = await sugar.BuyMarketAndWaitAsync("EURUSD", 1000m);   // 1000 units
if (bought.Position is { } position && bought.Filled is { } mine)          // only with the broker's own position id
{
    Console.WriteLine($"{mine} units");                            // can be smaller than what you ordered
    await service.WaitForResultAsync(await sugar.ProtectAsync(position.Id, stopLoss: 1.05m));
    await service.WaitForResultAsync(await sugar.CloseAsync(position.Id, mine));
}
else if (bought.Command.State != CommandState.Rejected)
    Console.WriteLine("WARNING: no position found, but one may be open. Check your positions.");
```

## Good to know

- **Quantities are units, not lots.** One standard lot of EURUSD is 100000 units.
- **A missing value means "not available", never zero.**
- **A trading call is sent exactly once.** If its answer is lost you get `TradeOutcomeUnknownException`. Call `ResolveOutcomeAsync` and check your positions. Do not send the order again blindly.
- **COMPLETED means "processing finished", not "fully filled".** Look at the position and its size.
- A command can come back as `SUBMITTED` (not settled yet) or `EXECUTION_UNKNOWN` (nobody knows). `WaitForResultAsync` asks until it is settled. See [Trading](docs/trading.md).
- cTrader does not accept a stop loss or take profit on a market order. Open the position, then call `ProtectAsync`.
- **A refresh token you pass to `AuthenticateWithTokensAsync` is used up.** Pass only the access token, or save `GrantId` and call `ConnectAsync(accountId, grantId)` next time.
- **Accounts that net positions:** an order can change an older position. `TradeResult.ExistedBefore` tells you, and `Filled` is what your order added. Close only that.
- **Cancelling is never swallowed.** A helper you cancel throws `TradeStoppedException`, or `TradeOutcomeUnknownException` when a trade was on its way. Both carry what was done so far.
- **Connecting again does not close the earlier connection.** `ConnectionIds` lists all of them. Running streams and started trades stay on the connection they began with.
- Reads are retried up to twice when the service is briefly unavailable. Streams subscribe again by themselves, also when they go silent for 45 seconds. A slow loop gets the newest event, not old ones.
- Errors are `ApiException`. Its `Code` holds a stable reason such as `TERMINAL_INSTANCE_NOT_FOUND`. A trading error also has `ClientRequestId`.
- **Without an API key you get a trial:** about 15 minutes, 3 connections per sign-in, connection ids chosen by the service. The id is the only secret of a trial, so keep it private. Never trade unattended with a trial.

## Links

- REST console: https://ct.mrpc.pro/apiui
- Portal and API keys: https://mrpc.pro/my

## License

[MIT](LICENSE)
