# Contrato de mensagens da saga (Fase 4)

> **Rascunho para revisão (KAN-84), 2026-12-12, revisado em 2026-12-14 para aproveitar o código que já existe.** Decisão de arquitetura em [ADR-004](./16-adrs/adr-004-saga-orquestrada.md). Onde o rascunho escolheu algo que o grupo ainda não decidiu, o texto marca **[a confirmar]**. A seção 12 lista o que muda no código que já existe; a 13, o que o grupo precisa decidir.

Este documento é a fronteira entre OS Service, Billing e Execução. Mudar um nome de fila, um tipo de mensagem ou um campo obrigatório listado aqui é *breaking change*: exige versão nova da mensagem (seção 2.4) e atualização deste arquivo no mesmo PR.

## 1. Participantes

| Serviço | Papel na saga | Recebe comandos em | Responde em |
| ------- | ------------- | ------------------ | ----------- |
| OS Service (`app-oficina`) | Orquestrador | — | — (consome `orchestrator.replies`) |
| Billing | Participante | `billing.commands` | `orchestrator.replies` |
| Execução | Participante | `execucao.commands` | `orchestrator.replies` |

## 2. Convenções

### 2.1 Envelope

O do `service-template` (`src/messaging/message-envelope.ts`), sem mudança:

```ts
{
  messageId: string;      // UUID, único por mensagem; chave de idempotência
  type: string;           // ver 2.2
  version: number;        // 1 nesta fase; ver 2.4
  sagaId: string;         // UUID da saga; uma saga por OS
  correlationId: string;  // ver 2.3
  occurredAt: string;     // ISO 8601, UTC
  payload: T;
}
```

### 2.2 Nomes

- Comando: `<servico>.<verbo-no-infinitivo>`, em kebab-case. Ex.: `billing.gerar-orcamento`, `execucao.liberar-pecas`.
- Resposta: `<servico>.<fato-no-particípio>`. Ex.: `billing.orcamento-gerado`, `execucao.pecas-reservadas`.
- Falha de comando: `<servico>.<passo>-falhou`. Ex.: `billing.cobranca-falhou`.
- O prefixo é sempre o serviço que **publica** a resposta ou que **recebe** o comando.

### 2.3 `sagaId` e `correlationId`

- O orquestrador cria o `sagaId` ao abrir a OS. Todo comando e toda resposta da saga levam o mesmo `sagaId`.
- `correlationId` identifica a requisição que originou o fluxo (o `x-request-id` do `POST` que abriu a OS) e se mantém igual ao longo da saga. Respostas herdam `sagaId` e `correlationId` do comando; respostas que nascem de HTTP (aprovação do cliente, webhook, ações do mecânico) usam os valores gravados quando o comando correspondente chegou. É o que o Billing já faz. [a confirmar]
- O orquestrador associa uma resposta à saga pelo `sagaId` e ao passo pelo `type` (seção 5), não pelo `correlationId`.
- O OS Service pode usar o próprio id da OS como `sagaId`, já que há uma saga por OS.

### 2.4 Versão

- Mudança aditiva (campo opcional novo) não muda `version`.
- Mudança que quebra (renomear, remover ou mudar o tipo de um campo) publica `version: 2`; o consumidor aceita 1 e 2 até todos os produtores migrarem.

### 2.5 Dinheiro e identificadores

- Valores em **centavos, inteiro** (`...Centavos`). Nunca `number` com casas decimais.
- IDs são `string` (UUID). `osId` é o ID da OS no OS Service.
- Datas em ISO 8601 UTC.

## 3. Filas

| Fila lógica | Quem escreve | Quem lê | DLQ |
| ----------- | ------------ | ------- | --- |
| `billing.commands` | OS Service; o próprio Billing (estorno de pagamento tardio) | Billing | `billing.commands-dlq` |
| `execucao.commands` | OS Service | Execução | `execucao.commands-dlq` |
| `orchestrator.replies` | Billing, Execução | OS Service | `orchestrator.replies-dlq` |

- SQS Standard [a confirmar no KAN-88]. Os nomes físicos (com prefixo de ambiente) são resolvidos pelo adapter do template a partir das variáveis `MESSAGING_QUEUE_*`.
- O épico prevê também uma fila de comandos do OS Service. Neste contrato nenhum comando é destinado a ele, então ela não é necessária agora. [a confirmar]
- `maxReceiveCount` sugerido: 5 em todas as filas. [a confirmar no KAN-88]

