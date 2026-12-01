[🇧🇷 Português](https://github.com/skaildev) · 🇺🇸 English

# skail

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Docs](https://img.shields.io/badge/docs-docs.skail.dev-blue)](https://docs.skail.dev)
[![Site](https://img.shields.io/badge/site-skail.dev-black)](https://skail.dev)

**Durable execution platform.** Fault tolerance without a PhD in distributed systems.

Write code as if failures did not exist. Every step of the function becomes a durable checkpoint: after a crash, a deploy or a reboot, the run resumes exactly where it stopped, without repeating what was already done. In C# and in TypeScript.

```csharp
[SkailFunction]
public async SkailTask<string> CloseOrderAsync(Order order)
{
    // each call below is a [SkailCommand]: a recorded step, with retries
    var reservation = await ReserveStockAsync(order);
    if (!reservation.Confirmed) return "out of stock";

    var charge = await ChargeCardAsync(order);
    if (!charge.Approved)
    {
        await ReleaseStockAsync(reservation);   // undo the previous step
        return "payment declined";
    }

    var invoice = await IssueInvoiceAsync(order);
    if (!invoice.Authorized)
    {
        await RefundChargeAsync(charge);        // undo in reverse order:
        await ReleaseStockAsync(reservation);   // the refund first, then the stock
        return "cancelled with refund";
    }

    return "confirmed";
}
```

A durable saga in plain code: `if`, `return` and the compensations in reverse order. No `Saga` class, no state machine, no dedicated framework. If the server goes down between `ChargeCardAsync` and `IssueInvoiceAsync`, the run resumes at `IssueInvoiceAsync` when the server is back, without charging the card again.

In TypeScript it is the same code, with decorators:

```ts
@SkailFunction()
async CloseOrder(order: Order): Promise<string> {
  const reservation = await this.ReserveStock(order); // @SkailCommand()
  if (!reservation.confirmed) return "out of stock";
  // ...
}
```

## What changes in practice

Without skail, a saga like this needs:

```text
MassTransit/NServiceBus saga         → a state machine class
Polly retry policies                 → config per external call
Hangfire/Quartz                      → a timer to schedule the next attempt
State database                       → knowing at which step each order stopped
Datadog/ELK                          → custom observability
```

With skail: the code above. `[SkailFunction]` on the function and `[SkailCommand]` on the steps do the rest.

## Durable AI agents

Every decision of the model and every tool call is a recorded step. A crash in the middle of a chain of calls? skail resumes at the next step, without calling the model again for what it already decided.

```csharp
[SkailFunction]
public async SkailTask<string> AssistCustomerAsync(string question)
{
    var conversation = new List<string> { question };

    for (var step = 1; step <= 6; step++)
    {
        var decision = await DecideNextStepAsync(conversation.ToArray());   // [SkailCommand]: the model
        if (decision.Answer is not null) return decision.Answer;

        var result = await UseToolAsync(decision.Tool, decision.Argument);   // [SkailCommand]
        conversation.Add(result);   // a crash here? it resumes here, without asking the model again
    }

    return await EscalateToHumanAsync(conversation.ToArray());
}
```

## What is built in

The docs are in Portuguese.

**[Durable execution](https://docs.skail.dev/comece-aqui/como-funciona)** — every step is a checkpoint. Crash, deploy, reboot: it resumes where it stopped. No state database, no queue, no framework.

**[Automatic retries](https://docs.skail.dev/construa/conceitos/retries-e-idempotencia)** — the tax authority is down? skail tries the step again by itself, with a growing wait, without repeating the steps that already worked. No `Polly`. The number of attempts is set on the `[SkailCommand]`.

**[Time Travel Debug](https://docs.skail.dev/referencia/portal/time-travel-debug)** — replay a production run in your IDE, step by step, with the original arguments and results, without touching the external systems.

**[Monitor](https://docs.skail.dev/referencia/portal/monitor)** — every function becomes an execution tree: every step, every retry, input and output, on the timeline. No code instrumentation.

**[No paradigm shift](https://docs.skail.dev/comece-aqui/como-funciona)** — `[SkailFunction]` on the function and `[SkailCommand]` on the methods that do I/O (`@SkailFunction()` and `@SkailCommand()` in TypeScript). Your C# stays C#, your TypeScript stays TypeScript. No DSL, no configuration JSON, no new language.

## Quick start

1. In the [portal](https://dash.skail.dev), create an account and an environment, and register the workload of the example: `usdquote:v1.0.0` for the USD quote. The [Quickstart](https://docs.skail.dev/comece-aqui/quickstart) shows the steps.
2. Clone the example and run it:

```bash
git clone https://github.com/skaildev/skail-usd-quote-dotnet   # or skail-usd-quote-node
cd skail-usd-quote-dotnet                                         # or skail-usd-quote-node
cp .env.example .env    # fill in SKAIL_SIDECAR, SKAIL_NAMESPACE and SKAIL_KEY (portal > Environments & keys > Connect)
scripts/run.sh          # then open http://localhost:8080
```

On Windows, in PowerShell: `copy .env.example .env`, then `powershell -ExecutionPolicy Bypass -File scripts\run.ps1`.

The script runs the example with what the machine has: Docker, then Podman, then the .NET SDK or Node.js, depending on the repository. Each step shows up in the [Monitor](https://dash.skail.dev/monitor). The other examples work the same way; the workload of each one is in its `.env.example`.

## Examples

Each example is an app with a page at http://localhost:8080, in C# and in TypeScript.

| Example | What it shows | C# | TypeScript |
|---|---|---|---|
| USD quote | A durable wait, and an external event to stop it | [dotnet](https://github.com/skaildev/skail-usd-quote-dotnet) | [node](https://github.com/skaildev/skail-usd-quote-node) |
| Saga | Compensation in reverse order when a step does not work out | [dotnet](https://github.com/skaildev/skail-saga-dotnet) | [node](https://github.com/skaildev/skail-saga-node) |
| Payment webhook | Resends of the same event land on the same run | [dotnet](https://github.com/skaildev/skail-payment-webhook-dotnet) | [node](https://github.com/skaildev/skail-payment-webhook-node) |
| Purchase approval | Human approval, with a deadline and an escalation | [dotnet](https://github.com/skaildev/skail-purchase-approval-dotnet) | [node](https://github.com/skaildev/skail-purchase-approval-node) |
| Document signing | Two signatures in any order, with a deadline and compensation | [dotnet](https://github.com/skaildev/skail-document-signing-dotnet) | [node](https://github.com/skaildev/skail-document-signing-node) |
| Subscription cycle | Free trial, a monthly charge, a retry and cancellation | [dotnet](https://github.com/skaildev/skail-subscription-cycle-dotnet) | [node](https://github.com/skaildev/skail-subscription-cycle-node) |
| Batch billing | Fan-out and fan-in, with a retry per invoice | [dotnet](https://github.com/skaildev/skail-batch-billing-dotnet) | [node](https://github.com/skaildev/skail-batch-billing-node) |
| Catalog import | One catalog page per step, resuming where it stopped | [dotnet](https://github.com/skaildev/skail-catalog-import-dotnet) | [node](https://github.com/skaildev/skail-catalog-import-node) |
| Agent with tools | An AI agent that does not repeat decisions after a crash | [dotnet](https://github.com/skaildev/skail-agent-with-tools-dotnet) | [node](https://github.com/skaildev/skail-agent-with-tools-node) |

## Languages

**Durable functions in C# (.NET 8+) and TypeScript (Node.js 20.12+).** From any other language — Python, Go, Java, Delphi, Ruby — you start functions and send events through the [HTTP API](https://docs.skail.dev/referencia/api-http): two routes and three headers, for any system that can `POST`.

## More

- [Docs](https://docs.skail.dev) (in Portuguese) — getting started, patterns and the API reference
- [Portal](https://dash.skail.dev) — environments, workloads and the Monitor

---

In production: **Nota Gateway** (millions of tax transactions a month).

*freedom to scale.*
