---
titulo: Disaster Recovery
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS Elastic Disaster Recovery
  - AWS Backup
  - AWS Resilience Hub
  - Amazon Application Recovery Controller
  - AWS Fault Injection Service
  - Amazon Route 53
  - AWS Global Accelerator
criado-em: 2026-12-01
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, disaster-recovery, resilience, business-continuity, rto, rpo, backup, drs, resilience-hub, arc, fis, chaos-engineering, ransomware]
---

# Disaster Recovery

> **Escopo:** continuidade de negócio e resiliência na AWS:
>
> - RTO, RPO e as estratégias de DR (backup/restore, pilot light, warm standby, active-active);
> - replicação contínua com o Elastic Disaster Recovery;
> - backup centralizado entre contas com o AWS Backup;
> - proteção contra ransomware e exclusão acidental;
> - failover multi-Region (Route 53, Global Accelerator, Application Recovery Controller);
> - avaliação e testes de resiliência (Resilience Hub, FIS e chaos engineering).
>
> **Por que cai na prova:** <!-- TODO: contextualizar. Tasks do guia: 4.2 (arquiteturas de DR), 4.3 (continuidade e resiliência), 3.4.4 (backup com custo otimizado). -->

## Índice

- **Fundamentos:** [Fundamentos de DR](#fundamentos-de-dr) · [Estratégias de DR](#estratégias-de-dr)
- **Serviços:** [AWS Elastic Disaster Recovery](#aws-elastic-disaster-recovery) · [AWS Backup](#aws-backup) · [Failover multi-Region](#failover-multi-region)
- **Proteção e testes:** [Proteção contra ransomware](#proteção-contra-ransomware) · [AWS Resilience Hub](#aws-resilience-hub) · [AWS Fault Injection Service](#aws-fault-injection-service)
- **Containers:** [DR com containers](#dr-com-containers)
- **Ver também:** [Amazon Route 53](compute-and-load-balancing.md#amazon-route-53) · [AWS Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator) · [Amazon Aurora](databases.md#amazon-aurora) · [Amazon DynamoDB](databases.md#amazon-dynamodb) · [Amazon S3](storage.md#amazon-simple-storage-service-s3) · [Migration](migration.md)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Fundamentos de DR

### Contexto: o que é um desastre

<!-- TODO -->

[↑ Índice](#índice)

### RTO e RPO

<!-- TODO -->

[↑ Índice](#índice)

### Alta disponibilidade × DR

<!-- TODO -->

[↑ Índice](#índice)

## Estratégias de DR

### Backup and restore

<!-- TODO -->

[↑ Índice](#índice)

### Pilot light

<!-- TODO -->

[↑ Índice](#índice)

### Warm standby

<!-- TODO -->

[↑ Índice](#índice)

### Multi-site active-active

<!-- TODO -->

[↑ Índice](#índice)

### Comparação: RTO, RPO e custo

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Elastic Disaster Recovery

### Contexto: DR de servidores sem segundo data center

<!-- TODO -->

[↑ Índice](#índice)

### Como funciona

<!-- TODO: agente, staging area, recovery, failback -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Backup

### Contexto: backup centralizado

<!-- TODO -->

[↑ Índice](#índice)

### Backup plans, vaults e cópias

<!-- TODO -->

[↑ Índice](#índice)

### Backup policies na organização e cópia cross-account

<!-- TODO -->

[↑ Índice](#índice)

### Retenção com custo otimizado

<!-- TODO: cold storage, Data Lifecycle Manager -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Failover multi-Region

### Contexto: trocar de Region sem depender da Region que falhou

<!-- TODO -->

[↑ Índice](#índice)

### Route 53 health checks e Global Accelerator

<!-- TODO -->

[↑ Índice](#índice)

### Amazon Application Recovery Controller

<!-- TODO: routing controls, readiness checks, zonal shift, Region switch -->

[↑ Índice](#índice)

### Replicação de dados entre Regions

<!-- TODO: Aurora Global Database, DynamoDB global tables, S3 CRR -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Proteção contra ransomware

### Contexto: o backup também é alvo

<!-- TODO -->

[↑ Índice](#índice)

### S3 Object Lock, EBS snapshot lock e Backup Vault Lock

<!-- TODO -->

[↑ Índice](#índice)

### Logically air-gapped vault e isolamento de contas

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Resilience Hub

### Contexto: a aplicação atende ao RTO/RPO prometido?

<!-- TODO -->

[↑ Índice](#índice)

### Avaliação e recomendações

<!-- TODO: políticas de resiliência, runbooks do Systems Manager -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Fault Injection Service

### Contexto: chaos engineering

<!-- TODO -->

[↑ Índice](#índice)

### Experiment templates e stop conditions

<!-- TODO: hipótese de estado estável -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## DR com containers

### Estratégias multi-cluster com EKS e ECS

<!-- TODO -->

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