## 4. Dono de cada dado

Este contrato aproveita o que cada serviço já implementou: os itens da OS e o catálogo ficam como o OS Service já faz (com o monolito), e o estoque fica com a Execução, que já reserva e libera peças.

| Dado | Dono (único que grava) | Viaja em mensagem? |
| ---- | ---------------------- | ------------------ |
| Usuários, login (JWT), clientes, veículos | Monolito (`app-oficina`) | Não; o OS Service guarda uma cópia (nome, documento, placa) ao abrir a OS |
| Catálogo de serviços, peças e insumos, com preço | Monolito (`app-oficina`) | Não; o OS Service copia nome e preço para o item da OS |
| OS, itens (serviços, peças e insumos lançados pelo mecânico), status, histórico | OS Service | Itens e preços em `billing.gerar-orcamento`; peças e insumos em `execucao.executar` e `execucao.liberar-pecas` |
| Saga e transições | OS Service | Não |
| Estoque de peças e insumos, reservas | Execução | Só o que falta, em `execucao.reserva-falhou` |
| Diagnóstico (andamento), fila de execução | Execução | Status nas respostas |
| Orçamento (itens e preços congelados), token de aprovação | Billing | Total e itens nas respostas |
| Pagamento, estorno, IDs do Mercado Pago | Billing | Link e IDs nas respostas |

Regras:

- Um serviço guarda cópia de dado alheio só como fotografia (o preço no item da OS, o item no orçamento), nunca como fonte da verdade, e nunca consulta o banco de outro. O OS Service consulta o monolito por HTTP, com circuit breaker, como já faz.
- O estoque do monolito deixa de ser usado: quem reserva e libera é a Execução, com os mesmos IDs de catálogo do monolito (em `string`).
- O monolito continua no ar como um quarto componente (cadastros e login). O enunciado pede no mínimo 3 microsserviços, então isso é permitido, mas precisa estar explicado no PDF.

## 5. Passos da saga

### 5.1 Caminho feliz

| # | Gatilho | Orquestrador envia | Resposta esperada | Status da OS depois |
| - | ------- | ------------------ | ----------------- | ------------------- |
| 1 | `POST /ordens-servico` | `execucao.diagnosticar` | `execucao.diagnostico-iniciado` | `recebida` → `em_diagnostico` |
| 2 | mecânico lança serviços, peças e insumos na OS (HTTP no OS Service) e conclui o diagnóstico na Execução (HTTP) | — | `execucao.diagnostico-concluido` | `aguardando_aprovacao` (itens travados) |
| 3 | `execucao.diagnostico-concluido` | `billing.gerar-orcamento` (itens da OS) | `billing.orcamento-gerado` | `aguardando_aprovacao` (inicia o prazo de aprovação) |
| 4 | `billing.orcamento-aprovado` (cliente, por e-mail) | `billing.cobrar` | `billing.cobranca-criada` | `aguardando_pagamento` (novo; inicia o prazo de pagamento) |
| 5 | `billing.pagamento-confirmado` (webhook do MP) | `execucao.executar` (peças e insumos da OS) | `execucao.pecas-reservadas` | `em_execucao` |
| 6 | `execucao.reparo-iniciado` (mecânico) | — | — | `em_execucao` (**pivô**: daqui em diante, sem compensação) |
| 7 | `execucao.finalizada` (mecânico) | — | — | `finalizada`; saga `CONCLUIDA` |

A entrega do veículo (`finalizada` → `entregue`) continua sendo HTTP no OS Service, fora da saga.

