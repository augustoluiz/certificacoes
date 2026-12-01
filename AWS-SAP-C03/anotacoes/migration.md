---
titulo: Migration
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS Transform
  - AWS Transform MGN (antigo AWS Application Migration Service)
  - AWS DMS
  - AWS SCT
  - AWS DataSync
  - AWS Snow Family
  - AWS Data Transfer Terminal
criado-em: 2026-12-01
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, migration, modernization, 7rs, rehost, replatform, refactor, mgn, aws-transform, dms, sct, mainframe, strangler-fig]
---

# Migration

> **Escopo:** migração e modernização de cargas para a AWS:
>
> - estratégias de migração (os 7 Rs);
> - descoberta, avaliação do portfólio e planejamento de ondas;
> - rehost com o AWS Transform MGN;
> - migração de bancos e de dados (DMS, SCT, DataSync, Snow, Data Transfer Terminal);
> - replatform e refactor (strangler fig, decomposição em microsserviços);
> - modernização de legado e mainframe com o AWS Transform.
>
> **Por que cai na prova:** <!-- TODO: contextualizar. Tasks do guia: 4.1 (estratégias de migração), 1.3.3 (modernizar legado com integração). -->

## Índice

- **Planejamento:** [Estratégias de migração](#estratégias-de-migração) · [Descoberta e planejamento](#descoberta-e-planejamento)
- **Execução:** [Rehost com o AWS Transform MGN](#rehost-com-o-aws-transform-mgn) · [Migração de bancos de dados](#migração-de-bancos-de-dados) · [Migração de dados em volume](#migração-de-dados-em-volume)
- **Modernização:** [Replatform e refactor](#replatform-e-refactor) · [AWS Transform e legado](#aws-transform-e-modernização-de-legado)
- **Ver também:** [AWS DataSync](storage.md#aws-datasync) · [AWS Transfer Family](storage.md#aws-transfer-family) · [Amazon MQ](service-communication.md#amazon-mq) · [Padrões de integração](service-communication.md#padrões-de-integração) · [AWS Direct Connect](vpc.md#aws-direct-connect) · [Disaster Recovery](disaster-recovery.md)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Estratégias de migração

### Contexto: por que migrar e por onde começar

<!-- TODO -->

[↑ Índice](#índice)

### Os 7 Rs

<!-- TODO: retire, retain, rehost, relocate, repurchase, replatform, refactor -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Descoberta e planejamento

### Contexto: conhecer o que existe antes de mover

<!-- TODO -->

[↑ Índice](#índice)

### Descoberta e mapa de dependências

<!-- TODO -->

[↑ Índice](#índice)

### Avaliação do portfólio e ondas de migração

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Rehost com o AWS Transform MGN

### Contexto: lift-and-shift com parada mínima

<!-- TODO -->

[↑ Índice](#índice)

### Como funciona a replicação

<!-- TODO -->

[↑ Índice](#índice)

### Testes e cutover

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Migração de bancos de dados

### Contexto: migrar dados que não podem parar

<!-- TODO -->

[↑ Índice](#índice)

### AWS DMS: full load e CDC

<!-- TODO -->

[↑ Índice](#índice)

### AWS SCT e migrações heterogêneas

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Migração de dados em volume

### Contexto: quando a rede não dá conta

<!-- TODO -->

[↑ Índice](#índice)

### Online × offline

<!-- TODO: DataSync, Transfer Family, Snowball, Data Transfer Terminal, cálculo de tempo de transferência -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Replatform e refactor

### Contexto: migrar e modernizar

<!-- TODO -->

[↑ Índice](#índice)

### Replatform para serviços gerenciados

<!-- TODO: RDS, Aurora, ECS, Lambda -->

[↑ Índice](#índice)

### Refactor incremental: strangler fig

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Transform e modernização de legado

### Contexto: o legado que ninguém quer tocar

<!-- TODO -->

[↑ Índice](#índice)

### O que é o AWS Transform

<!-- TODO: mainframe, .NET, VMware -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Revisão: qual serviço usar

### Por necessidade

| Necessidade | Serviço |
|---|---|
| <!-- TODO --> | |

[↑ Índice](#índice)

### Por cenário

| Pergunta do cenário | Solução |
|---|---|
| <!-- TODO --> | |

[↑ Índice](#índice)
