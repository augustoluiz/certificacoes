---
titulo: IaC and CI/CD
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS CloudFormation (StackSets, Hooks, Guard)
  - AWS CDK
  - AWS SAM
  - AWS Service Catalog
  - AWS CodePipeline
  - AWS CodeBuild
  - AWS CodeDeploy
  - AWS CodeCommit e AWS CodeConnections
  - AWS CodeArtifact
  - AWS Signer
  - AWS AppConfig
  - AWS Systems Manager (Automation, Patch Manager, Run Command, State Manager, Session Manager, OpsCenter, Incident Manager)
criado-em: 2026-12-01
atualizado-em: 2026-12-18
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, iac, cloudformation, cdk, sam, service-catalog, stacksets, policy-as-code, cloudformation-guard, cloudformation-hooks, drift, cicd, devsecops, codepipeline, codebuild, codedeploy, cross-account, artifact-signing, deployment-strategies, appconfig, systems-manager, automation, patch-manager, runbooks, incident-response]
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
> **Por que cai na prova:** a SAP-C03 cobra a **melhoria contínua** de soluções existentes, e boa parte disso é automação:
>
> - **padronizar** a infraestrutura de dezenas de contas e Regions **sem cliques no console** (CloudFormation, CDK, StackSets);
> - **impedir** que uma mudança fora do padrão chegue à produção (policy as code: Guard, Hooks, SCPs, Config);
> - **entregar** com segurança: pipeline cross-account, scan de vulnerabilidades, assinatura de artefatos, aprovações;
> - **reduzir o risco** do deploy: canary, linear, blue/green e **rollback automático** por alarme;
> - **operar a frota** sem acessar servidor por servidor: patches, comandos e runbooks com o Systems Manager.

## Índice