```mermaid
sequenceDiagram
  autonumber
  participant OS as OS Service (orquestrador)
  participant EX as Execução
  participant B as Billing
  participant MP as Mercado Pago
  OS->>EX: execucao.diagnosticar
  EX-->>OS: execucao.diagnostico-iniciado
  Note over OS,EX: mecânico lança os itens na OS e conclui o diagnóstico na Execução (HTTP)
  EX-->>OS: execucao.diagnostico-concluido
  OS->>B: billing.gerar-orcamento
  B-->>OS: billing.orcamento-gerado
  Note over B: cliente aprova pelo link do e-mail (HTTP)
  B-->>OS: billing.orcamento-aprovado
  OS->>B: billing.cobrar
  B->>MP: cria a preferência
  B-->>OS: billing.cobranca-criada
  MP->>B: webhook (pago)
  B-->>OS: billing.pagamento-confirmado
  OS->>EX: execucao.executar
  EX-->>OS: execucao.pecas-reservadas
  Note over EX: mecânico inicia o reparo (HTTP) — pivô
  EX-->>OS: execucao.reparo-iniciado
  EX-->>OS: execucao.finalizada
```

### 5.2 Estados

- **OS:** `recebida`, `em_diagnostico`, `aguardando_aprovacao`, `aguardando_pagamento` (novo), `em_execucao`, `finalizada`, `entregue`, `rejeitada`, `cancelada` (novo).
- **Saga:** `EM_ANDAMENTO`, `COMPENSANDO`, `CONCLUIDA`, `COMPENSADA`, `TRAVADA`.
- O orquestrador grava o novo estado e o próximo comando (na outbox) na **mesma transação**.

## 6. Comandos e respostas

### 6.1 Billing

Adota a proposta do Billing (`docs/contrato-mensagens.md`, `src/contracts/mensagens.ts`) como está, com os ajustes da seção 12.

| Comando | Payload | Respostas |
| ------- | ------- | --------- |
| `billing.gerar-orcamento` | `{ osId, cliente: { nome, email }, itens: [{ tipo: 'SERVICO' \| 'PECA', referenciaId, descricao, quantidade, precoUnitarioCentavos }] }` | `billing.orcamento-gerado`, `billing.orcamento-falhou` |
| `billing.cobrar` | `{ osId, orcamentoId }` | `billing.cobranca-criada`, `billing.cobranca-falhou` |
| `billing.cancelar-orcamento` (compensação) | `{ osId, motivo? }` | `billing.orcamento-cancelado` |
| `billing.estornar-pagamento` (compensação) | `{ osId, motivo? }` | `billing.pagamento-estornado`, `billing.estorno-falhou` |

| Resposta | Payload | Origem |
| -------- | ------- | ------ |
| `billing.orcamento-gerado` | `{ orcamentoId, osId, valorTotalCentavos, itens }` | comando |
| `billing.orcamento-aprovado` | `{ orcamentoId, osId, valorTotalCentavos }` | HTTP (cliente) |
| `billing.orcamento-recusado` | `{ orcamentoId, osId, motivo? }` | HTTP (cliente) |
| `billing.orcamento-cancelado` | `{ orcamentoId: string \| null, osId }` | comando |
| `billing.orcamento-falhou` | `{ osId: string \| null, motivo }` | comando |
| `billing.cobranca-criada` | `{ pagamentoId, osId, orcamentoId, valorCentavos, linkPagamento }` | comando |
| `billing.cobranca-falhou` | `{ osId: string \| null, orcamentoId: string \| null, motivo }` | comando |
| `billing.pagamento-confirmado` | `{ pagamentoId, osId, orcamentoId, valorCentavos, mercadoPagoPaymentId }` | webhook |
| `billing.pagamento-recusado` | `{ pagamentoId, osId, orcamentoId, motivo }` | webhook |
| `billing.pagamento-estornado` | `{ pagamentoId: string \| null, osId, valorEstornadoCentavos, mercadoPagoRefundId: string \| null }` | comando |
| `billing.estorno-falhou` | `{ osId: string \| null, motivo }` | comando (só payload inválido) |

O orquestrador monta `itens` a partir dos itens da OS: `SERVICE` vira `tipo: 'SERVICO'`; `PART` e `SUPPLY` (insumo) viram `tipo: 'PECA'` [a confirmar]; `referenciaId` é o ID de catálogo do monolito em `string`; `precoUnitarioCentavos` vem de `Money.cents`. O e-mail do cliente vem do monolito (ver 12, M1).

### 6.2 Execução

Parte do que já existe na branch `feat/registro-diagnostico` da Execução. As diferenças estão na seção 12.

