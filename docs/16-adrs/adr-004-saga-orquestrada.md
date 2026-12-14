# ADR-004 · Saga orquestrada para o ciclo da OS

> [← Voltar aos ADRs](./README.md)

## Status

Proposto, 2026-12-12. Rascunho para revisão dos donos de A (OS Service), B (Billing) e C (Execução), conforme o KAN-84. Trechos marcados com **[a confirmar]** são suposições deste rascunho, não decisões do grupo.

## Contexto

Na Fase 4 a oficina deixa de ser uma API única e passa a ser três microsserviços, cada um com repositório, pipeline e banco próprios (épico KAN-83):

| Serviço | Banco | Responsável pelo papel |
| ------- | ----- | ---------------------- |
| OS Service (`app-oficina`) | Postgres (RDS) | A |
| Billing (orçamento e pagamento, Mercado Pago) | Postgres | B |
| Execução (diagnóstico, fila, peças) | DynamoDB | C |

O ciclo de uma OS atravessa os três: abrir a OS, diagnosticar, orçar, o cliente aprovar, pagar, reservar peças e executar o reparo. Antes, esse ciclo era uma sequência de transições dentro de um único banco (`status-os.vo.ts`: `recebida → em_diagnostico → aguardando_aprovacao → em_execucao → finalizada → entregue`). Com um banco por serviço (regra do épico: nenhum serviço acessa o banco de outro), não há mais transação que cubra o ciclo inteiro.

Forças em jogo:

- **O enunciado exige saga com compensação, justificada no README e no PDF.** A escolha entre orquestração e coreografia precisa estar escrita e defensável.
- **Há passos que dependem de gente e de terceiros:** o cliente aprova por e-mail, paga no Mercado Pago, o mecânico registra o diagnóstico. Um passo pode levar horas, ou nunca acontecer, e a saga precisa de prazo.
- **Há um efeito irreversível fora do nosso controle:** o pagamento no Mercado Pago. Desfazer exige um estorno explícito, que pode falhar.
- **A mensageria já está decidida e implementada pela metade:** SQS, uma fila de comandos por serviço, uma fila de respostas para o orquestrador e DLQ (épico); o `service-template` já entrega envelope, outbox, idempotência por `messageId` e o adapter SQS/em memória (KAN-86). Billing (PRs #2 a #5) e Execução (branch `feat/registro-diagnostico`) já publicam em `orchestrator.replies`.
- **Parte do grupo não tem experiência com AWS.** Quanto menos lógica de coordenação cada participante carregar, menor o risco de integração.
- **O vídeo precisa mostrar a saga e a compensação com estorno** e o rastreio no New Relic (KAN-91, KAN-94). Ter um lugar só onde o estado da saga é visível ajuda muito a demonstrar.

Já existe um OS Service com saga coreografada e RabbitMQ, na branch `develop` do repositório do Guilherme (PRs de 01 a 04/12). Em 12/12 a escolha foi manter a orquestração com SQS, adaptando esse código em vez de descartá-lo. Em 14/12 o contrato foi revisado para aproveitar o máximo do que os três serviços já fazem: itens da OS e catálogo como o OS Service já trata (com o monolito), estoque com a Execução. O que muda nele está em [`docs/18-fase4-mudancas-os-service.md`](../18-fase4-mudancas-os-service.md).

## Decisão

1. **A saga é orquestrada.** Um orquestrador decide o próximo passo, manda comandos e recebe as respostas. Os participantes (Billing, Execução) não conhecem uns aos outros: recebem um comando, fazem o trabalho local e respondem.
2. **O orquestrador mora no OS Service**, no mesmo processo e no mesmo Postgres da OS. A OS é a dona do ciclo, e gravar o estado da saga junto com o status da OS mantém os dois coerentes numa só transação local.
3. **Estado da saga persistido** numa tabela `saga` (passo atual, status `EM_ANDAMENTO | COMPENSANDO | CONCLUIDA | COMPENSADA | TRAVADA`) e numa `saga_transicao` com cada mudança e o motivo (KAN-96, KAN-97).
4. **Comunicação só assíncrona entre serviços, por SQS Standard** [a confirmar: FIFO não foi discutido; este ADR assume Standard]. Fila de comandos por participante, uma fila de respostas `orchestrator.replies`, uma DLQ por fila. Nada de chamada HTTP síncrona entre serviços.
5. **Entrega pelo menos uma vez, e todos toleram duplicata e atraso:** outbox transacional na saída, deduplicação por `messageId` na entrada, e o orquestrador ignora resposta que não corresponde ao passo atual.
6. **O pivô é o início do reparo.** Até a reserva de peças, todo passo tem compensação. Depois que a Execução confirma que o reparo começou, a saga só anda para frente (retentativa, nunca compensação), e o cancelamento pela oficina responde 409 `SAGA_APOS_PIVO`.
7. **Compensação em ordem inversa, uma por vez**, esperando a resposta de cada uma antes da próxima. Toda compensação é idempotente e trata "não há o que desfazer" como sucesso.
8. **Prazos controlados pelo orquestrador** (aprovação e pagamento), por um job que varre sagas vencidas (`SAGA_PRAZO_APROVACAO_MIN`, `SAGA_PRAZO_PAGAMENTO_MIN`, `SAGA_VERIFICACAO_PRAZOS_SEG`).
9. **Falha que não se resolve sozinha para a saga em `TRAVADA`** e gera alerta no New Relic, em vez de tentar para sempre ou descartar.
10. **Fronteiras de dados aproveitam o código existente:** o monolito (`app-oficina`) continua dono de cadastros, login e catálogo; o OS Service é dono da OS e dos itens lançados pelo mecânico; a Execução é dona do estoque, das reservas, do andamento do diagnóstico e da fila; o Billing, do orçamento e do pagamento. O mensageiro (SQS) é trocado só no adapter, porque os três serviços usam a mesma porta de mensageria do `service-template`.

Os passos, os nomes das mensagens, os payloads e as regras de cada falha estão no contrato [`docs/17-fase4-contrato-mensagens.md`](../17-fase4-contrato-mensagens.md), que é parte desta decisão.

## Opções consideradas

### Opção A: saga orquestrada, orquestrador no OS Service (escolhida)

| Dimensão | Avaliação |
| -------- | --------- |
| Complexidade | Média, concentrada no OS Service (máquina de estados, outbox, job de prazos) |
| Custo | Nenhum serviço extra; uma fila de respostas a mais |
| Escalabilidade | Suficiente: o gargalo é o Postgres do OS Service, que já é o dono da OS |
| Familiaridade do grupo | Alta para quem faz Billing e Execução (só handlers); exige mais de quem faz o papel A |

**Prós**
- O fluxo inteiro e suas compensações estão num lugar só, lidos como uma máquina de estados. Fácil de explicar no vídeo e no PDF.
- Participantes simples: comando entra, trabalho local, resposta sai. Combina com o template e com quem não conhece AWS.
- Consultar "onde está a saga desta OS" é um `SELECT` (endpoint de consulta do KAN-96).
- Sem dependência cíclica entre serviços: Billing e Execução não se conhecem.

**Contras**
- O OS Service vira peça central: se cair, a saga para (as mensagens esperam na fila; nada se perde).
- O orquestrador conhece o contrato de todos; mudar um passo mexe no OS Service.
- A carga de trabalho do papel A é a maior do grupo.

### Opção B: saga coreografada (eventos de domínio, sem coordenador)

| Dimensão | Avaliação |
| -------- | --------- |
| Complexidade | Baixa por serviço, alta no sistema (o fluxo só existe somando as assinaturas de todos) |
| Custo | Precisaria de pub/sub (SNS → SQS ou EventBridge) além das filas |
| Escalabilidade | Boa, sem ponto central |
| Familiaridade do grupo | Baixa: cada um precisa entender o fluxo inteiro para saber o que publicar e assinar |

**Prós**
- Sem ponto central; cada serviço reage a eventos e evolui sozinho.
- Natural para fluxos curtos e lineares.

**Contras**
- Compensação espalhada: para o caso "falta peça", Billing precisa saber que deve estornar e depois cancelar, e alguém precisa garantir a ordem.
- Prazos (aprovação, pagamento) não têm dono óbvio.
- Difícil responder "em que passo está esta OS" sem montar uma visão a partir de eventos de três serviços.
- Risco de ciclos de eventos; mais difícil de testar com BDD de ponta a ponta (KAN-98).
- Contradiz o que já foi construído: Billing e Execução respondem para `orchestrator.replies`.

Essa opção chegou a ser implementada no OS Service (coreografia com RabbitMQ). Ela foi deixada de lado porque Billing e Execução já respondem a um orquestrador por SQS, e trocar exigiria refazer a mensageria dos dois e a infra do KAN-88.

### Opção C: orquestrador como serviço próprio (ou AWS Step Functions)

| Dimensão | Avaliação |
| -------- | --------- |
| Complexidade | Alta: quarto serviço, ou definição de máquina de estados em ASL e integração com SQS |
| Custo | Mais um deploy, banco e pipeline, ou cobrança por transição no Step Functions |
| Escalabilidade | Boa |
| Familiaridade do grupo | Baixa |

**Prós**
- Separa coordenação de domínio; o Step Functions dá prazos, retentativas e visualização prontos.

**Contras**
- O enunciado pede três microsserviços; um quarto aumenta o escopo sem ganhar nota.
- O status da OS e o estado da saga ficariam em lugares diferentes, sem transação local que os mantenha coerentes.
- Step Functions tira a lógica central do código NestJS, que é o que os testes de 80% de cobertura e o BDD exercitam.

## Análise de trade-offs

- **Visibilidade e controle contra acoplamento.** A orquestração centraliza conhecimento do fluxo no OS Service. Aceitamos esse acoplamento porque o fluxo tem regras de negócio que não pertencem a nenhum participante (prazos, ordem das compensações, pivô) e porque o grupo precisa demonstrar e explicar a saga.
- **Ponto central contra perda de mensagem.** Com outbox e SQS, a queda do OS Service atrasa a saga, mas não perde passo: os comandos ficam na outbox e as respostas na fila até ele voltar. Para um projeto acadêmico com 2 réplicas no EKS, atraso é aceitável.
- **SQS Standard contra FIFO.** Standard entrega fora de ordem e às vezes duplicado; FIFO garantiria ordem por `sagaId` (`MessageGroupId`). Como o orquestrador só tem um comando em voo por saga e valida cada resposta contra o passo atual, a ordem não muda o resultado, e Standard evita o limite de vazão e a deduplicação de 5 minutos do FIFO [a confirmar com o KAN-88].
- **Pivô no início do reparo.** Antes dele, tudo é desfazível (orçamento, cobrança, reserva). Depois que o mecânico começa, desmontar o carro não é uma compensação que o sistema consiga fazer, então só resta seguir.

## Consequências

### Positivas

- O caminho de uma OS fica num lugar só (tabela `saga` + `saga_transicao`), consultável por endpoint, o que resolve o vídeo e a explicação no PDF.
- Billing e Execução continuam participantes simples, como o template prevê. O que já está implementado continua válido, com os ajustes de nome e formato da seção 12 do contrato.
- Duplicata, atraso e reprocessamento são tratados por regra geral (outbox, `messageId`, passo atual), não caso a caso.
- O estorno no Mercado Pago tem caminho explícito, idempotente e com destino definido quando falha (DLQ + `TRAVADA` + alerta).

### Negativas

- O OS Service concentra a lógica mais difícil da fase (KAN-96, KAN-97, KAN-98). Se atrasar, a integração inteira atrasa.
- Consistência eventual: durante a saga, a OS pode mostrar `aguardando_pagamento` enquanto o Billing já recebeu o webhook. As telas e o Swagger precisam deixar isso claro.
- Mudar um passo do fluxo exige mudar o contrato, o orquestrador e o participante, com versão de mensagem.
- O monolito continua no ar como quarto componente (cadastros, login e catálogo). O enunciado pede no mínimo três microsserviços, então é permitido, mas o PDF precisa explicar por que ele ficou.
- `TRAVADA` precisa de intervenção humana (reprocessar a DLQ ou estornar pelo painel do Mercado Pago). Não há automação para isso nesta fase.

### O que revisitar

- Se o OS Service ficar grande demais, extrair o orquestrador para um módulo isolado dentro do mesmo repositório (não para outro serviço).
- Se algum fluxo novo precisar de vários consumidores para o mesmo fato (por exemplo, notificar o cliente por WhatsApp), adicionar eventos de domínio por SNS ao lado dos comandos, sem trocar a orquestração.

## Itens de ação

1. [ ] Donos de A, B e C revisam este ADR e o contrato, e fecham as pendências da seção 13 do contrato.
2. [ ] Merge do ADR e do contrato no `app-oficina` (`docs/16-adrs/adr-004-saga-orquestrada.md` e `docs/17-fase4-contrato-mensagens.md`), com aprovação dos três (critério de pronto do KAN-84).
3. [ ] Billing e Execução alinham nomes e formatos à seção 12 do contrato.
4. [ ] KAN-88 cria as filas com os nomes da seção 3 e define o `maxReceiveCount`.
5. [ ] KAN-96 e KAN-97 implementam a máquina de estados e as compensações a partir das seções 5 e 7.
6. [ ] Copiar a justificativa (Contexto + Opções + Trade-offs) para o README do OS Service e para o PDF (KAN-93, KAN-99).

## Referências

- Jira: épico KAN-83 (decisões da fase), KAN-84 (esta tarefa), KAN-86 (template), KAN-88 (filas), KAN-96 e KAN-97 (orquestrador e compensações), KAN-100 a KAN-102 (Billing), KAN-104 e KAN-105 (Execução).
- `service-template/src/messaging/` (envelope, dispatcher, outbox, idempotência).
- `billing/docs/contrato-mensagens.md` e `src/contracts/mensagens.ts` (proposta do Billing, branch `docs/qualidade-billing`).
- `execucao/src/diagnostico/` e `src/execucao/` (branch `feat/registro-diagnostico`).
- `app-oficina/src/modules/ordem-servico/domain/value-objects/status-os.vo.ts` (fluxo de status da Fase 3).
