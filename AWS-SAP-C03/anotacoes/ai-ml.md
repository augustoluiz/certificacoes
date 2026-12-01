---
titulo: AI/ML
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - Amazon Bedrock
  - Amazon Bedrock Knowledge Bases
  - Amazon Bedrock AgentCore
  - Amazon Bedrock Guardrails
  - Amazon Bedrock Evaluations
  - Amazon SageMaker AI
criado-em: 2026-12-01
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, ai, ml, generative-ai, bedrock, rag, agents, agentcore, guardrails, sagemaker, inference, responsible-ai]
---

# AI/ML

> **Escopo:** integração de IA generativa e de machine learning em arquiteturas na AWS:
>
> - modelos de fundação no Amazon Bedrock;
> - RAG com Knowledge Bases e vector stores;
> - agentes com o AgentCore;
> - controles de IA responsável (Guardrails, aprovação humana);
> - inferência de ML com o SageMaker AI;
> - custo, observabilidade e governança de cargas de IA.
>
> **Por que cai na prova:** <!-- TODO: contextualizar. Tasks do guia: 1.2 (integrar IA/ML), 2.3.2 e 2.4.3 (logs e auditoria de IA), 2.5 (IA responsável), 3.1.4 e 3.2.5 (custo de IA), 3.3.4 (tokens no chargeback), 5.2.4 (Bedrock Evaluations), 5.3.5 (monitorar IA). Treinamento, fine-tuning e data science estão fora do escopo. -->

## Índice

- **Fundamentos:** [Fundamentos de IA generativa e ML](#fundamentos-de-ia-generativa-e-ml)
- **IA generativa:** [Amazon Bedrock](#amazon-bedrock) · [RAG e Knowledge Bases](#rag-e-amazon-bedrock-knowledge-bases) · [Agentes e AgentCore](#agentes-e-amazon-bedrock-agentcore)
- **Machine learning:** [Amazon SageMaker AI: inferência](#amazon-sagemaker-ai-inferência)
- **Governança:** [IA responsável e segurança](#ia-responsável-e-segurança) · [Custo de cargas de IA](#custo-de-cargas-de-ia) · [Observabilidade e avaliação](#observabilidade-e-avaliação-de-ia)
- **Ver também:** [Amazon OpenSearch Service](databases.md#amazon-opensearch-service) · [Amazon Neptune](databases.md#amazon-neptune) · [AWS Step Functions](service-communication.md#aws-step-functions) · [Monitoramento de IA/ML](monitoring.md#monitoramento-de-cargas-de-ia-e-ml)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Fundamentos de IA generativa e ML

### Contexto: IA generativa e ML tradicional

<!-- TODO -->

[↑ Índice](#índice)

### Conceitos que aparecem nas questões

<!-- TODO: modelo de fundação, prompt, token, embedding, vetor, contexto, alucinação, inferência, latência por token -->

[↑ Índice](#índice)

## Amazon Bedrock

### Contexto: consumir modelos sem gerenciar infraestrutura

<!-- TODO -->

[↑ Índice](#índice)

### O que é o Bedrock

<!-- TODO -->

[↑ Índice](#índice)

### Modos de inferência

<!-- TODO: on-demand, provisioned throughput, batch inference, cross-Region inference, prompt caching, service tiers -->

[↑ Índice](#índice)

### Segurança, rede e multi-conta

<!-- TODO: dados não usados para treino, PrivateLink, KMS, IAM, deploy multi-conta, model invocation logging -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## RAG e Amazon Bedrock Knowledge Bases

### Contexto: dar à IA o conhecimento da empresa

<!-- TODO -->

[↑ Índice](#índice)

### Ingestão: chunking e embeddings

<!-- TODO -->

[↑ Índice](#índice)

### Vector stores

<!-- TODO: OpenSearch Serverless, Aurora pgvector, Neptune Analytics, S3 Vectors -->

[↑ Índice](#índice)

### Estratégias de recuperação

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Agentes e Amazon Bedrock AgentCore

### Contexto: da resposta à ação

<!-- TODO -->

[↑ Índice](#índice)

### Componentes do AgentCore

<!-- TODO: Runtime, Memory, Gateway, Identity, built-in tools, Observability -->

[↑ Índice](#índice)

### Integração com ferramentas

<!-- TODO: tools, APIs, Lambda, MCP -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Amazon SageMaker AI: inferência

### Contexto: servir um modelo próprio

<!-- TODO -->

[↑ Índice](#índice)

### Tipos de endpoint

<!-- TODO: real-time, serverless, asynchronous, batch transform, multi-model -->

[↑ Índice](#índice)

### Escala e custo da inferência

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## IA responsável e segurança

### Contexto: riscos da IA generativa

<!-- TODO -->

[↑ Índice](#índice)

### Amazon Bedrock Guardrails

<!-- TODO -->

[↑ Índice](#índice)

### Controle de acesso para aplicações de IA

<!-- TODO: AgentCore Identity, IAM, Cognito -->

[↑ Índice](#índice)

### Supervisão humana

<!-- TODO: Step Functions com aprovação, human-in-the-loop -->

[↑ Índice](#índice)

### Auditoria e compliance

<!-- TODO: CloudTrail, model invocation logging, residência de dados -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Custo de cargas de IA

### Contexto: o custo por token

<!-- TODO -->

[↑ Índice](#índice)

### Otimizações

<!-- TODO: escolha de modelo e tier, batching, prompt caching, cache semântico, roteamento cross-Region -->

[↑ Índice](#índice)

### Chargeback de tokens

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Observabilidade e avaliação de IA

### Contexto: como saber se a IA está indo bem

<!-- TODO -->

[↑ Índice](#índice)

### Monitoramento de modelos e agentes

<!-- TODO: CloudWatch generative AI observability, AgentCore Observability, SageMaker Model Monitor, drift -->

[↑ Índice](#índice)

### Amazon Bedrock Evaluations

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
