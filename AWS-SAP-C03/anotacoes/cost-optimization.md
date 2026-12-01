---
titulo: Cost Optimization
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS Cost Explorer
  - AWS Cost and Usage Report / Data Exports
  - AWS Budgets
  - AWS Cost Anomaly Detection
  - AWS Cost Categories
  - Savings Plans
  - Reserved Instances
  - AWS Compute Optimizer
criado-em: 2026-12-01
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, cost-optimization, finops, pricing, savings-plans, reserved-instances, spot, tagging, chargeback, showback, budgets, cost-anomaly-detection]
---

# Cost Optimization

> **Escopo:** desenho de arquiteturas com custo otimizado na AWS:
>
> - modelos de preço e opções de compra (On-Demand, Savings Plans, RIs, Spot, capacidade provisionada);
> - rightsizing e escala orientada a métricas;
> - custos de rede e de transferência de dados;
> - alocação de custos, chargeback e showback;
> - relatórios, orçamentos e detecção de anomalias;
> - custos de storage, banco de dados e observabilidade.
>
> **Por que cai na prova:** <!-- TODO: contextualizar. Domínio 3 (15%): tasks 3.1 (modelos de preço), 3.2 (rede), 3.3 (alocação e visibilidade), 3.4 (storage e banco). -->

## Índice

- **Fundamentos:** [Fundamentos de custo na AWS](#fundamentos-de-custo-na-aws)
- **Compra e dimensionamento:** [Opções de compra](#opções-de-compra) · [Rightsizing e escala](#rightsizing-e-escala)
- **Visibilidade:** [Tags e alocação de custos](#tags-e-alocação-de-custos) · [Relatórios, orçamentos e anomalias](#relatórios-orçamentos-e-anomalias)
- **Por camada:** [Custos de rede](#custos-de-rede) · [Custos de storage e banco de dados](#custos-de-storage-e-banco-de-dados) · [Custos de observabilidade](#custos-de-observabilidade)
- **Ver também:** [Custos de transferência de dados](vpc.md#custos-de-transferência-de-dados) · [Spot Instances & Spot Fleet](compute-and-load-balancing.md#spot-instances--spot-fleet) · [Amazon S3](storage.md#amazon-simple-storage-service-s3) · [Custo de cargas de IA](ai-ml.md#custo-de-cargas-de-ia)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Fundamentos de custo na AWS

### Contexto: pagar pelo que usa

<!-- TODO -->

[↑ Índice](#índice)

### O que gera custo

<!-- TODO: compute, storage, requisições, transferência de dados -->

[↑ Índice](#índice)

## Opções de compra

### On-Demand, Savings Plans e Reserved Instances

<!-- TODO: Compute SP, EC2 Instance SP, SageMaker SP, Database Savings Plans -->

[↑ Índice](#índice)

### Spot e Fargate Spot

<!-- TODO -->

[↑ Índice](#índice)

### Reserva de capacidade

<!-- TODO: On-Demand Capacity Reservations, Capacity Blocks -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Rightsizing e escala

### AWS Compute Optimizer

<!-- TODO -->

[↑ Índice](#índice)

### Escala orientada a métricas e agendada

<!-- TODO: target tracking, scheduled scaling, Graviton, Step Functions Standard × Express -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Tags e alocação de custos

### Contexto: quem gastou o quê

<!-- TODO -->

[↑ Índice](#índice)

### Estratégia de tags e cost allocation tags

<!-- TODO -->

[↑ Índice](#índice)

### Aplicar tags por política

<!-- TODO: tag policies, SCPs, Config rules -->

[↑ Índice](#índice)

### Chargeback e showback

<!-- TODO: Cost Categories, split cost allocation data, tokens do Bedrock -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Relatórios, orçamentos e anomalias

### Cost Explorer e Cost and Usage Report

<!-- TODO: CUR 2.0, Data Exports, Athena, QuickSight -->

[↑ Índice](#índice)

### AWS Budgets

<!-- TODO: budget actions -->

[↑ Índice](#índice)

### AWS Cost Anomaly Detection

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Custos de rede

### Transferência de dados e conectividade privada

<!-- TODO: resumo com links para vpc.md (NAT gateway, VPC endpoints, inter-AZ, inter-Region, Transit Gateway, PrivateLink) -->

[↑ Índice](#índice)

### Entrega de conteúdo

<!-- TODO: CloudFront, Origin Shield -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Custos de storage e banco de dados

### Storage

<!-- TODO: S3 Intelligent-Tiering, lifecycle, Glacier, EFS lifecycle, EBS gp3 -->

[↑ Índice](#índice)

### Banco de dados

<!-- TODO: capacity modes do DynamoDB, RIs do RDS, Aurora Serverless, Aurora I/O-Optimized, Database Savings Plans -->

[↑ Índice](#índice)

### Backup

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Custos de observabilidade

### Logs, métricas e retenção

<!-- TODO: resumo com links para monitoring.md -->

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