- **Infraestrutura como código:** [AWS CloudFormation](#aws-cloudformation) · [AWS CDK](#aws-cdk) · [Policy as code](#policy-as-code) · [Deploy multi-conta e multi-Region](#deploy-multi-conta-e-multi-region)
- **Entrega:** [Pipelines de CI/CD](#pipelines-de-cicd) · [DevSecOps](#devsecops) · [Estratégias de deploy](#estratégias-de-deploy)
- **Operação:** [AWS Systems Manager](#aws-systems-manager)
- **Ver também:** [Auto Scaling Update Strategies](compute-and-load-balancing.md#auto-scaling-update-strategies) · [Deploy no ECS](compute-and-load-balancing.md#deploy-de-novas-versões) · [Deploy no Lambda](compute-and-load-balancing.md#deploy-versões-aliases-e-pacotes) · [Amazon ECR](compute-and-load-balancing.md#amazon-ecr-elastic-container-registry) · [AWS Secrets Manager](security.md#aws-secrets-manager) · [SSM Parameter Store](security.md#aws-systems-manager-ssm-parameter-store) · [AWS Config](security.md#aws-config) · [Amazon Inspector](security.md#amazon-inspector) · [AWS Organizations](identity-and-federation.md#aws-organizations) · [AWS Control Tower](identity-and-federation.md#aws-control-tower) · [Remediação com limites de segurança](monitoring.md#remediação-com-limites-de-segurança)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## AWS CloudFormation

### Contexto: infraestrutura descrita em arquivo

Criar uma VPC, um ALB, um ASG e um banco pelo console leva uma tarde e funciona. O problema aparece depois:

- é preciso criar **o mesmo ambiente** em homologação, em outra Region para DR e em mais 30 contas;
- ninguém lembra **qual opção** foi marcada em qual tela;
- alguém muda um security group à mão e ninguém fica sabendo;
- para apagar o ambiente, é preciso descobrir **tudo** o que foi criado.

Essa forma de trabalhar é chamada de *ClickOps*. A alternativa é a **infraestrutura como código** (*Infrastructure as Code*, **IaC**): a infraestrutura é descrita em **arquivos de texto**, versionados no Git, revisados em pull request e aplicados por uma ferramenta. O mesmo arquivo gera ambientes **idênticos** quantas vezes for preciso.

O **AWS CloudFormation** é o serviço de IaC nativo da AWS:

- **Template:** um arquivo **YAML ou JSON** que **declara** os recursos desejados (o "o quê", não o "como"). O CloudFormation descobre a **ordem** de criação pelas dependências entre os recursos.
- **Stack:** a instância de um template em uma conta e Region. Os recursos da stack são criados, atualizados e **apagados juntos**.
- **Sem custo próprio:** paga-se só pelos recursos criados (há cobrança apenas para operações de extensões de terceiros, como Hooks e resource types privados, acima da cota gratuita).

![Diagrama CloudFormation - Template, change set e stack](./img/aws-cloudformation/aws-cloudformation-01.png)

[↑ Índice](#índice)

### Anatomia de um template

| Seção | Para que serve |
|---|---|
| **`Parameters`** | Valores informados no deploy (ex: tipo de instância, ambiente). Tipos especiais validam a entrada: `AWS::EC2::KeyPair::KeyName`, `AWS::EC2::VPC::Id` e `AWS::SSM::Parameter::Value<String>` (lê o valor do Parameter Store) |
| **`Mappings`** | Tabelas fixas de chave-valor (ex: AMI por Region), lidas com `Fn::FindInMap` |
| **`Conditions`** | Criar recursos só em certos casos (ex: `IsProd` → cria a réplica de leitura) |
| **`Resources`** | **A única seção obrigatória**: os recursos, cada um com um *logical ID*, um `Type` (`AWS::S3::Bucket`) e `Properties` |
| **`Outputs`** | Valores expostos pela stack (ex: o DNS do ALB). Com **`Export`**, outras stacks podem importá-los |
| **`Transform`** | Macros que expandem o template antes do deploy (ex: `AWS::Serverless-2016-10-31`, do SAM) |
| **`Rules`** | Validam combinações de parâmetros antes de criar a stack |

**Funções intrínsecas** mais cobradas:

- **`Ref`:** o valor de um parâmetro ou o ID principal de um recurso;
- **`Fn::GetAtt`:** um atributo do recurso (ex: o ARN, o DNS do ALB);
- **`Fn::Sub`** e **`Fn::Join`:** montar strings;
- **`Fn::ImportValue`:** ler o export de outra stack;
- **`Fn::If`**, **`Fn::Equals`:** lógica com as Conditions.

**Pseudo parameters:** valores que a AWS fornece em qualquer template, como `AWS::AccountId`, `AWS::Region`, `AWS::StackName` e `AWS::Partition`. Permitem escrever um template **portável** entre contas e Regions, sem IDs fixos.

[↑ Índice](#índice)

### Stacks, change sets e drift

**Ciclo de vida da stack:**

- **Criação:** se um recurso falha, o padrão é o **rollback** de tudo o que foi criado. A opção **preserve successfully provisioned resources** mantém os recursos já criados para depurar o erro.
- **Atualização:** o CloudFormation compara o template novo com o atual e altera só o que mudou. Dependendo da propriedade, a atualização é:
  - **sem interrupção** (ex: tags);
  - **com interrupção** (ex: trocar o tipo da instância, que exige parar e iniciar);
  - **com substituição** (*replacement*): o recurso é **recriado** com um ID novo (ex: renomear um bucket, mudar o engine de um RDS). É a mudança mais perigosa.
- **Change set:** a **prévia** da atualização. Mostra o que será adicionado, alterado ou **substituído**, antes de executar. É a forma segura de atualizar stacks de produção e a etapa de "plan" em pipelines.
- **Rollback triggers:** a stack monitora **alarmes do CloudWatch** durante a atualização e por um período depois dela. Se um alarme disparar, o CloudFormation **desfaz a atualização**.

**Proteções:**

| Proteção | O que faz |
|---|---|
| **`DeletionPolicy`** | O que acontece com o recurso quando ele sai do template ou a stack é apagada: `Delete` (padrão), **`Retain`** (mantém o recurso) ou **`Snapshot`** (EBS, RDS, ElastiCache, Redshift…) |
| **`UpdateReplacePolicy`** | O mesmo, mas para o recurso **antigo** quando há substituição |
| **Termination protection** | Impede **apagar a stack** inteira |
| **Stack policy** | Documento JSON que **bloqueia atualizações** em recursos específicos (ex: proibir `Update:Replace` no banco de produção) |
| **Service role** | A stack usa uma **role própria** para criar os recursos. O usuário só precisa de `iam:PassRole` e permissões no CloudFormation, sem acesso direto aos recursos (menor privilégio) |

**Drift detection:**

- **drift** é a diferença entre o que o template declara e a configuração **real** do recurso, causada por mudanças feitas **fora** do CloudFormation (console, CLI, script);
- a detecção mostra, por recurso, as propriedades que mudaram (`MODIFIED`, `DELETED`, `IN_SYNC`);
- ela **não corrige** sozinha: a correção é atualizar o template para refletir a mudança ou reaplicar o template; o **AWS Config** (regra `cloudformation-stack-drift-detection-check`) pode verificar o drift periodicamente e disparar remediação;
- para corrigir **na origem**, restrinja quem pode alterar recursos fora do pipeline (SCP, permissões só via service role).

**Organização em várias stacks:**

- **Nested stacks:** uma stack "pai" inclui templates "filhos" (`AWS::CloudFormation::Stack`) para **reutilizar componentes** (ex: um módulo padrão de ALB). Os filhos são atualizados junto com o pai.
- **Cross-stack references:** uma stack **exporta** um valor (`Export`) e outras o **importam** (`Fn::ImportValue`), ex: a stack de rede exporta os IDs das subnets e as stacks de aplicação os importam. Um export **não pode ser alterado nem apagado** enquanto estiver em uso. Funciona só **na mesma conta e Region**.

| | **Nested stacks** | **Cross-stack references** |
|---|---|---|
| Ciclo de vida | Um só (o pai gerencia os filhos) | Independente: cada stack tem dono e ritmo próprios |
| Uso típico | Reutilizar um **componente** dentro de uma solução | Compartilhar recursos **base** (rede, segurança) entre várias stacks |

**Recursos avançados:**

- **`cfn-init`, `cfn-signal` e `CreationPolicy`:** configuram a instância EC2 a partir de metadados do template, e a instância **avisa** o CloudFormation quando terminou de subir. Se o sinal não chega no tempo, o recurso falha e a stack faz rollback. Para ASGs, ver [`UpdatePolicy`](compute-and-load-balancing.md#ferramentas-que-implementam-essas-estratégias).
- **`DependsOn`:** força a ordem quando a dependência não é óbvia (ex: a rota para o internet gateway só depois do attachment).
- **Custom resources:** uma **Lambda** (ou tópico SNS) chamada pelo CloudFormation na criação, atualização e exclusão. Serve para o que o CloudFormation não faz nativamente (ex: esvaziar um bucket antes de apagá-lo, consultar uma API externa, buscar uma AMI por regra própria).
- **Registry, modules e extensões:** resource types de terceiros e privados (ex: recursos do Datadog), **modules** (blocos reutilizáveis) e **Hooks** (ver [Policy as code](#policy-as-code)).
- **Resource import e IaC generator:** trazem para uma stack recursos **criados à mão**, sem recriá-los. O **IaC generator** escaneia a conta e **gera o template** dos recursos existentes.
- **Stack refactoring:** move recursos entre stacks ou renomeia logical IDs **sem recriar** os recursos.
- **Eventos:** as mudanças de estado das stacks chegam ao **EventBridge**, para notificar ou disparar automações.

[↑ Índice](#índice)

### Segredos em templates

O template vai para o Git, então **nenhuma senha** pode estar escrita nele. Os detalhes de cada serviço estão em [security.md](security.md#integração-com-cloudformation). O resumo:

| Técnica | Como funciona |
|---|---|
| **Dynamic reference ao Secrets Manager** | `{{resolve:secretsmanager:MeuSecret:SecretString:password}}`: o valor é lido **no deploy** e não aparece no template nem nos eventos da stack |
| **Dynamic reference ao Parameter Store** | `{{resolve:ssm:/app/prod/url}}` para valores comuns e `{{resolve:ssm-secure:/app/prod/senha}}` para SecureString (só em algumas propriedades) |
| **Gerar o segredo no deploy** | `AWS::SecretsManager::Secret` com **`GenerateSecretString`**: ninguém conhece a senha. `SecretTargetAttachment` liga o secret ao RDS, que também pode usar **`ManageMasterUserPassword`** (o próprio RDS cria e rotaciona a senha no Secrets Manager) |
| **`NoEcho: true` no parâmetro** | Mascara o valor no console e na API. **Não** é proteção suficiente: o valor ainda passa pelo deploy e pode vazar em outputs ou metadados. Prefira as dynamic references |
| **Parâmetro do tipo SSM** | `AWS::SSM::Parameter::Value<String>`: o CloudFormation lê o valor do Parameter Store, ex: a **AMI mais recente** via public parameter |

> **Obs:** ao usar uma dynamic reference ao Secrets Manager, a **rotação** do secret **não** atualiza o recurso automaticamente. O valor só é relido no próximo update da stack. Por isso, a aplicação deve ler o secret **em tempo de execução**, e o template só deve usar a referência para a configuração inicial do recurso.

[↑ Índice](#índice)

### AWS SAM e AWS Service Catalog

**AWS SAM** (*Serverless Application Model*):

- uma **extensão do CloudFormation** (`Transform: AWS::Serverless-2016-10-31`) com tipos resumidos para aplicações serverless: `AWS::Serverless::Function`, `::Api`, `::HttpApi`, `::SimpleTable`, `::StateMachine`;
- poucas linhas geram a função, a role, os gatilhos e a API;
- **`DeploymentPreference`:** liga o **CodeDeploy** à função, com canary/linear e rollback por alarme, sem configurar o CodeDeploy à mão;
- a **SAM CLI** testa localmente (`sam local invoke`), faz build e deploy (`sam deploy`), e o `sam sync` agiliza o ciclo de desenvolvimento.

**AWS Service Catalog:**

- o time de plataforma publica **produtos** aprovados (templates CloudFormation ou Terraform) em **portfólios**;
- os usuários finais lançam esses produtos **sem ter permissão** para criar os recursos diretamente: o **launch constraint** define uma **role** que o Service Catalog usa para provisionar;
- **template constraints** limitam os parâmetros (ex: só instâncias `t3`), e **tag options** padronizam tags;
- portfólios podem ser **compartilhados** com outras contas ou com a **organização** inteira;
- é a base do **Account Factory** do Control Tower (ver [identity-and-federation.md](identity-and-federation.md#account-factory)).

[↑ Índice](#índice)

### Dicas para a prova

- "Ver **o que vai mudar** antes de atualizar a stack de produção" → **change set**.
- "Desfazer a atualização se a taxa de erros subir" → **rollback triggers** com alarmes do CloudWatch.
- "Não perder o banco ao apagar a stack" → **`DeletionPolicy: Snapshot`** (ou `Retain`). "Impedir que alguém apague a stack" → **termination protection**. "Impedir a **substituição** do banco em updates" → **stack policy**.
- "Alguém alterou recursos pelo console" → **drift detection** (e Config para verificar periodicamente).
- "Usuários devem criar stacks **sem ter permissão** nos recursos" → **service role** do CloudFormation (ou **Service Catalog** com launch constraint).
- "Times de aplicação usam a VPC criada pelo time de rede" → **cross-stack reference** (`Export`/`Fn::ImportValue`). "Reutilizar o mesmo componente em várias soluções" → **nested stacks**.
- "A stack deve esperar a aplicação na EC2 terminar de configurar" → **`CreationPolicy`** + **`cfn-signal`**.
- "O CloudFormation não suporta uma ação necessária (ex: esvaziar o bucket)" → **custom resource** com Lambda.
- "Recursos criados à mão devem passar a ser gerenciados por IaC" → **resource import** / **IaC generator**.
- "Senha do banco no template" → **dynamic reference** ao Secrets Manager ou `GenerateSecretString`, nunca parâmetro em texto.
- "Sempre usar a AMI mais recente" → parâmetro **`AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>`** com public parameter.
- "Usuários sem conhecimento de AWS devem lançar **apenas** ambientes aprovados" → **Service Catalog**.
- "Aplicação serverless com canary automático" → **SAM** com `DeploymentPreference`.

[↑ Índice](#índice)

## AWS CDK

### Contexto: declarativo × imperativo

Um template CloudFormation de um ambiente real passa facilmente de **2.000 linhas** de YAML, com muita repetição: cada bucket precisa de criptografia, bloqueio de acesso público, versionamento e política de TLS. YAML não tem laços, funções nem tipos, e um erro de digitação só aparece no deploy.

O **AWS CDK** (*Cloud Development Kit*) resolve isso: a infraestrutura é escrita em uma **linguagem de programação** (TypeScript, Python, Java, C#, Go), com laços, classes, testes unitários e autocomplete da IDE. O CDK **gera o template CloudFormation** (*synth*), e o deploy continua sendo feito pelo CloudFormation, com change sets, rollback e drift.

- **Declarativo** (CloudFormation, Terraform): você descreve **o estado final**.
- **Imperativo:** você escreve **os passos**.
- O CDK fica no meio: o código é imperativo, mas o **resultado** é um template declarativo.

![Diagrama CDK - Do código ao template com synth, diff e deploy](./img/aws-cdk/aws-cdk-01.png)

[↑ Índice](#índice)

### Constructs, synth e aspects

- **App → stacks → constructs:** o app contém stacks (cada uma vira uma stack do CloudFormation), e as stacks contêm **constructs**, os blocos de construção.
- **Níveis de construct:**

  | Nível | O que é | Exemplo |
  |---|---|---|
  | **L1** (`Cfn*`) | Mapeamento **1:1** do recurso CloudFormation, sem padrões | `CfnBucket` |
  | **L2** | Recurso com **padrões seguros** e métodos práticos | `new s3.Bucket(...)` + `bucket.grantRead(funcao)` gera a policy IAM |
  | **L3** (*patterns*) | **Arquitetura** com vários recursos | `ApplicationLoadBalancedFargateService` (ALB + ECS + Fargate) |

- **Comandos:**
  - `cdk synth` gera o template (em `cdk.out`);
  - `cdk diff` compara com o que está implantado (equivalente a um change set);
  - `cdk deploy` implanta;
  - `cdk import`, `cdk drift` e `cdk refactor` cobrem import, drift e refactoring.
- **Bootstrap** (`cdk bootstrap`): cria a stack **`CDKToolkit`** em cada conta e Region de destino, com um bucket S3 e um repositório ECR para os assets (código da Lambda, imagens) e **roles** de deploy. Para pipelines cross-account, o bootstrap da conta de destino usa **`--trust`** com a conta do pipeline.
- **Aspects:** visitam **todos os constructs** da árvore antes do synth para **verificar ou alterar** algo, ex: falhar o build se um bucket não estiver criptografado, ou aplicar tags em tudo. O **cdk-nag** usa aspects para checar regras de boas práticas (AWS Solutions, HIPAA, NIST).
- **Testes:** o módulo `assertions` testa o template gerado (ex: "existe um bucket com versionamento").
- **CDK Pipelines:** um construct L3 que cria um **CodePipeline** que implanta o app em vários estágios, contas e Regions, e é **self-mutating**: quando o código do pipeline muda, ele se atualiza antes de continuar.

[↑ Índice](#índice)

### CloudFormation, SAM, CDK ou Terraform?

| | **CloudFormation** | **SAM** | **CDK** | **Terraform** |
|---|---|---|---|---|
| Linguagem | YAML/JSON | YAML (extensão do CFN) | TypeScript, Python, Java… | HCL |
| Estado | Gerenciado pela AWS (a stack) | Stack do CFN | Stack do CFN | **Arquivo de state** (S3 + lock) que você gerencia |
| Multi-cloud | Não | Não | Não | **Sim** |
| Ponto forte | Nativo, sem ferramentas extras, StackSets | Serverless conciso | Abstrações, reuso, testes | Multi-cloud, ecossistema de providers |
| Na prova | Resposta padrão de IaC na AWS | "Aplicação serverless" | "Times de desenvolvimento, linguagem de programação, reuso" | Quando a questão cita Terraform (ex: **AFT** no Control Tower) |

[↑ Índice](#índice)

### Dicas para a prova

- "Desenvolvedores querem definir a infraestrutura na **mesma linguagem** da aplicação, com **testes unitários**" → **CDK**.
- "Padrões de segurança aplicados a **todos os recursos** do app CDK" → **aspects** (ou **cdk-nag**).
- "`cdk deploy` falha em uma conta nova pedindo o bucket de assets" → falta o **`cdk bootstrap`**.
- "Pipeline que implanta o próprio app CDK em várias contas e se atualiza sozinho" → **CDK Pipelines**.
- "Reutilizar uma arquitetura padrão (ALB + Fargate) em vários times" → construct **L3** publicado como biblioteca (ex: no **CodeArtifact**).

[↑ Índice](#índice)

## Policy as code

### Validação proativa, detectiva e preventiva

**Contexto:** com dezenas de times criando infraestrutura, a revisão manual não escala. A **policy as code** escreve as regras da empresa ("todo bucket criptografado", "nenhum security group com 0.0.0.0/0 na porta 22") como **código**, verificado automaticamente em cada etapa: no pipeline, no deploy e depois do deploy.

| Momento | Tipo | Ferramenta | Como atua |
|---|---|---|---|
| **No código / no build** | Proativo (*shift-left*) | **CloudFormation Guard** (`cfn-guard`), **cfn-lint**, **cdk-nag** / CDK aspects, **IAM Access Analyzer** (validação de policies, *custom policy checks*), checkov | Valida o template **no pipeline** e **falha o build** se houver violação. Mais barato e rápido de corrigir |
| **No deploy** | Proativo | **CloudFormation Hooks** (inclui os **proactive controls** do Control Tower) | O CloudFormation chama o Hook **antes** de criar ou alterar o recurso. Em modo `FAIL`, **bloqueia** a operação; em modo `WARN`, só avisa. Os Hooks podem ser escritos em **Guard**, com **Lambda**, ou ativados prontos (*managed proactive controls*), e também avaliam **change sets** e stacks inteiras |
| **Em qualquer chamada de API** | Preventivo | **SCPs**, **RCPs** e *declarative policies* do Organizations, permission boundaries | Negam a ação **independentemente** da ferramenta usada (console, CLI, Terraform). Não olham o conteúdo de um template, só a ação e as condições |
| **Depois do deploy** | Detectivo | **AWS Config rules** (managed, Lambda ou **Guard custom policy**), **conformance packs**, Security Hub | Avalia os recursos existentes, marca `NON_COMPLIANT` e pode **remediar** com SSM Automation |

![Diagrama Policy as code - Camadas proativa, preventiva e detectiva](./img/iac-and-cicd/iac-and-cicd-01.png)

**CloudFormation Guard** é uma linguagem declarativa de regras (open source). Exemplo da ideia:

```
AWS::S3::Bucket {
  Properties.BucketEncryption exists
  Properties.PublicAccessBlockConfiguration.BlockPublicAcls == true
}
```

A mesma regra pode ser usada **no pipeline** (`cfn-guard validate`), em um **Hook** e em uma **Config rule** do tipo custom policy, mantendo **uma única fonte** de verdade.

**Correção de drift e de não conformidade:**

- **drift do CloudFormation:** detectar (drift detection, Config) e **reaplicar** o template pelo pipeline;
- **recurso não conforme:** **Config rule** → **remediação automática** com **SSM Automation**, com limites de segurança (ver [monitoring.md](monitoring.md#remediação-com-limites-de-segurança));
- **landing zone:** o Control Tower detecta drift de OUs e SCPs e corrige com **Repair** (ver [identity-and-federation.md](identity-and-federation.md#controls-antigos-guardrails)).

Detalhes das Config rules e da remediação em [security.md](security.md#config-rules).

[↑ Índice](#índice)

### Dicas para a prova

- "Validar templates contra as regras da empresa **no pipeline**, antes do deploy" → **CloudFormation Guard** (ou cfn-lint/cdk-nag) em um estágio do **CodeBuild**.
- "**Bloquear** a criação de recursos não conformes **via CloudFormation**, mesmo fora do pipeline" → **CloudFormation Hooks** (ou **proactive controls** do Control Tower).
- "Impedir uma ação em **todas as contas**, por qualquer ferramenta" → **SCP**.
- "Detectar recursos não conformes **já existentes** e corrigir" → **Config rules** + **SSM Automation**.
- "Reaproveitar a mesma regra no pipeline e no Config" → **Guard** (Config **custom policy rule**).
- "Verificar se uma policy IAM concede **acesso público** ou novas permissões antes do merge" → **IAM Access Analyzer** custom policy checks no pipeline.

[↑ Índice](#índice)

## Deploy multi-conta e multi-Region

### CloudFormation StackSets

**Contexto:** uma organização precisa da **mesma** configuração base em todas as contas: a role de auditoria, o Config habilitado, o tópico SNS de alertas, a regra do EventBridge que envia eventos para a conta central. Fazer o deploy conta a conta não escala, e contas novas ficam sem o baseline.

O **StackSet** implanta **um template** em **várias contas e Regions** com uma única operação:

- **Administrator account:** onde o StackSet é criado (a management account ou uma **delegated administrator**);
- **Target accounts:** onde as stacks são criadas;
- **Stack instance:** a referência a uma stack em uma conta e Region específicas.

**Modelos de permissão:**

| | **Self-managed permissions** | **Service-managed permissions** |
|---|---|---|
| Como funciona | Você cria as roles **`AWSCloudFormationStackSetAdministrationRole`** (na conta administradora) e **`AWSCloudFormationStackSetExecutionRole`** (em cada conta de destino) | Integra com o **AWS Organizations**: o StackSets cria as roles necessárias com o *trusted access* |
| Alvos | Contas informadas por ID (inclusive **fora** da organização) | **OUs** ou a organização inteira |
| **Deploy automático** em contas novas | ❌ | ✅ **Automatic deployment**: conta que **entra na OU** recebe a stack; conta que **sai** pode ter a stack removida ou mantida |
| Administração | Qualquer conta com as roles | Management account ou **delegated administrator** |

**Opções de deploy:**

- **Maximum concurrent accounts:** quantas contas em paralelo (número ou %);
- **Failure tolerance:** quantas falhas por Region são aceitas antes de **parar** a operação;
- **Region order:** a ordem das Regions (ex: começar por uma Region menos crítica, como um canary);
- **Region concurrency:** sequencial ou paralelo;
- **Parameter overrides:** valores diferentes por conta ou Region;
- **Drift detection** e **import** de stacks existentes para um StackSet.

![Diagrama CloudFormation StackSets - Deploy em OUs e Regions com automatic deployment](./img/aws-cloudformation/aws-cloudformation-02.png)

**Outras peças para multi-conta:**

- **Control Tower:** usa StackSets por baixo, e o **CfCT** (*Customizations for Control Tower*) aplica templates e SCPs sempre que uma conta é criada; o **AFT** faz o mesmo com Terraform (ver [identity-and-federation.md](identity-and-federation.md#account-factory)).
- **Service Catalog** com portfólios compartilhados com a organização.
- **Organization conformance packs** e **organization Config rules**, para conformidade.
- **Systems Manager Quick Setup:** configura recursos do SSM (patching, Host Management, Config) em toda a organização.
- **Pipelines cross-account:** para aplicações, ver [Pipelines cross-account](#pipelines-cross-account-e-promoção-de-artefatos).

[↑ Índice](#índice)

### Dicas para a prova

- "Implantar o **mesmo template** em **todas as contas e Regions** da organização" → **CloudFormation StackSets**.
- "Contas **novas** da OU devem receber a configuração **automaticamente**" → StackSets **service-managed** com **automatic deployment**.
- "Contas **fora da organização**" → StackSets **self-managed** (roles criadas manualmente).
- "Não sobrecarregar a management account" → **delegated administrator** do StackSets.
- "Parar o rollout se muitas contas falharem" → **failure tolerance** e **max concurrent accounts**.
- "Baseline aplicado na criação de cada conta do Control Tower" → **CfCT** (CloudFormation) ou **AFT** (Terraform).

[↑ Índice](#índice)

## Pipelines de CI/CD

### Contexto: do commit à produção

Sem automação, uma entrega depende de alguém lembrar de rodar os testes, gerar o pacote, copiá-lo para o servidor certo e reiniciar a aplicação, em cada ambiente. Os erros vêm de passos esquecidos e de ambientes diferentes entre si.

- **CI** (*Continuous Integration*): a cada commit, o código é **compilado e testado** automaticamente. Problemas aparecem em minutos, não na véspera da entrega.
- **Continuous Delivery:** todo commit aprovado gera um **artefato pronto** para produção, e o deploy em produção depende de uma **aprovação manual**.
- **Continuous Deployment:** sem aprovação manual: o que passa em todos os testes vai para produção.

Um pipeline típico na AWS:

1. **Source:** um push no Git dispara o pipeline;
2. **Build:** compila, roda testes unitários, scans de segurança e gera o artefato (zip, imagem de container, template);
3. **Deploy em dev/test** e testes de integração;
4. **Aprovação** (manual ou por métricas);
5. **Deploy em produção** com uma estratégia segura (canary, blue/green) e rollback automático.

![Diagrama CodePipeline - Do commit à produção](./img/aws-codepipeline/aws-codepipeline-01.png)

[↑ Índice](#índice)

### CodePipeline, CodeBuild, CodeDeploy e CodeCommit

**AWS CodePipeline:** o **orquestrador**.

- **Stages** (etapas) com **actions** (ações) em sequência ou em paralelo. Tipos de ação: source, build, test, deploy, **approval**, invoke (Lambda, Step Functions) e ações prontas para CloudFormation, ECS, Elastic Beanstalk, S3, Service Catalog, CodeDeploy e outros.
- Os **artefatos** passam entre os stages por um **bucket S3** (*artifact store*), criptografado com **KMS**.
- **Pipeline type V2** (o padrão atual):
  - **triggers** com filtros por branch, tag e caminho de arquivo, inclusive para pull requests;
  - **variáveis** no nível do pipeline;
  - **execution modes**: `SUPERSEDED` (a execução mais nova passa à frente), `QUEUED` (uma por vez, em ordem) e `PARALLEL`;
  - **stage conditions** e **rollback do stage**: regras (ex: alarme do CloudWatch em ALARM, janela do Change Calendar) que **bloqueiam a entrada** ou **revertem** o stage para a última execução bem-sucedida.
- **Manual approval:** pausa o pipeline e notifica via **SNS** até alguém aprovar (com permissão IAM).
- Os eventos do pipeline (falhou, aguardando aprovação) chegam ao **EventBridge**.

**AWS CodeBuild:** o serviço de **build** gerenciado.

- Roda em **containers efêmeros** (imagens gerenciadas ou próprias), em EC2, Lambda ou *reserved capacity* (frota fixa), cobrando **por minuto** de build;
- os comandos ficam no **`buildspec.yml`**: fases `install`, `pre_build`, `build`, `post_build`, mais `artifacts`, `cache` e `reports` (testes e cobertura);
- **segredos** via `env.secrets-manager` e `env.parameter-store` no buildspec, nunca em texto;
- **dentro da VPC**, para acessar bancos e recursos privados (com NAT ou VPC endpoints para sair);
- **cache** local ou no S3 para dependências;
- pode servir de **runner** de GitHub Actions e de GitLab.

**AWS CodeDeploy:** o serviço de **deploy** com estratégias e rollback.

- **Plataformas:** **EC2/on-premises** (com o CodeDeploy agent), **ECS** e **Lambda**;
- o **`appspec.yml`** (ou JSON) descreve o que instalar e os **hooks** de ciclo de vida (ex: `BeforeInstall`, `ValidateService` no EC2; `BeforeAllowTraffic`, `AfterAllowTraffic` no ECS e no Lambda, que chamam Lambdas de validação);
- **rollback automático** quando o deploy falha ou quando um **alarme** do CloudWatch dispara;
- as configurações por plataforma estão em [Estratégias de deploy](#estratégias-de-deploy).

**Repositórios de código:**

- **AWS CodeCommit:** Git gerenciado, criptografado com KMS e controlado por IAM.
- **AWS CodeConnections** (antigo CodeStar Connections): conecta o CodePipeline e o CodeBuild a **GitHub, GitLab e Bitbucket** (inclusive versões self-managed) por meio de um app autorizado, sem guardar tokens pessoais.

> **Obs:** o CodeCommit **deixou de aceitar clientes novos** em **julho de 2024** e **voltou à disponibilidade geral** em **novembro de 2025**. Questões antigas podem sugerir migrar para GitHub/GitLab via CodeConnections. As duas opções são válidas hoje: a escolha depende de onde o código já está.

**Outros serviços da família:**

- **AWS CodeArtifact:** repositório **privado de pacotes** (npm, PyPI, Maven, NuGet…), com **upstream** para os repositórios públicos (cache e controle do que entra), domínio compartilhado entre contas e acesso privado por VPC endpoint.
- **Amazon CodeGuru Reviewer** e **Amazon CodeCatalyst:** entraram em **modo de manutenção** em novembro de 2025 (sem clientes novos). Para revisão de segurança de código, a resposta atual é o **Amazon Inspector code security** ou o **Amazon Q Developer**.

[↑ Índice](#índice)

### Pipelines cross-account e promoção de artefatos

**Contexto:** a boa prática de multi-conta separa **dev**, **staging** e **produção** em contas diferentes, e o pipeline fica em uma conta de **tooling** (ou *shared services*). O artefato deve ser **construído uma vez** e **promovido** entre os ambientes: a mesma imagem testada em staging é a que vai para produção.

**Como montar (o padrão clássico):**

1. **Conta de tooling:** o CodePipeline, o CodeBuild e o **bucket de artefatos**.
2. **Chave KMS customer managed** para o bucket de artefatos, com a **key policy** liberando as contas de destino. A chave gerenciada pela AWS (`aws/s3`) **não funciona** entre contas.
3. **Bucket policy** do bucket de artefatos permitindo a leitura pelas contas de destino.
4. Em cada **conta de destino**, uma **role cross-account** que o pipeline **assume** para executar a ação (ex: o deploy do CloudFormation ou do CodeDeploy), confiando na conta de tooling.
5. Nas ações de CloudFormation, a role assumida passa uma **service role** do CloudFormation da própria conta de destino, que cria os recursos.
6. Para containers, o **ECR** da conta de tooling com **repository policy** liberando o *pull* pelas contas de destino (ou **replicação** do ECR entre contas e Regions).

![Diagrama CodePipeline - Pipeline cross-account com conta de tooling](./img/aws-codepipeline/aws-codepipeline-02.png)

**Multi-Region:** o CodePipeline tem **ações cross-Region**, com um bucket de artefatos **em cada Region** usada.

**Promoção segura:**

- **aprovação manual** antes de produção;
- **testes automatizados** entre os stages (integração, carga, segurança);
- **stage conditions** que bloqueiam a promoção se houver alarmes ativos;
- **deploy por ondas** (*waves*): uma Region ou um grupo de contas por vez, reduzindo o **raio de impacto**;
- **imutabilidade:** promover por **digest** (o hash da imagem) ou por tag **imutável** no ECR.

**Pipelines fora da AWS (GitHub Actions, GitLab CI, Jenkins):** a autenticação recomendada é **OIDC**: o provedor emite um token que o IAM aceita via **web identity federation** (`AssumeRoleWithWebIdentity`), com condições na trust policy limitando o **repositório e a branch**. Não há **access keys** guardadas no CI.

[↑ Índice](#índice)

### Dicas para a prova

- "Orquestrar build, testes e deploy com aprovação manual" → **CodePipeline** + **CodeBuild** + ação de **manual approval** (SNS).
- "Deploy em contas de **dev, staging e prod** a partir de uma conta central" → pipeline na conta de **tooling** + **CMK** compartilhada + **bucket policy** + **roles cross-account** nas contas de destino.
- "O pipeline cross-account falha com acesso negado ao artefato" → o bucket usa a chave **`aws/s3`**: trocar por **customer managed key** com key policy liberando as contas.
- "GitHub Actions deve implantar na AWS **sem access keys**" → **OIDC** + role IAM com trust policy restrita ao repositório.
- "Conectar o CodePipeline ao **GitHub/GitLab/Bitbucket**" → **CodeConnections**.
- "Build precisa acessar um banco em subnet privada" → **CodeBuild em VPC**.
- "Pacotes npm/PyPI internos e controle das dependências públicas" → **CodeArtifact** com upstream.
- "Apenas a execução mais recente deve seguir quando houver vários commits seguidos" → execution mode **SUPERSEDED**.
- "Promover a **mesma imagem** testada para produção" → build único e promoção por **digest**/tag imutável.

[↑ Índice](#índice)

## DevSecOps

### Scan de vulnerabilidades no pipeline

**Contexto:** o **DevSecOps** coloca a segurança **dentro** do pipeline, em vez de uma auditoria no fim. Cada tipo de verificação tem o seu lugar:

| Verificação | O que encontra | Na AWS |
|---|---|---|
| **SAST** (análise estática do código) | Injeção, criptografia fraca, **secrets hardcoded** | **Amazon Inspector code security** (GitHub/GitLab), **Amazon Q Developer** security scans, ferramentas no **CodeBuild** |
| **SCA** (dependências) | Bibliotecas com **CVEs** | Inspector code security e **SBOM scan** (`inspector-sbomgen` + API `ScanSbom`, com plugins para Jenkins e TeamCity), CodeArtifact controlando o que entra |
| **IaC scan** | Configurações inseguras em templates | Inspector code security, **cfn-guard**, cfn-lint, **cdk-nag**, checkov |
| **Scan de imagens** | CVEs no SO e nos pacotes da imagem | **ECR enhanced scanning** (Inspector) no **push** e **contínuo** |
| **Runtime** | CVEs que surgem **depois** do deploy | **Inspector** em EC2, Lambda e ECR, que **reescaneia** quando sai uma CVE nova |
| **DAST** (teste da aplicação rodando) | Falhas exploráveis em um ambiente de teste | Ferramentas de terceiros em um stage do pipeline |

**Como bloquear a promoção:**

- o **CodeBuild** roda o scan e **falha o build** (exit code diferente de zero) se houver findings acima de uma severidade;
- ou: os findings do Inspector chegam ao **EventBridge** → uma Lambda marca a imagem como reprovada ou **para a transição** do stage seguinte do CodePipeline;
- os findings são consolidados no **Security Hub**.

Detalhes do Inspector em [security.md](security.md#amazon-inspector) e do scan do ECR em [compute-and-load-balancing.md](compute-and-load-balancing.md#amazon-ecr-elastic-container-registry).

[↑ Índice](#índice)

### Assinatura de artefatos

**Contexto:** um scan diz que a imagem **não tem vulnerabilidades conhecidas**, mas não garante que a imagem que **chegou à produção** é a mesma que passou pelo pipeline. Um atacante com acesso ao registry poderia substituí-la. A **assinatura** resolve isso: o pipeline assina o artefato com uma chave controlada, e o ambiente de execução **verifica** a assinatura antes de rodar.

- **AWS Signer:** serviço gerenciado de assinatura de código.
  - **Lambda code signing:** a função recebe uma **code signing configuration** com os **signing profiles** confiáveis. Com a política **`Enforce`**, o Lambda **rejeita** pacotes não assinados, assinados por perfis não confiáveis, expirados ou **revogados**. Com `Warn`, só registra.
  - **Imagens de container:** o Signer assina imagens no **ECR** usando o padrão **Notation** (projeto Notary, da CNCF). A verificação é feita no cluster:
    - no **EKS**, por um *admission controller* (Kyverno ou Gatekeeper com o plugin do Notation/Ratify) que **bloqueia pods** com imagens não assinadas;
    - o **ECR managed signing** assina as imagens automaticamente no push.
  - **Revogação:** um perfil ou uma assinatura pode ser revogado, e os artefatos assinados com ele deixam de ser aceitos.
- **IoT e firmware:** o Signer também assina código para dispositivos (FreeRTOS, IoT Device Management).
- **Proveniência:** além da assinatura, o **SBOM** (*Software Bill of Materials*: a lista de componentes do artefato) gerado no build documenta **o que** está dentro de cada versão.

![Diagrama DevSecOps - Scan, assinatura com AWS Signer e verificação no deploy](./img/iac-and-cicd/iac-and-cicd-02.png)

[↑ Índice](#índice)

### Avaliação de aplicações de IA no pipeline

Em aplicações de IA generativa, uma mudança de **prompt**, de **modelo** ou da base de conhecimento pode piorar as respostas sem gerar nenhum erro técnico. O pipeline passa a incluir um **teste de qualidade**:

- um conjunto de **perguntas de referência** (com respostas esperadas) é executado contra a nova versão;
- o **Amazon Bedrock Evaluations** (avaliação automática, por *LLM-as-a-judge* ou humana) mede correção, relevância, toxicidade e aderência às fontes (RAG);
- o stage **só promove** se as notas ficarem acima do mínimo, e os **Guardrails** são testados com prompts maliciosos conhecidos;
- prompts e configurações são **versionados** como código (ex: Bedrock Prompt Management, AppConfig).

Detalhes em [ai-ml.md](ai-ml.md#amazon-bedrock-evaluations).

[↑ Índice](#índice)

### Dicas para a prova

- "Encontrar vulnerabilidades em imagens **antes** do deploy e **continuamente** depois" → **ECR enhanced scanning** (Inspector).
- "Impedir que imagens com CVEs **críticas** sigam no pipeline" → scan no **CodeBuild** que falha o build, ou finding → **EventBridge** → bloquear a transição.
- "Garantir que o Lambda só execute **código aprovado** pelo pipeline" → **Lambda code signing** com **AWS Signer** (`Enforce`).
- "Somente imagens **assinadas** podem rodar no EKS" → **Signer + Notation** e verificação por **admission controller**.
- "Encontrar **secrets** e falhas no código e em templates IaC dos repositórios" → **Inspector code security** (SAST, SCA, IaC).
- "Escanear dependências em um CI **de terceiros** (Jenkins)" → **SBOM** + API de scan do **Inspector**.
- "Uma mudança de prompt não pode degradar a qualidade" → stage com **Bedrock Evaluations** e nota mínima.

[↑ Índice](#índice)

## Estratégias de deploy

### Blue/green, canary, linear e rolling

O vocabulário (all at once, rolling, canary, linear, blue/green) e as quatro arquiteturas com ASG estão em [Auto Scaling Update Strategies](compute-and-load-balancing.md#auto-scaling-update-strategies). Aqui o foco é **qual ferramenta** implementa cada estratégia em cada plataforma.

**CodeDeploy por plataforma:**

| Plataforma | Tipos de deploy | Configurações prontas | Como o tráfego muda |
|---|---|---|---|
| **EC2/on-premises** | **In-place** (mutável) ou **blue/green** (cópia do ASG ou instâncias existentes) | `AllAtOnce`, `HalfAtATime`, `OneAtATime` (ou % / número mínimo de instâncias saudáveis) | Por **lotes de instâncias** no load balancer |
| **ECS** | **Blue/green** (dois target groups) | `ECSAllAtOnce`, `ECSCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`… | Por **pesos** no listener do ALB/NLB |
| **Lambda** | Sempre por **alias com pesos** | `LambdaAllAtOnce`, `LambdaCanary10Percent5Minutes`, `LambdaLinear10PercentEvery1Minute`… | Por **peso** entre duas versões no alias |

- **Canary:** uma fatia (ex: 10%) por um tempo e, se tudo estiver bem, o resto de uma vez.
- **Linear:** degraus iguais a cada intervalo.
- **Hooks de validação:** Lambdas que testam a versão nova antes e depois da troca de tráfego (ex: `BeforeAllowTraffic`). Se a Lambda reportar falha, o deploy é revertido.
- **Rollback automático:** por **falha do deploy** ou por **alarmes do CloudWatch** associados ao deployment group (taxa de erros, latência, métricas de negócio). No ECS e no Lambda, o rollback é **rápido**: o tráfego volta para a versão antiga, que continua rodando.

**Alternativas nativas (sem CodeDeploy):**

- **ECS blue/green nativo** (desde 2025): o próprio serviço ECS faz blue/green, **canary** e **linear** com o ALB, NLB ou **Service Connect**, com **lifecycle hooks** (Lambdas em etapas como `POST_SCALE_UP`, `POST_TEST_TRAFFIC_SHIFT`, `PRODUCTION_TRAFFIC_SHIFT`), **bake time** (tempo em que o blue fica disponível para rollback) e rollback por alarme ou pelo **deployment circuit breaker**. A AWS recomenda migrar do CodeDeploy para ele em serviços ECS. Ver [compute-and-load-balancing.md](compute-and-load-balancing.md#deploy-de-novas-versões).
- **EC2 Auto Scaling instance refresh:** rolling com **checkpoints** e rollback automático por alarme.
- **CloudFormation:** `UpdatePolicy` do ASG e **rollback triggers** da stack.
- **Elastic Beanstalk:** deployment policies (rolling, immutable, traffic splitting, blue/green).
- **API Gateway:** **canary release** no stage (uma % das requisições vai para o deploy novo).

![Diagrama CodeDeploy - Canary com rollback automático por alarme](./img/aws-codedeploy/aws-codedeploy-01.png)

**Separar deploy de release com feature flags:**

- o **AWS AppConfig** guarda **feature flags** e configurações, entregues à aplicação sem novo deploy (a Lambda lê pela **AppConfig extension**);
- as mudanças são liberadas com **deployment strategies** próprias (ex: linear, 20% a cada 6 minutos, com **bake time**);
- **validators** (JSON Schema ou Lambda) checam a configuração antes de liberá-la;
- um **alarme** do CloudWatch associado ao ambiente faz **rollback automático** da configuração.

> **Obs:** em qualquer estratégia em que as duas versões rodam ao mesmo tempo, o **banco de dados** precisa ser compatível com ambas. Mudanças de schema seguem o padrão **expand/contract** (ver [boas práticas](compute-and-load-balancing.md#boas-práticas-para-qualquer-estratégia)).

[↑ Índice](#índice)

### Dicas para a prova

- "Lambda: mandar 10% do tráfego para a versão nova por 5 minutos e reverter se houver erros" → **CodeDeploy** com **`LambdaCanary10Percent5Minutes`** + alarme (via **SAM `DeploymentPreference`**).
- "ECS: canary/blue-green com rollback automático e **testes antes da troca**" → **ECS blue/green nativo** com lifecycle hooks (ou CodeDeploy, em questões mais antigas).
- "EC2: atualizar o código **nas instâncias atuais**" → CodeDeploy **in-place**. "Sem alterar as instâncias existentes" → CodeDeploy **blue/green**.
- "Reverter automaticamente quando a **taxa de erros** subir" → **alarmes do CloudWatch** no deployment group (ou rollback triggers do CloudFormation, ou alarme do instance refresh).
- "Ativar uma funcionalidade para 10% dos usuários **sem novo deploy**" → **AppConfig feature flags** com deployment strategy.
- "Validar a configuração antes de liberar e reverter por alarme" → **AppConfig** com validators e alarme.
- "Canary em uma API REST sem mexer no backend" → **canary release** no stage do **API Gateway**.

[↑ Índice](#índice)

## AWS Systems Manager

### Contexto: operar uma frota inteira

O CloudFormation e os pipelines criam e atualizam a infraestrutura, mas ela precisa ser **operada** todos os dias: aplicar patches, rodar um comando em 500 servidores, coletar o inventário de software, dar acesso de shell, executar o mesmo procedimento de recuperação sempre do mesmo jeito. Fazer isso com SSH, servidor por servidor, não escala e não deixa auditoria.

O **AWS Systems Manager** (SSM) é o conjunto de ferramentas de **operação** da AWS. A base é o **managed node**:

- uma instância EC2, um servidor **on-premises**, uma VM de outra nuvem ou um dispositivo de borda com o **SSM Agent**;
- o agente faz conexões **de saída** (HTTPS 443) para o serviço: **não é preciso abrir portas** de entrada. Em subnets privadas, ele usa **NAT** ou **VPC interface endpoints** (`ssm`, `ssmmessages`, `ec2messages`);
- **EC2:** precisa de uma **instance profile** com a policy **`AmazonSSMManagedInstanceCore`**, ou da **Default Host Management Configuration** (DHMC), que dá a permissão a todas as instâncias da conta sem alterar as instance profiles;
- **on-premises:** registrado por **hybrid activation** (código e ID de ativação), aparecendo com o prefixo `mi-`.

> **Obs:** "a instância **não aparece** no Systems Manager" quase sempre é: **agente** parado ou ausente, falta a **role** (`AmazonSSMManagedInstanceCore`) ou falta **rede** até os endpoints do SSM.

**Ferramentas por área:**

| Área | Ferramentas |
|---|---|
| **Gestão de nós** | Fleet Manager, **Session Manager**, **Run Command**, **State Manager**, **Patch Manager**, Inventory, Distributor, Hybrid Activations |
| **Gestão de mudanças** | **Automation**, **Maintenance Windows**, **Change Calendar**, Change Manager, Documents |
| **Operações** | **OpsCenter**, Incident Manager, Explorer |
| **Dados de aplicação** | **Parameter Store** (ver [security.md](security.md#aws-systems-manager-ssm-parameter-store)), AppConfig |
| **Multi-conta** | **Quick Setup**, visão unificada de nós da organização (*delegated administrator*) |

![Diagrama Systems Manager - Managed nodes, SSM Agent e VPC endpoints](./img/aws-systems-manager/aws-systems-manager-01.png)

[↑ Índice](#índice)

### Automation e runbooks

Um **runbook** é um procedimento operacional escrito: "quando o disco encher, faça X, Y e Z". O **SSM Automation** transforma esse procedimento em **código executável**: um **documento** (YAML/JSON) com **passos** executados pelo serviço.

- **Documentos (SSM Documents):** a AWS fornece centenas prontos (prefixo `AWS-` e `AWSSupport-`), como `AWS-RestartEC2Instance`, `AWS-CreateImage`, `AWS-UpdateLinuxAmi`, `AWS-DisableIncomingSSHOnPort22`, `AWSSupport-TroubleshootSSH`. Você também cria os seus.
- **Ações dos passos:**
  - chamar **qualquer API** da AWS (`aws:executeAwsApi`);
  - rodar **scripts** Python ou PowerShell (`aws:executeScript`);
  - rodar comandos nas instâncias (`aws:runCommand`);
  - **esperar** um estado (`aws:waitForAwsResourceProperty`);
  - **desviar** o fluxo (`aws:branch`);
  - pedir **aprovação humana** (**`aws:approve`**);
  - invocar uma **Lambda** ou outra automação.
- **Rate control:** executar sobre muitos alvos (por tag ou resource group) com **`MaxConcurrency`** (quantos ao mesmo tempo) e **`MaxErrors`** (quantas falhas antes de parar).
- **Multi-conta e multi-Region:** uma execução central dispara a automação em várias contas e Regions (com roles nas contas de destino).
- **Gatilhos:** manual, **EventBridge** (alarme, evento do Health, finding), **remediação do AWS Config**, **State Manager**, **Maintenance Windows**, OpsCenter e o próprio CodePipeline.
- **Permissões:** a automação roda com a permissão de quem a iniciou ou com uma **assume role** (`AutomationAssumeRole`), o que permite delegar a execução de um procedimento privilegiado **sem dar a permissão** diretamente ao operador.

**Exemplo clássico: pipeline de golden AMI**

1. `AWS-UpdateLinuxAmi` (ou o **EC2 Image Builder**) lança uma instância da AMI base, aplica patches e instala o software;
2. cria a AMI nova e encerra a instância temporária;
3. grava o ID da AMI no **Parameter Store**;
4. o launch template e o instance refresh do ASG usam a AMI nova.

> **Obs:** para AMIs e imagens de container, o **EC2 Image Builder** é a resposta gerenciada: pipelines de imagem com receitas, testes, agenda, distribuição para contas e Regions e integração com o Inspector.

Os limites de segurança da remediação automática (concorrência, circuit breaker, aprovação, Change Calendar) estão em [monitoring.md](monitoring.md#remediação-com-limites-de-segurança).

[↑ Índice](#índice)

### Patch Manager

O **Patch Manager** automatiza a aplicação de **patches** do sistema operacional (e de alguns aplicativos) em managed nodes Linux, Windows e macOS.

- **Patch baseline:** as **regras** de quais patches aprovar:
  - por classificação e severidade (ex: `Security`, `Critical`);
  - com **auto-aprovação** após N dias do lançamento (dá tempo de testar);
  - com listas de patches **aprovados** e **rejeitados**;
  - a AWS fornece baselines padrão por SO, e você cria as suas.
- **Operações:** **`Scan`** (só verifica e reporta a conformidade) ou **`Install`** (instala e reinicia, se necessário). O documento usado é o **`AWS-RunPatchBaseline`**.
- **Como agendar:**
  - **Patch policies** do **Quick Setup** (a forma recomendada): uma configuração define baselines, agenda e alvos para **toda a organização**, várias contas e Regions;
  - ou **Maintenance Windows** com Run Command, usando **patch groups** (a tag `Patch Group`) para associar baselines a grupos de instâncias.
- **Conformidade:** o resultado aparece no **Compliance** do SSM, no **Explorer** e pode ir para o **Security Hub**. O inventário pode ser enviado a um bucket S3 (**resource data sync**) e consultado com o **Athena** em várias contas.
- **Integração com o Inspector:** finding de CVE → **EventBridge** → Patch Manager/Automation corrige → o Inspector reescaneia e fecha o finding.

**Boa prática para patches sem indisponibilidade:**

- aplicar primeiro em **dev**, depois em **produção** (auto-aprovação com atraso);
- em produção, usar **lotes** (`MaxConcurrency`) e janelas de manutenção, ou **substituir** as instâncias por uma **golden AMI** já atualizada (abordagem imutável, com instance refresh).

![Diagrama Systems Manager - Patch Manager com patch policy e baseline](./img/aws-systems-manager/aws-systems-manager-02.png)

[↑ Índice](#índice)

### Run Command, State Manager e Session Manager

- **Run Command:**
  - executa um **documento** (ex: `AWS-RunShellScript`, `AWS-RunPowerShellScript`) em **muitos nós ao mesmo tempo**, escolhidos por tag ou resource group;
  - tem **rate control** (`MaxConcurrency`, `MaxErrors`) e envia a saída para o **S3** ou o **CloudWatch Logs**;
  - é **sob demanda**, uma vez. Não há SSH nem portas abertas, e tudo fica no **CloudTrail**.
- **State Manager:**
  - mantém um **estado desejado** de forma **contínua** com **associations**: um documento + alvos + agenda (ex: "o CloudWatch Agent deve estar instalado e configurado", "o antivírus deve estar rodando");
  - aplica automaticamente em **instâncias novas** que entram nos alvos (ex: lançadas pelo ASG) e corrige quem sair do estado.
- **Session Manager:**
  - **shell interativo** (e *port forwarding*) pelo console ou pela CLI, **sem SSH**, **sem bastion** e **sem portas de entrada**;
  - acesso controlado por **IAM** (inclusive por tags das instâncias);
  - sessões **registradas** no **S3** e no **CloudWatch Logs**, e criptografadas com **KMS**. Ver [vpc.md](vpc.md#acesso-administrativo-bastion-host-e-alternativas).
- **Outras ferramentas:**
  - **Inventory:** coleta o software instalado, a configuração de rede, os arquivos e os serviços dos nós;
  - **Distributor:** empacota e distribui software (ex: agentes de terceiros);
  - **Fleet Manager:** a interface visual para administrar os nós (arquivos, processos, logs, usuários);
  - **Maintenance Windows:** **janelas de tempo** para tarefas disruptivas (patches, reinícios);
  - **Change Calendar:** calendários **OPEN/CLOSED** que **bloqueiam** automações, associations e maintenance windows em períodos de congelamento (ex: Black Friday).

| Ferramenta | Quando usar |
|---|---|
| **Run Command** | Executar algo **agora**, uma vez, em muitos nós |
| **State Manager** | Garantir um estado **continuamente**, inclusive em nós novos |
| **Automation** | Procedimento com **vários passos** e APIs da AWS (não só comandos no SO), com aprovação |
| **Maintenance Windows** | Agendar tarefas disruptivas em um **horário controlado** |
| **Session Manager** | Acesso **interativo** auditado |

[↑ Índice](#índice)

### Incident response

Quando algo dá errado, a resposta precisa ser **rápida e repetível**: avisar as pessoas certas, reunir o contexto e executar o procedimento conhecido.

- **OpsCenter:**
  - centraliza **OpsItems**: problemas operacionais criados automaticamente por **alarmes do CloudWatch**, **eventos do EventBridge**, findings do Security Hub, Config e outros;
  - cada OpsItem junta os **recursos afetados**, os eventos relacionados e os **runbooks sugeridos** (Automation), que podem ser executados direto dali;
  - agrega OpsItems de várias contas (com *delegated administrator*).
- **Incident Manager:**
  - gerencia **incidentes**: **response plans** (quem acionar, canal de chat, runbook a executar), **contatos** e **escalation plans** (paging por SMS, voz e e-mail, com escalonamento se ninguém responder), **timeline** do incidente e **análise pós-incidente**;
  - é acionado por **alarmes do CloudWatch** e **eventos do EventBridge**.
- **Fluxo típico:** alarme ou evento → **OpsItem/incidente** → runbook do **SSM Automation** (diagnóstico e correção) → notificação no chat (**Amazon Q Developer in chat applications**) → análise pós-incidente → melhoria do runbook.
- **Segurança:** para incidentes de **segurança**, a resposta envolve GuardDuty, Security Hub, Detective e o **AWS Security Incident Response** (ver [security.md](security.md)).

> **Obs:** o **Incident Manager** e o **Change Manager** **não aceitam clientes novos desde 7 de novembro de 2025** (modo de manutenção). Clientes existentes continuam usando. A AWS recomenda o **OpsCenter** para problemas operacionais e parceiros (PagerDuty, ServiceNow, Jira Service Management) para **paging** e escalonamento. Em questões, "Incident Manager" ainda pode aparecer como a resposta para escalation e response plans.

![Diagrama Systems Manager - Resposta a incidentes com OpsCenter e runbooks](./img/aws-systems-manager/aws-systems-manager-03.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Instância não aparece no Systems Manager" → **SSM Agent**, role **`AmazonSSMManagedInstanceCore`** (ou DHMC) e acesso aos endpoints (**VPC endpoints** ou NAT).
- "Gerenciar servidores **on-premises** com o SSM" → **hybrid activation**.
- "Aplicar patches em **todas as contas e Regions** da organização com menor esforço" → **Patch Manager** com **patch policy do Quick Setup**.
- "Aprovar patches de segurança automaticamente **7 dias** após o lançamento" → **patch baseline** com auto-aprovação.
- "Só verificar a conformidade de patches, sem instalar" → operação **`Scan`**.
- "Executar um script em centenas de instâncias **sem SSH**, 10% por vez" → **Run Command** com **`MaxConcurrency`**/**`MaxErrors`**.
- "Garantir que um agente **continue instalado**, inclusive em instâncias novas do ASG" → **State Manager** association.
- "Acesso de shell **auditado**, sem bastion e sem porta 22" → **Session Manager**.
- "Procedimento operacional com vários passos, APIs da AWS e **aprovação manual**" → **SSM Automation** com **`aws:approve`**.
- "Operador precisa executar um procedimento privilegiado **sem ter a permissão**" → Automation com **assume role**.
- "Bloquear automações e patches durante o **congelamento de mudanças**" → **Change Calendar**.
- "Pipeline de **golden AMI** com patches, testes e distribuição para contas" → **EC2 Image Builder** (ou `AWS-UpdateLinuxAmi`).
- "Centralizar problemas operacionais com runbooks sugeridos" → **OpsCenter**. "Response plans, paging e escalonamento" → **Incident Manager** (clientes existentes) ou parceiros.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Por necessidade

| Necessidade | Serviço |
|---|---|
| Infraestrutura declarativa nativa da AWS | [CloudFormation](#aws-cloudformation) |
| Infraestrutura em linguagem de programação, com reuso e testes | [CDK](#aws-cdk) |
| Aplicação serverless com canary integrado | [SAM](#aws-sam-e-aws-service-catalog) |
| Catálogo de ambientes aprovados para usuários sem permissão | [Service Catalog](#aws-sam-e-aws-service-catalog) |
| Validar e bloquear infraestrutura fora do padrão | [Policy as code](#policy-as-code) |
| Mesmo template em várias contas e Regions | [StackSets](#cloudformation-stacksets) |
| Orquestrar build, testes, aprovação e deploy | [CodePipeline + CodeBuild](#codepipeline-codebuild-codedeploy-e-codecommit) |
| Deploy em contas de dev, staging e prod | [Pipeline cross-account](#pipelines-cross-account-e-promoção-de-artefatos) |
| Vulnerabilidades no código, nas dependências e nas imagens | [Scan no pipeline](#scan-de-vulnerabilidades-no-pipeline) |
| Garantir que só artefatos aprovados rodem | [Assinatura de artefatos](#assinatura-de-artefatos) |
| Canary, linear e blue/green com rollback automático | [Estratégias de deploy](#estratégias-de-deploy) |
| Feature flags e configuração sem deploy | [AppConfig](#bluegreen-canary-linear-e-rolling) |
| Runbooks automatizados e remediação | [SSM Automation](#automation-e-runbooks) |
| Patches de SO na frota | [Patch Manager](#patch-manager) |
| Comandos, estado desejado e acesso sem SSH | [Run Command, State Manager, Session Manager](#run-command-state-manager-e-session-manager) |
| Problemas operacionais e incidentes | [OpsCenter e Incident Manager](#incident-response) |

[↑ Índice](#índice)

### Por cenário

| Pergunta do cenário | Solução |
|---|---|
| Prévia do que muda, rollback por alarme | [Change set, rollback triggers](#stacks-change-sets-e-drift) |
| Não apagar/substituir o banco da stack | [DeletionPolicy, stack policy, termination protection](#stacks-change-sets-e-drift) |
| Recursos alterados pelo console | [Drift detection](#stacks-change-sets-e-drift) |
| Compartilhar a VPC entre stacks, reutilizar componentes | [Cross-stack e nested stacks](#stacks-change-sets-e-drift) |
| Senha do banco sem expor no template | [Dynamic references](#segredos-em-templates) |
| Padrão de segurança em todos os recursos do CDK, bootstrap | [Aspects, cdk-nag, bootstrap](#constructs-synth-e-aspects) |
| Bloquear recurso não conforme no deploy | [CloudFormation Hooks](#validação-proativa-detectiva-e-preventiva) |
| Baseline automático em contas novas da OU | [StackSets service-managed](#cloudformation-stacksets) |
| Acesso negado ao artefato em outra conta | [CMK + bucket policy + roles](#pipelines-cross-account-e-promoção-de-artefatos) |
| CI externo sem access keys | [OIDC](#pipelines-cross-account-e-promoção-de-artefatos) |
| Lambda só executa código assinado | [Lambda code signing](#assinatura-de-artefatos) |
| 10% do tráfego para a versão nova e rollback por erros | [CodeDeploy canary / ECS blue/green](#bluegreen-canary-linear-e-rolling) |
| Script em centenas de instâncias, 10% por vez | [Run Command](#run-command-state-manager-e-session-manager) |
| Patches em todas as contas | [Patch policies](#patch-manager) |
| Procedimento com aprovação, congelamento de mudanças | [Automation e Change Calendar](#automation-e-runbooks) |

[↑ Índice](#índice)
