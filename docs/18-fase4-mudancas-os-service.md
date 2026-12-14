# O que muda no OS Service para seguir a orquestração com SQS

> [← Voltar ao índice](./README.md)

Rascunho de 2026-12-12, a partir da branch `develop` de `Guilherme-silva-santos/tech-challenge-fiap-ordem-servico` (PRs #1 a #11). Desenho proposto: saga orquestrada pelo OS Service, mensageria SQS ([ADR-004](./16-adrs/adr-004-saga-orquestrada.md) e [contrato](./17-fase4-contrato-mensagens.md)).

Resumo: a maior parte do código fica. O que muda é a camada de saga (de reagir a eventos para mandar comandos e esperar respostas) e o adapter de mensageria (RabbitMQ para SQS).

## 1. Fica como está

| Parte | Onde | Por quê |
| ----- | ---- | ------- |
| Domínio da OS, `Money` em centavos, status, regras de transição | `src/service-order/domain` | Independe do desenho da saga |
| Casos de uso HTTP (abrir, itens, cancelar, consultar, consulta pública) | `application/use-cases`, `infrastructure/http` | Só ganham as checagens da seção 4 |
| Outbox, inbox por `messageId`, transação única OS + saga + outbox | `src/messaging`, `prisma-*-store`, `transaction-runner` | É exatamente o que o contrato pede (seção 8) |
| Tabela de estado da saga e job de prazos | `service_order_sagas`, `expire-saga-steps.use-case.ts`, `saga-timeout.scheduler.ts` | Viram o estado e os prazos do orquestrador |
| Propagação de trace e métricas da saga | `observability/`, `otel-saga-metrics.ts` | Atende o KAN-91 |
| Validação por JSON Schema e `contracts:export` | `infrastructure/saga/contract-*` | Só troca os arquivos de contrato |
| Estrutura do BDD, k8s, CI com Sonar, `SAGA_ENABLED` | `test/bdd`, `k8s/`, `.github` | Ajuste pontual nos cenários |

## 2. Mensageria: RabbitMQ → SQS

- Voltar o adapter `src/messaging/adapters/sqs` do `service-template` (as interfaces `MessagePublisher` e `MessageHandler` são as mesmas) e tirar o `rabbitmq-broker.ts`, o `amqplib` e o RabbitMQ do `docker-compose` e do k8s.
- Publicar em `billing.commands` e `execucao.commands`; consumir só `orchestrator.replies` (contrato, seção 3).
- Retry e DLQ passam a ser do SQS (visibility timeout + redrive com `maxReceiveCount`), não TTL do RabbitMQ.
- O "evento que chega cedo volta para o retry" deixa de ser necessário: com um comando em voo por saga, resposta que não é do passo atual é ignorada e registrada (contrato, seção 7).
- Local e CI: adapter em memória (já existe) ou LocalStack.

## 3. Saga: de `ChoreographedSaga` para orquestrador

O mapa `reactions` continua sendo o coração; muda o que cada reação faz: em vez de publicar um evento, grava o próximo **comando** na outbox.

| Hoje (evento) | Pelo contrato (resposta recebida) | O orquestrador então envia |
| ------------- | --------------------------------- | -------------------------- |
| publica `service-order.opened` | — (abertura via HTTP) | `execucao.diagnosticar` |
| `diagnosis.started` | sai (a Execução não publica) | — |
| `diagnosis.completed` | `execucao.diagnostico-concluido` | `billing.gerar-orcamento` (substitui `service-order.quote-requested`) |
| `quote.sent` | `billing.orcamento-gerado` | — (começa o prazo de aprovação) |
| `quote.approved` | `billing.orcamento-aprovado` | `billing.cobrar` |
| — | `billing.cobranca-criada` (novo) | — (começa o prazo de pagamento) |
| `quote.rejected` | `billing.orcamento-recusado` | — (OS `rejeitada`) |
| `quote.failed` | `billing.orcamento-falhou`, `billing.cobranca-falhou` | compensações |
| `payment.confirmed` | `billing.pagamento-confirmado` | `execucao.executar` (substitui `stock.reservation-requested`) |
| `payment.failed` | `billing.pagamento-recusado` | **nada**: o cliente tenta de novo até o prazo (hoje cancela) |
| — | `execucao.pecas-reservadas`, `execucao.reserva-falhou` (novos) | — ou compensações |
| — | `execucao.reparo-iniciado` (novo, pivô) | — |
| `execution.completed` | `execucao.finalizada` | — (OS `finalizada`, saga `CONCLUIDA`) |
| `execution.failed` | sai: depois do pivô só há retentativa | — |
| publica `service-order.cancelled` (`refundRequired`) e `stock.release-requested` | — | sequência de compensações, uma por vez: `execucao.liberar-pecas` → `billing.estornar-pagamento` → `billing.cancelar-orcamento` → `execucao.cancelar-diagnostico` |

Passos da saga (`saga_step`), em migration nova (append-only):

- Hoje: `awaiting_diagnosis, in_diagnosis, awaiting_quote, awaiting_customer, awaiting_payment, in_execution, completed, compensated`.
- Proposta: `awaiting_diagnosis, awaiting_quote, awaiting_customer, awaiting_charge, awaiting_payment, awaiting_reservation, awaiting_repair_start, in_execution, compensating, completed, compensated, stuck`.
- Para compensar uma por vez: guardar na saga a lista do que já foi feito (orçamento gerado, cobrado, pago, peças reservadas). O `stock_reserved` que já existe é o começo disso.
- Tabela de transições (`saga_transicao` no KAN-96): cada mudança de passo com o motivo e o tipo da mensagem que a causou. Hoje só existe o histórico de status da OS.

## 4. Regras que mudam

- **Status novo `AWAITING_PAYMENT` (`aguardando_pagamento`).** Hoje a OS fica em `aguardando_aprovacao` durante o pagamento.
- **Cancelamento depois do pivô:** responder 409 `SAGA_APOS_PIVO`. Hoje `IN_EXECUTION` é cancelável, com estorno.
- **Pagamento recusado não cancela** (ver tabela acima).
- **Estoque:** a reserva acontece no `execucao.executar`, depois do pagamento, e não no fim do diagnóstico.

## 5. Formato das mensagens

- Envelope do template, igual ao do Billing e da Execução. `sagaId` = id da OS serve (uma saga por OS).
- Dinheiro em **centavos inteiros** (`precoUnitarioCentavos`): usar `Money.cents`, não `toString()`.
- Tipos de item: `SERVICO` e `PECA`, como o Billing aceita. `SUPPLY` (insumo) precisa de decisão (seção 6).
- `billing.gerar-orcamento` exige `cliente.nome` e `cliente.email`. Hoje o OS manda `customer.document` e não tem o e-mail.
- Prazos: o contrato usa `SAGA_PRAZO_APROVACAO_MIN`, `SAGA_PRAZO_PAGAMENTO_MIN`, `SAGA_VERIFICACAO_PRAZOS_SEG`; o código usa `SAGA_*_TIMEOUT_MS`. Tanto faz qual fica, desde que seja um só.

## 6. Decisões que o grupo ainda precisa tomar

1. **Dono dos itens e do catálogo.** No código do Guilherme, o mecânico lança serviços e peças na OS, com o catálogo e os preços vindo do monolito. No épico (KAN-90, KAN-95) e na Execução da Aléxia, catálogo e diagnóstico são da Execução. Escolher um dos dois muda o `execucao.diagnosticar` e o `diagnostico-concluido`.
2. **Monolito no ar.** O OS Service ainda depende do monolito (usuários, clientes, veículos, login). Dá para manter como está e explicar no PDF, mas aí são 4 serviços rodando.
3. **E-mail do cliente** para o Billing: o OS busca e manda, ou o Billing busca.
4. **Insumo (`SUPPLY`):** vira `PECA` no orçamento ou o Billing ganha um tipo novo.
5. **Onde fica o OS Service:** no repositório do Guilherme (fora da organização do grupo, sem o ruleset do KAN-85 e sem acesso do `soat-architecture`) ou movido para `pedruvaz/`. Isso também decide onde entram o ADR e o contrato.
