---
titulo: IaC and CI/CD
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS CloudFormation
  - AWS CDK
  - AWS CodePipeline
  - AWS CodeBuild
  - AWS CodeDeploy
  - AWS CodeCommit
  - AWS Systems Manager
criado-em: 2026-12-01
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, iac, cloudformation, cdk, stacksets, policy-as-code, cicd, devsecops, codepipeline, deployment-strategies, systems-manager, automation, runbooks]
---

# IaC and CI/CD

> **Escopo:** automação de infraestrutura, entrega e operação na AWS:
>
> - infraestrutura como código (CloudFormation e CDK);
> - policy as code e correção de drift;
> - segredos na infraestrutura;
> - deploys multi-conta e multi-Region (StackSets e pipelines cross-account);
> - pipelines de CI/CD e DevSecOps (scan, assinatura de artefatos);
> - estratégias de deploy com rollback;
> - automação operacional com o Systems Manager (Automation, Patch Manager, runbooks).
>
> **Por que cai na prova:** <!-- TODO: contextualizar. Tasks do guia: 5.1 (IaC), 5.2 (CI/CD e DevSecOps), 5.4.5 (runbooks e resposta a incidentes), 2.3.6 (patch management). -->

## Índice

- **Infraestrutura como código:** [AWS CloudFormation](#aws-cloudformation) · [AWS CDK](#aws-cdk) · [Policy as code](#policy-as-code) · [Deploy multi-conta e multi-Region](#deploy-multi-conta-e-multi-region)
- **Entrega:** [Pipelines de CI/CD](#pipelines-de-cicd) · [DevSecOps](#devsecops) · [Estratégias de deploy](#estratégias-de-deploy)
- **Operação:** [AWS Systems Manager](#aws-systems-manager)
- **Ver também:** [Auto Scaling Update Strategies](compute-and-load-balancing.md#auto-scaling-update-strategies) · [AWS Secrets Manager](security.md#aws-secrets-manager) · [SSM Parameter Store](security.md#aws-systems-manager-ssm-parameter-store) · [AWS Config](security.md#aws-config) · [AWS Organizations](identity-and-federation.md#aws-organizations)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## AWS CloudFormation

### Contexto: infraestrutura descrita em arquivo

<!-- TODO -->

[↑ Índice](#índice)

### Stacks, change sets e drift

<!-- TODO -->

[↑ Índice](#índice)

### Segredos em templates

<!-- TODO: dynamic references para Secrets Manager e Parameter Store -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS CDK

### Contexto: declarativo × imperativo

<!-- TODO -->

[↑ Índice](#índice)

### Constructs, synth e aspects

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Policy as code

### Validação proativa, detectiva e preventiva

<!-- TODO: CloudFormation Hooks, Guard, CDK aspects, Config rules, SCPs -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Deploy multi-conta e multi-Region

### CloudFormation StackSets

<!-- TODO: self-managed × service-managed, deploy automático em novas contas -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Pipelines de CI/CD

### Contexto: do commit à produção

<!-- TODO -->

[↑ Índice](#índice)

### CodePipeline, CodeBuild, CodeDeploy e CodeCommit

<!-- TODO -->

[↑ Índice](#índice)

### Pipelines cross-account e promoção de artefatos

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## DevSecOps

### Scan de vulnerabilidades no pipeline

<!-- TODO: Amazon Inspector, scan de imagens no ECR -->

[↑ Índice](#índice)

### Assinatura de artefatos

<!-- TODO: AWS Signer, assinatura de imagens -->

[↑ Índice](#índice)

### Avaliação de aplicações de IA no pipeline

<!-- TODO: link para Bedrock Evaluations em ai-ml.md -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Estratégias de deploy

### Blue/green, canary, linear e rolling

<!-- TODO: CodeDeploy em EC2, ECS e Lambda; alarmes para rollback automático -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Systems Manager

### Contexto: operar uma frota inteira

<!-- TODO -->

[↑ Índice](#índice)

### Automation e runbooks

<!-- TODO -->

[↑ Índice](#índice)

### Patch Manager

<!-- TODO -->

[↑ Índice](#índice)

### Run Command, State Manager e Session Manager

<!-- TODO -->

[↑ Índice](#índice)

### Incident response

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