| Comando | Payload | Respostas |
| ------- | ------- | --------- |
| `execucao.diagnosticar` | `{ osId, mecanicoId, veiculo: { placa, marca, modelo } }` | `execucao.diagnostico-iniciado`, `execucao.diagnostico-falhou` |
| `execucao.executar` | `{ osId, mecanicoId, pecas: [{ pecaId, quantidade }] }` | `execucao.pecas-reservadas`, `execucao.reserva-falhou` |
| `execucao.liberar-pecas` (compensação) | `{ osId, pecas: [{ pecaId, quantidade }] }` | `execucao.pecas-liberadas` |
| `execucao.cancelar-diagnostico` (compensação) | `{ osId, motivo? }` | `execucao.diagnostico-cancelado` |

| Resposta | Payload | Origem |
| -------- | ------- | ------ |
| `execucao.diagnostico-iniciado` | `{ osId, diagnosticoId }` | comando |
| `execucao.diagnostico-concluido` | `{ osId, diagnosticoId }` | HTTP (mecânico) |
| `execucao.diagnostico-falhou` | `{ osId: string \| null, motivo }` | comando (payload inválido) |
| `execucao.diagnostico-cancelado` | `{ osId, diagnosticoId: string \| null }` | comando |
| `execucao.pecas-reservadas` | `{ osId, execucaoId }` | comando |
| `execucao.reserva-falhou` | `{ osId, pecasFaltantes: [{ pecaId, solicitada, disponivel }] }` | comando |
| `execucao.pecas-liberadas` | `{ osId, execucaoId: string \| null }` | comando |
| `execucao.reparo-iniciado` | `{ osId, execucaoId, mecanicoId }` | HTTP (mecânico) |
| `execucao.finalizada` | `{ osId, execucaoId }` | HTTP (mecânico) |

- `pecas` em `executar` e `liberar-pecas` inclui peças e insumos da OS; `pecaId` é o ID de catálogo do monolito em `string`. Serviços não entram, porque não têm estoque.
- Reserva é tudo ou nada: se falta qualquer peça, a Execução desfaz as reservas parciais antes de responder `reserva-falhou` (já é o que o código faz).
- `liberar-pecas` e `cancelar-diagnostico` sem nada a desfazer respondem sucesso com o ID `null`.

## 7. Compensações e falhas

| Gatilho | Compensações, na ordem | Status final da OS | Saga |
| ------- | ---------------------- | ------------------ | ---- |
| Cliente recusa o orçamento (`orcamento-recusado`) | Nenhuma (o Billing já registrou a recusa) | `rejeitada` | `COMPENSADA` |
| Prazo de aprovação vence | `billing.cancelar-orcamento` | `rejeitada` | `COMPENSADA` |
| Prazo de pagamento vence | `billing.cancelar-orcamento` (o Billing invalida a cobrança pendente; ver 12, B2) | `cancelada` | `COMPENSADA` |
| Falta peça (`reserva-falhou`) | `billing.estornar-pagamento` → `billing.cancelar-orcamento` | `cancelada` | `COMPENSADA` |
| Oficina cancela antes do reparo (`POST /ordens-servico/:id/cancelar`) | Na ordem inversa do que existir: `execucao.liberar-pecas` → `billing.estornar-pagamento` → `billing.cancelar-orcamento` → `execucao.cancelar-diagnostico` | `cancelada` | `COMPENSADA` |
| Oficina tenta cancelar depois do pivô | Nenhuma; HTTP 409 `SAGA_APOS_PIVO` | inalterado | inalterado |
| Comando respondido com `*-falhou` (payload inválido ou regra violada) | As compensações dos passos já concluídos, em ordem inversa [a confirmar] | `cancelada` | `COMPENSADA` |
| Estorno vai para a DLQ depois das retentativas | Nenhuma; alerta no New Relic | inalterado | `TRAVADA` |

Regras:

- **Pagamento recusado pelo Mercado Pago não encerra a saga.** O cliente tenta de novo no mesmo link até o prazo de pagamento; o orquestrador só registra a tentativa no histórico.
- **Uma compensação por vez**, esperando a resposta antes de enviar a próxima. Toda compensação é idempotente e trata "nada a desfazer" como sucesso.
- **Depois do pivô, só retentativa.** `execucao.finalizada` que não chega não dispara compensação.
- **Pagamento confirmado depois do cancelamento:** o próprio Billing estorna (aprovação tardia sobre pagamento `CANCELADO`), sem passar pelo orquestrador. O orquestrador ignora `pagamento-confirmado` de saga já compensada.
- **Resposta que não corresponde ao passo atual** (duplicada, atrasada, de saga encerrada) é ignorada e registrada em `saga_transicao` com o motivo, sem mudar o estado.
- **Corrida entre aprovação e prazo:** o Billing resolve com transição condicional no banco. Se o cancelamento ganhar, a aprovação do cliente recebe 409; se a aprovação ganhar, `cancelar-orcamento` cancela o orçamento aprovado e a saga segue compensando.

## 8. Garantias de entrega

- **Pelo menos uma vez.** Toda mensagem pode chegar duplicada ou fora de ordem.
- **Outbox na saída:** quem publica grava a mensagem na outbox na mesma transação da mudança de domínio; o relay do template publica depois.
- **Idempotência na entrada:** o `MessageDispatcher` do template ignora `messageId` já processado. Como a marcação acontece depois do handler (não na mesma transação), todo handler também precisa ser idempotente pelo domínio (por `osId` e estado), como o Billing já faz.
- **Erro de validação não vai para a DLQ:** o participante responde `*-falhou` e consome a mensagem.
- **Erro de infraestrutura vai para a DLQ:** o handler lança, o SQS reentrega até o `maxReceiveCount` e o redrive manda para a DLQ. Mensagem na DLQ gera alerta (KAN-91).
- **Tipo desconhecido é descartado com warn** pelo dispatcher do template. Por isso um nome errado some em silêncio: cada serviço deve ter um teste que confere os tipos que publica e consome contra este documento.

## 9. Prazos

| Variável (OS Service) | Sugestão | Para o vídeo |
| --------------------- | -------- | ------------ |
| `SAGA_PRAZO_APROVACAO_MIN` | 2880 (48 h) [a confirmar] | 2 |
| `SAGA_PRAZO_PAGAMENTO_MIN` | 1440 (24 h) [a confirmar] | 2 |
| `SAGA_VERIFICACAO_PRAZOS_SEG` | 60 | 15 |

O prazo de aprovação precisa ser menor que a validade do token do e-mail do Billing (7 dias), para o link nunca expirar antes da saga.

## 10. Observabilidade

- `sagaId` e `correlationId` em todo log dos três serviços (o `saga-context` do template já faz isso dentro do handler).
- Contexto do trace (`traceparent`) propagado nos atributos da mensagem SQS, para um trace único atravessar os três serviços (KAN-91).
- Métricas para o dashboard: sagas por status, compensações por gatilho, tamanho das filas e das DLQs, tempo por passo.

## 11. Rotas no API Gateway

Um ALB com roteamento por caminho atrás do API Gateway (KAN-90). Com o monolito no ar, os cadastros e o catálogo continuam nele:

| Destino | Prefixos |
| ------- | -------- |
| Monolito (`app-oficina`) | `/auth/login`, `/usuarios`, `/clientes`, `/veiculos`, `/servicos`, `/pecas`, `/insumos` |
| OS Service | `/ordens-servico` e a consulta pública |
| Billing | `/orcamentos` (inclui `/orcamentos/aprovacao/*`, o link do e-mail), `/pagamentos` |
| Execução | `/execucao` |
| Público, sem authorizer | `POST /pagamentos/webhook` (Mercado Pago; a assinatura é validada no Billing) e `OPTIONS /{proxy+}` |

Hoje o Billing expõe `/aprovacao/*` e `POST /webhooks/mercado-pago`. Ver 12, B1.

## 12. O que muda no código que já existe

### Billing (papel B)

