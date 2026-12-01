🇧🇷 Português · [🇺🇸 English](https://github.com/skaildev/.github/blob/main/profile/README.en.md)

# skail

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Docs](https://img.shields.io/badge/docs-docs.skail.dev-blue)](https://docs.skail.dev)
[![Site](https://img.shields.io/badge/site-skail.dev-black)](https://skail.dev)

**Plataforma de execução durável**, com tolerância a falhas sem PhD em sistemas distribuídos.

Escreva código como se falhas não existissem. Cada passo da função vira um checkpoint durável: depois de um crash, um deploy ou um reboot, a execução retoma exatamente de onde parou, sem repetir o que já foi feito. Em C# e em TypeScript.

```csharp
[SkailFunction]
public async SkailTask<string> FecharPedidoAsync(Pedido pedido)
{
    // cada chamada abaixo é um [SkailCommand]: um passo gravado, com retry
    var reserva = await ReservarEstoqueAsync(pedido);
    if (!reserva.Confirmada) return "sem estoque";

    var cobranca = await CobrarCartaoAsync(pedido);
    if (!cobranca.Aprovada)
    {
        await LiberarEstoqueAsync(reserva);      // desfaz o passo anterior
        return "pagamento recusado";
    }

    var nota = await EmitirNotaFiscalAsync(pedido);
    if (!nota.Autorizada)
    {
        await EstornarCobrancaAsync(cobranca);   // desfaz em ordem inversa:
        await LiberarEstoqueAsync(reserva);      // primeiro o estorno, depois o estoque
        return "cancelado com estorno";
    }

    return "confirmado";
}
```

Uma saga durável em código comum: `if`, `return` e as compensações em ordem inversa. Sem classe `Saga`, sem state machine, sem framework dedicado. Se o servidor cair entre `CobrarCartaoAsync` e `EmitirNotaFiscalAsync`, a execução retoma em `EmitirNotaFiscalAsync` quando o servidor voltar, sem cobrar o cartão de novo.

Em TypeScript é o mesmo código, com decorators:

```ts
@SkailFunction()
async FecharPedido(pedido: Pedido): Promise<string> {
  const reserva = await this.ReservarEstoque(pedido); // @SkailCommand()
  if (!reserva.confirmada) return "sem estoque";
  // ...
}
```

## O que muda na prática

Sem skail, uma saga dessas precisa de:

```text
MassTransit/NServiceBus saga         → classe de state machine
Polly retry policies                 → config por chamada externa
Hangfire/Quartz                      → timer para agendar a nova tentativa
Banco de estado                      → saber em que passo cada pedido parou
Datadog/ELK                          → observabilidade customizada
```

Com skail: o código acima. `[SkailFunction]` na função e `[SkailCommand]` nos passos entregam o resto.

## Agentes de IA duráveis

Cada decisão do modelo e cada uso de ferramenta é um passo gravado. Crash no meio de uma cadeia de chamadas? O skail retoma do próximo passo, sem chamar o modelo de novo para o que ele já decidiu.

```csharp
[SkailFunction]
public async SkailTask<string> AtenderClienteAsync(string pergunta)
{
    var conversa = new List<string> { pergunta };

    for (var passo = 1; passo <= 6; passo++)
    {
        var decisao = await DecidirProximoPassoAsync(conversa.ToArray());   // [SkailCommand]: o modelo
        if (decisao.Resposta is not null) return decisao.Resposta;

        var resultado = await UsarFerramentaAsync(decisao.Ferramenta, decisao.Argumento);   // [SkailCommand]
        conversa.Add(resultado);   // crash aqui? retoma daqui, sem perguntar ao modelo de novo
    }

    return await PassarParaUmaPessoaAsync(conversa.ToArray());
}
```

## O que está embutido

**[Execução durável](https://docs.skail.dev/comece-aqui/como-funciona)** — cada passo é um checkpoint. Crash, deploy, reboot: retoma de onde parou. Sem banco de estado, sem fila, sem framework.

**[Retry automático](https://docs.skail.dev/construa/conceitos/retries-e-idempotencia)** — a SEFAZ caiu? O skail tenta o passo de novo sozinho, com espera crescente, sem repetir os passos que já deram certo. Sem `Polly`. O número de tentativas é configurável no `[SkailCommand]`.

**[Time Travel Debug](https://docs.skail.dev/referencia/portal/time-travel-debug)** — reproduza uma execução de produção na sua IDE, passo a passo, com os argumentos e os resultados originais, sem tocar nos sistemas externos.

**[Monitor](https://docs.skail.dev/referencia/portal/monitor)** — cada função vira uma árvore de execução: cada passo, cada nova tentativa, entrada e saída, na linha do tempo. Sem instrumentar o código.

**[Zero mudança de paradigma](https://docs.skail.dev/comece-aqui/como-funciona)** — `[SkailFunction]` na função e `[SkailCommand]` nos métodos que fazem I/O (`@SkailFunction()` e `@SkailCommand()` em TypeScript). Seu C# continua C#, seu TypeScript continua TypeScript. Sem DSL, sem JSON de configuração, sem linguagem nova.

## Quick start

1. No [portal](https://dash.skail.dev), crie a conta e um environment, e registre o workload do exemplo: `usdquote:v1.0.0` para a cotação do dólar. O [Quickstart](https://docs.skail.dev/comece-aqui/quickstart) mostra o passo a passo.
2. Clone o exemplo e rode:

```bash
git clone https://github.com/skaildev/skail-usd-quote-dotnet   # ou skail-usd-quote-node
cd skail-usd-quote-dotnet                                         # ou skail-usd-quote-node
cp .env.example .env    # preencha SKAIL_SIDECAR, SKAIL_NAMESPACE e SKAIL_KEY (portal > Environments & keys > Connect)
scripts/run.sh          # depois abra http://localhost:8080
```

No Windows, no PowerShell: `copy .env.example .env` e depois `powershell -ExecutionPolicy Bypass -File scripts\run.ps1`.

O script roda o exemplo com o que a máquina tiver: Docker, depois Podman, depois o SDK do .NET ou o Node.js, conforme o repositório. Cada passo aparece no [Monitor](https://dash.skail.dev/monitor). Os outros exemplos funcionam do mesmo jeito; o workload de cada um está no `.env.example`.

## Exemplos

Cada exemplo é um app com uma página em http://localhost:8080, em C# e em TypeScript.

| Exemplo | O que mostra | C# | TypeScript |
|---|---|---|---|
| Cotação do dólar | Espera durável e um evento externo para parar | [dotnet](https://github.com/skaildev/skail-usd-quote-dotnet) | [node](https://github.com/skaildev/skail-usd-quote-node) |
| Saga | Compensação em ordem inversa quando um passo não dá certo | [dotnet](https://github.com/skaildev/skail-saga-dotnet) | [node](https://github.com/skaildev/skail-saga-node) |
| Webhook de pagamento | Reenvios do mesmo evento caem na mesma execução | [dotnet](https://github.com/skaildev/skail-payment-webhook-dotnet) | [node](https://github.com/skaildev/skail-payment-webhook-node) |
| Aprovação de compra | Aprovação humana, com prazo e escalonamento | [dotnet](https://github.com/skaildev/skail-purchase-approval-dotnet) | [node](https://github.com/skaildev/skail-purchase-approval-node) |
| Assinatura de contrato | Duas assinaturas em qualquer ordem, com prazo e compensação | [dotnet](https://github.com/skaildev/skail-document-signing-dotnet) | [node](https://github.com/skaildev/skail-document-signing-node) |
| Cobrança recorrente | Teste grátis, cobrança mensal, nova tentativa e cancelamento | [dotnet](https://github.com/skaildev/skail-subscription-cycle-dotnet) | [node](https://github.com/skaildev/skail-subscription-cycle-node) |
| Faturamento em lote | Fan-out e fan-in, com nova tentativa por nota | [dotnet](https://github.com/skaildev/skail-batch-billing-dotnet) | [node](https://github.com/skaildev/skail-batch-billing-node) |
| Importação de catálogo | Uma página do catálogo por passo, retomando de onde parou | [dotnet](https://github.com/skaildev/skail-catalog-import-dotnet) | [node](https://github.com/skaildev/skail-catalog-import-node) |
| Agente com ferramentas | Agente de IA que não repete decisões depois de um crash | [dotnet](https://github.com/skaildev/skail-agent-with-tools-dotnet) | [node](https://github.com/skaildev/skail-agent-with-tools-node) |

## Linguagens

**Funções duráveis em C# (.NET 8+) e TypeScript (Node.js 20.12+).** De qualquer outra linguagem — Python, Go, Java, Delphi, Ruby — você inicia funções e envia eventos pela [API HTTP](https://docs.skail.dev/referencia/api-http): duas rotas e três cabeçalhos, para qualquer sistema que faz `POST`.

## Mais

- [Docs](https://docs.skail.dev) — primeiros passos, padrões e referência da API
- [Portal](https://dash.skail.dev) — environments, workloads e o Monitor

---

Em produção: **Nota Gateway** (milhões de transações fiscais/mês).

*freedom to scale.*