- **B1.** Rotas: alinhar `/aprovacao/*` → `/orcamentos/aprovacao/*` e `/webhooks/mercado-pago` → `/pagamentos/webhook`, ou mudar a tabela da seção 11 e o KAN-90. Tanto faz qual lado muda, desde que seja um só.
- **B2.** `billing.cancelar-orcamento` sobre orçamento `APROVADO` com pagamento `PENDENTE` também passa o pagamento para `CANCELADO` (hoje só o `estornar-pagamento` faz isso). Sem isso, no prazo de pagamento vencido a cobrança continua pagável. Alternativa: o orquestrador manda `estornar-pagamento` antes de `cancelar-orcamento` também nesse caso.
- **B3.** Definir quem entrega o `linkPagamento` ao cliente: e-mail do Billing (sugestão, já que ele tem o e-mail do cliente) ou consulta pública do OS Service. [a confirmar]
- O resto da proposta do Billing vira o contrato sem mudança, e o aviso de "PROPOSTA" em `contrato-mensagens.md` e `mensagens.ts` pode apontar para este documento.

### Execução (papel C)

- **E1.** Nomes: `diagnostico.concluido` → `execucao.diagnostico-concluido`; `execucao.falhaPecas` → `execucao.reserva-falhou`; `execucao.liberarPecas` → `execucao.liberar-pecas`; `execucao.pecasLiberadas` → `execucao.pecas-liberadas`.
- **E2.** Diagnóstico: hoje `execucao.diagnosticar` recebe serviços e peças e conclui na hora. Pelo contrato, ele abre o diagnóstico em `EM_DIAGNOSTICO` e responde `diagnostico-iniciado`; o mecânico conclui por HTTP (os status `EM_DIAGNOSTICO` e `DIAGNOSTICO_CONCLUIDO` já existem), e só então sai `diagnostico-concluido`. Serviços e peças passam a ser lançados na OS.
- **E3.** Execução: hoje `execucao.executar` reserva e passa direto de `AGUARDANDO` a `CONCLUIDA`, respondendo `execucao.finalizada`, sem pivô. Pelo contrato, ele responde `pecas-reservadas`; `reparo-iniciado` e `finalizada` saem quando o mecânico muda o status pelo `PATCH /execucao/:osId/:execucaoId/status`, que já existe.
- **E4.** Faltam `execucao.cancelar-diagnostico`, `diagnostico-iniciado` e as respostas `*-falhou` para payload inválido.
- O payload de `executar` e `liberar-pecas` (`osId`, `mecanicoId`, `pecas`) já está como o código faz.

### OS Service (papel A)

- O OS Service está pronto na branch `develop` do repositório do Guilherme, com coreografia e RabbitMQ. O que muda para seguir este contrato está em [`18-fase4-mudancas-os-service.md`](./18-fase4-mudancas-os-service.md): comandos em vez de eventos, adapter SQS, centavos, status `aguardando_pagamento` e cancelamento bloqueado depois do pivô.

### Monolito (`app-oficina`)

- **M1.** A API de clientes não devolve o e-mail, e o Billing precisa dele para mandar o orçamento. Sugestão: o monolito passa a devolver `email` em `GET /clientes/:id`, e o OS Service o copia ao abrir a OS. [a confirmar]

### Plataforma (papel D)

- KAN-88 cria as filas da seção 3, com DLQ e `maxReceiveCount`, e decide se a fila de comandos do OS Service é necessária.
- KAN-89 (decidido em 14/12): o Postgres do Billing é um banco separado, com usuário e segredo próprios, na instância RDS que já existe. Justificativa para o PDF: o enunciado pede banco próprio por serviço e que nenhum serviço acesse o banco de outro; o Billing tem banco lógico, credenciais e migrations só dele, e o usuário do OS Service não tem permissão nesse banco. A instância compartilhada é uma decisão de custo, como a RDS sem Multi-AZ da RFC-002; em produção cada serviço teria a sua.

## 13. Pendências de decisão (para o PR)

1. SQS Standard ou FIFO (seção 3; ADR-004 assume Standard).
2. Fila de comandos do OS Service: criar ou não.
3. Pivô: confirmar que é `reparo-iniciado` e não `pecas-reservadas`.
4. Resposta `*-falhou` compensa a saga ou trava para intervenção.
5. Quem manda o link de pagamento ao cliente (B3).
6. Lado que muda nas rotas (B1).
7. Valores dos prazos (seção 9).
8. Insumo vira `PECA` no orçamento ou o Billing ganha um tipo `INSUMO`.
9. E-mail do cliente vindo do monolito (M1).
10. Onde fica o OS Service: no repositório do Guilherme ou na organização do grupo (`soat-architecture` e o ruleset do KAN-85 precisam chegar nele).
