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
  - AWS Cost Optimization Hub
  - AWS Trusted Advisor
criado-em: 2026-12-01
atualizado-em: 2026-12-18
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, cost-optimization, finops, pricing, savings-plans, reserved-instances, spot, tagging, chargeback, showback, budgets, cost-anomaly-detection, compute-optimizer, rightsizing, cur]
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
> **Por que cai na prova:** na SAP-C03, custo é um **domínio próprio** (Domínio 3, 15%), e quase toda questão de arquitetura tem a expressão "**com o menor custo**" ou "**de forma mais econômica**" escondida no enunciado. A prova cobra:
>
> - escolher o **modelo de compra** certo para cada perfil de carga (task 3.1);
> - reduzir o custo de **rede** sem perder segurança nem disponibilidade (task 3.2);
> - dar **visibilidade** e **atribuir** o gasto a times, produtos e clientes em uma organização com dezenas de contas (task 3.3);
> - otimizar **storage** e **banco de dados** por padrão de acesso (task 3.4);
> - **detectar** e **conter** gastos inesperados antes que virem a fatura do mês.

## Índice

- **Fundamentos:** [Fundamentos de custo na AWS](#fundamentos-de-custo-na-aws)
- **Compra e dimensionamento:** [Opções de compra](#opções-de-compra) · [Rightsizing e escala](#rightsizing-e-escala)
- **Visibilidade:** [Tags e alocação de custos](#tags-e-alocação-de-custos) · [Relatórios, orçamentos e anomalias](#relatórios-orçamentos-e-anomalias)
- **Por camada:** [Custos de rede](#custos-de-rede) · [Custos de storage e banco de dados](#custos-de-storage-e-banco-de-dados) · [Custos de observabilidade](#custos-de-observabilidade)
- **Ver também:** [Opções de compra do EC2](compute-and-load-balancing.md#opções-de-compra) · [Custos de transferência de dados](vpc.md#custos-de-transferência-de-dados) · [Spot Instances & Spot Fleet](compute-and-load-balancing.md#spot-instances--spot-fleet) · [Amazon S3](storage.md#amazon-simple-storage-service-s3) · [Custo de bancos de dados](databases.md#custo-de-bancos-de-dados-compromissos) · [Custo do CloudFront](caching.md#custo-do-cloudfront) · [AWS Organizations](identity-and-federation.md#aws-organizations) · [Custo de cargas de IA](ai-ml.md#custo-de-cargas-de-ia)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Fundamentos de custo na AWS

### Contexto: pagar pelo que usa

No data center, o custo é decidido **uma vez**, na compra do hardware: depois disso, um servidor ocioso não custa nada a mais. Na nuvem, o custo é **variável** e decidido **o tempo todo**, por quem cria recursos: cada instância esquecida ligada, cada log sem retenção e cada GB que atravessa uma AZ aparece na fatura do mês seguinte.

Isso muda duas coisas:

- **Custo é uma decisão de arquitetura**, não só de compras. A escolha entre NAT Gateway e VPC endpoint, entre RDS e DynamoDB, entre Standard e Intelligent-Tiering, muda a fatura tanto quanto um desconto negociado.
- **Custo precisa de dono.** Sem tags, contas separadas e relatórios, ninguém sabe quem gastou o quê, e ninguém otimiza o que não enxerga.

O pilar **Cost Optimization** do Well-Architected resume a abordagem em cinco princípios:

- **Gestão financeira da nuvem** (*Cloud Financial Management*, ou **FinOps**): um time ou função responsável por custo, com processos e metas.
- **Modelo de consumo:** pagar só pelo que usa, desligando o que não está em uso (ex: ambientes de dev à noite e no fim de semana).
- **Medir a eficiência:** acompanhar o **custo por unidade de negócio** (custo por pedido, por usuário, por transação), e não só o total. Um gasto que cresce junto com a receita é saudável.
- **Parar de gastar com trabalho indiferenciado:** serviços gerenciados e serverless eliminam o custo de operar servidores, patches e capacidade ociosa.
- **Analisar e atribuir o gasto:** saber **quem** gastou, **onde** e **por quê**, para que cada time responda pelo próprio custo.

> **Paralelo com o Lambda:** no Lambda, o custo já nasce alinhado ao uso: sem requisições, a conta é zero. Grande parte da otimização de custo em EC2, RDS e containers é tentar **aproximar** esse comportamento: escalar até perto de zero, desligar fora do horário, escolher o tamanho certo e pagar menos pela parte do consumo que é constante.

[↑ Índice](#índice)

### O que gera custo

Quase toda linha da fatura se encaixa em uma destas categorias:

| Categoria | Como é cobrada | Exemplos |
|---|---|---|
| **Computação** | Tempo **ligado** (por segundo ou hora) ou **por execução** | EC2, RDS, ECS em EC2 (tempo); Lambda, Fargate (vCPU/memória × duração) |
| **Capacidade provisionada** | Por hora, **usada ou não** | IOPS do io2, RCU/WCU do DynamoDB provisionado, Provisioned Concurrency, ODCR |
| **Armazenamento** | GB/mês, por classe | S3, EBS (pelo **provisionado**, não pelo usado), snapshots, logs |
| **Requisições e operações** | Por milhão de requisições ou por GB processado | `PUT`/`GET` no S3, API Gateway, consultas do Athena, Logs Insights |
| **Transferência de dados** | Por GB, conforme a **origem e o destino** | Saída para a internet, entre AZs, entre Regions |
| **Componentes de rede** | Por hora + por GB processado | NAT Gateway, Transit Gateway, interface endpoints, load balancers, IPv4 público |
| **Licenças e suporte** | Por hora de instância ou percentual da fatura | Windows/SQL Server "license included", planos de suporte |

**Os desperdícios mais comuns** (e que a prova adora):

- instâncias de **dev/teste ligadas 24×7**;
- instâncias **superdimensionadas** (CPU média de 5%);
- **volumes EBS não anexados**, **snapshots** antigos e **Elastic IPs**/IPv4 públicos sem uso;
- **load balancers** e **NAT Gateways** em ambientes abandonados;
- **logs sem retenção** (o padrão do CloudWatch é nunca expirar);
- tráfego para S3/DynamoDB passando pelo **NAT Gateway** em vez de gateway endpoint;
- tráfego **entre AZs** desnecessário (ex: aplicação em uma AZ lendo o cache da outra);
- objetos em **S3 Standard** que ninguém lê há anos e **multipart uploads incompletos**;
- **versões antigas de engine** de banco cobrando **Extended Support** (RDS/Aurora).

[↑ Índice](#índice)

### Mapa dos serviços

| Pergunta | Serviço |
|---|---|
| Quanto gastei, onde, e como a tendência evolui? | **Cost Explorer** |
| Preciso dos dados de custo **linha a linha** para análise própria | **CUR 2.0 / Data Exports** + Athena / QuickSight |
| Me avise (ou aja) quando o gasto passar de um limite | **AWS Budgets** (+ budget actions) |
| Me avise quando o gasto fugir do **padrão** | **Cost Anomaly Detection** |
| Agrupar custos por time, produto, ambiente | **Cost allocation tags** + **Cost Categories** |
| Dividir o custo de um cluster ECS/EKS compartilhado | **Split cost allocation data** |
| Qual o tamanho certo das minhas instâncias, volumes e funções? | **Compute Optimizer** |
| Todas as recomendações de economia da organização em um lugar | **Cost Optimization Hub** |
| Recursos ociosos e boas práticas de custo | **Trusted Advisor** |
| Quanto comprometer em Savings Plans / RIs? | Recomendações do **Cost Explorer** / Cost Optimization Hub |
| Faturamento customizado (revenda, tarifas internas) | **AWS Billing Conductor** |
| Estimar o custo de uma arquitetura antes de construir | **AWS Pricing Calculator** |

[↑ Índice](#índice)

## Opções de compra

### On-Demand, Savings Plans e Reserved Instances

Os detalhes de cada modelo estão em [Opções de compra do EC2](compute-and-load-balancing.md#opções-de-compra). Aqui fica a visão de **arquiteto**: como combinar os modelos para a carga inteira, e não para uma instância.

A estratégia clássica divide o consumo em **camadas**:

1. **Base estável** (o consumo mínimo que roda 24×7 o ano todo) → **Savings Plans** (ou RIs).
2. **Variação previsível** (horário comercial, picos sazonais conhecidos) → **On-Demand** com **Auto Scaling** e **scheduled scaling**.
3. **Carga flexível e tolerante a interrupção** (batch, CI/CD, workers stateless) → **Spot**.
4. **Picos imprevisíveis** → **On-Demand**.

![Diagrama Cost Optimization - Modelo de compra por camada de consumo](./img/cost-optimization/cost-optimization-01.png)

**Savings Plans disponíveis:**

| Tipo | O que cobre | Prazo | Desconto máximo (aprox.) |
|---|---|---|---|
| **Compute Savings Plan** | EC2 (qualquer família, tamanho, Region, SO, tenancy), **Fargate** e **Lambda** | 1 ou 3 anos | ~66% |
| **EC2 Instance Savings Plan** | Uma **família** em uma **Region** (qualquer tamanho, SO e AZ) | 1 ou 3 anos | ~72% |
| **SageMaker Savings Plan** | Instâncias do SageMaker AI (qualquer família, tamanho, Region e componente) | 1 ou 3 anos | ~64% |
| **Database Savings Plans** | Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune, Keyspaces, Timestream e DMS, inclusive **serverless** | 1 ano | ~35% (ver [databases.md](databases.md#database-savings-plans--reservas)) |

**Reserved Instances** continuam existindo, e são a resposta quando:

- o serviço **não tem Savings Plan** próprio ou a carga é estável por 3 anos e o desconto maior compensa: **RDS/Aurora**, **ElastiCache**, **OpenSearch**, **Redshift**, **DynamoDB** (reserved capacity);
- é preciso **reservar capacidade** em uma AZ (**RI zonal**);
- a empresa quer **revender** o compromisso se mudar de ideia (**Standard RI** no **Reserved Instance Marketplace**).

**Como o desconto é aplicado em uma organização:**

- Na **consolidated billing** do AWS Organizations, o desconto de Savings Plans e RIs é **compartilhado** entre todas as contas por padrão: uma RI comprada na conta A cobre uma instância ociosa de desconto na conta B.
- A ordem de aplicação é: primeiro na **conta que comprou**, depois nas demais contas.
- O compartilhamento pode ser **desligado** por conta na conta de gerenciamento (ex: uma unidade de negócio que precisa manter o desconto só para si).
- Muitas empresas compram os compromissos de forma **centralizada** (em uma conta de FinOps ou na de gerenciamento) e deixam o desconto se espalhar pela organização.

**Como dimensionar o compromisso:**

- **Recomendações** do Cost Explorer (ou do Cost Optimization Hub) com base nos últimos 7, 30 ou 60 dias de uso.
- **Savings Plans Purchase Analyzer:** simula o efeito de um valor de compromisso antes de comprar.
- Cobrir a **base**, e não o pico: um compromisso que passa do consumo real é dinheiro pago por nada.
- **Rightsizing antes de comprar:** comprometer-se com instâncias superdimensionadas "trava" o desperdício por 1 ou 3 anos.
- Acompanhar os relatórios de **utilization** (quanto do compromisso está sendo usado) e **coverage** (quanto do consumo elegível está coberto).

> **Paralelo com o Lambda:** o **Compute Savings Plan** é o único jeito de ter desconto no Lambda, e ele "segue" a carga quando ela migra de EC2 para Fargate ou Lambda. Por isso, em empresas em **modernização**, ele é preferido ao EC2 Instance SP: o desconto não se perde no meio da migração.

[↑ Índice](#índice)

### Spot e Fargate Spot

O funcionamento do Spot (interrupções, Spot Fleet, EC2 Fleet, estratégias de alocação) está em [Spot Instances & Spot Fleet](compute-and-load-balancing.md#spot-instances--spot-fleet). O resumo para custo:

- **EC2 Spot:**
  - desconto de **até ~90%** sobre o On-Demand, sem compromisso;
  - a AWS pode **retomar** a instância com **2 minutos de aviso** (e um *rebalance recommendation* antes disso, quando o risco aumenta);
  - a melhor forma de usar é com **diversificação**: várias famílias, tamanhos e AZs no mesmo Auto Scaling group (**mixed instances policy**) ou EC2 Fleet;
  - a estratégia de alocação recomendada é **price-capacity-optimized**, que escolhe os pools com **menor risco de interrupção** e, entre eles, os mais baratos;
  - o **Spot placement score** indica em quais Regions/AZs um pedido Spot tem mais chance de ser atendido.
- **Fargate Spot:**
  - tasks do **ECS** em capacidade ociosa do Fargate com desconto de **até ~70%**;
  - a interrupção chega como **SIGTERM** com **2 minutos** de aviso (e um evento no EventBridge), e a aplicação precisa terminar o trabalho ou devolvê-lo à fila;
  - combinado com o Fargate normal por **capacity provider strategy**: `base` (tasks mínimas garantidas em Fargate) + `weight` (proporção entre Fargate e Fargate Spot). Ver [ECS: capacity providers](compute-and-load-balancing.md#onde-as-tasks-rodam-ec2-fargate-e-capacity-providers);
  - no **EKS**, o equivalente é usar nós **Spot** gerenciados pelo **Karpenter** ou por managed node groups.

**Quando usar Spot:**

| Combina com Spot | Não combina com Spot |
|---|---|
| Batch, ETL, big data (EMR, AWS Batch) | Banco de dados stateful sem replicação |
| CI/CD, testes, renderização | Aplicação com sessão em memória e sem tolerância a perda |
| Workers que consomem de uma **fila** (SQS) | Cargas que precisam de **capacidade garantida** em um horário |
| Containers **stateless** atrás de um load balancer | Jobs longos sem **checkpoint** |
| Treinamento de ML com **checkpoints** (SageMaker managed spot training) | Uma única instância crítica sem alternativa |

> **Obs:** Spot não exige que a aplicação seja **sem estado**, mas exige que ela tolere **perder uma instância** a qualquer momento. Com checkpoint no S3 e filas, quase qualquer processamento em lote vira candidato.

[↑ Índice](#índice)

### Reserva de capacidade

Descontos (Savings Plans, RIs regionais) **não garantem** que haverá instâncias disponíveis. Quando o problema é **ter a capacidade**, as opções são:

| Opção | O que garante | Custo | Quando usar |
|---|---|---|---|
| **On-Demand Capacity Reservation (ODCR)** | Capacidade de um tipo de instância em uma **AZ**, pelo tempo que quiser | Preço On-Demand enquanto existir, **usada ou não**. Recebe o desconto de Savings Plans e RIs regionais | DR, eventos (Black Friday), cargas críticas que não podem falhar ao escalar |
| **ODCR com data futura** | A mesma garantia, **a partir de uma data** (planejamento de eventos e migrações) | Compromisso mínimo de uso após a data de início | Evento conhecido com antecedência |
| **RI zonal** | Desconto **e** capacidade em uma AZ | Compromisso de 1 ou 3 anos | Carga estável de anos, em AZ fixa |
| **Capacity Blocks for ML** | Clusters de **GPU** por dias ou semanas, com data de início | Pago **antecipadamente** | Treinamento ou inferência de ML por período curto |
| **SageMaker training plans** | Capacidade de GPU reservada para jobs do SageMaker | Pago antecipadamente | Treinamentos planejados no SageMaker |

**Pontos de custo da reserva de capacidade:**

- Uma ODCR **sem uso** é dinheiro pago por nada: use **ODCR + Savings Plan** para ter garantia e desconto, e **cancele** as reservas fora do período necessário.
- Para **DR**, a ODCR na Region de recuperação é cara se ficar ativa o ano todo. A troca é entre **custo** e o **risco** de não conseguir subir as instâncias no momento do desastre (ver [disaster-recovery.md](disaster-recovery.md)).
- Reservas podem ser **compartilhadas** entre contas pelo **AWS RAM**, para que uma reserva central atenda várias contas.

[↑ Índice](#índice)

### Dicas para a prova

- "Uso estável 24×7, empresa **migrando** de EC2 para containers e Lambda" → **Compute Savings Plan**.
- "Uso estável de **uma família** de instância que não vai mudar, **máximo desconto**" → **EC2 Instance Savings Plan** (ou Standard RI).
- "Desconto em **RDS, ElastiCache, OpenSearch ou Redshift**" → **Reserved Instances/nodes** desses serviços (ou **Database Savings Plans** para bancos com mais flexibilidade).
- "Comprar RIs, mas poder **revender** se a necessidade mudar" → **Standard RI** + **RI Marketplace**. "Poder **trocar** de família" → **Convertible RI**.
- "Várias contas no Organizations, uma delas com RIs ociosas" → o desconto já é **compartilhado** pela consolidated billing (verifique se o compartilhamento não está desligado).
- "Processamento em lote, tolerante a falhas, **menor custo**" → **Spot** (com diversificação de tipos e AZs).
- "Tasks ECS stateless, reduzir custo mantendo um mínimo garantido" → **capacity provider** com `base` em **Fargate** e `weight` em **Fargate Spot**.
- "**Garantir** capacidade para um evento ou para DR em uma AZ" → **On-Demand Capacity Reservation** (combinada com Savings Plan para desconto).
- "GPUs para um treinamento de **duas semanas**" → **Capacity Blocks for ML**.
- "Comprar compromisso antes de ajustar o tamanho das instâncias" → **errado**: faça **rightsizing** primeiro.

[↑ Índice](#índice)

## Rightsizing e escala

### AWS Compute Optimizer

**Rightsizing** é ajustar o **tipo e o tamanho** do recurso ao uso real. É, em geral, a otimização com **maior retorno e menor risco**: uma instância com 5% de CPU média paga por 20 vezes a capacidade que usa.

O **AWS Compute Optimizer** analisa as métricas do CloudWatch com **machine learning** e recomenda configurações melhores:

- **Recursos analisados:**
  - **EC2** (tipo, tamanho, migração para **Graviton**) e **Auto Scaling groups**;
  - **EBS** (tipo, tamanho, IOPS e throughput: ex: gp2 → gp3, io1 → gp3);
  - **Lambda** (memória);
  - **ECS no Fargate** (CPU e memória das tasks);
  - **RDS e Aurora** (classe da instância e storage);
  - **licenças** de software comercial (ex: SQL Server Enterprise → Standard).
- **Classificação:** *over-provisioned*, *under-provisioned* ou *optimized*, com o **risco de desempenho** e a **economia estimada** de cada opção.
- **Recursos ociosos:** identifica recursos **sem uso** (instâncias, volumes, bancos) e recomenda pará-los ou apagá-los.
- **Período analisado:** **14 dias** por padrão. Com **enhanced infrastructure metrics** (pago), até **93 dias**, o que captura ciclos mensais e trimestrais.
- **Memória:** o EC2 não publica memória sozinho. Para recomendações que considerem memória, instale o **CloudWatch Agent** (ver [monitoring.md](monitoring.md#cloudwatch-agent)).
- **Preferências:** é possível definir margens (*headroom*) de CPU e memória, preferir ou excluir famílias e considerar o preço com os seus **descontos** aplicados.
- **Organizações:** ativado na conta de gerenciamento (ou em um **administrador delegado**), analisa **todas as contas** da organização.
- **Custo:** gratuito (exceto as enhanced infrastructure metrics).

> **Paralelo com o Lambda:** no Lambda, a memória define também a **CPU**. Mais memória pode **reduzir** o custo, porque a função termina mais rápido. O Compute Optimizer recomenda a memória da função, e a ferramenta open source **Lambda Power Tuning** (Step Functions que executam a função com várias memórias) mostra o ponto ótimo entre custo e latência.

[↑ Índice](#índice)

### Cost Optimization Hub e Trusted Advisor

- **AWS Cost Optimization Hub:**
  - **consolida** as recomendações de economia de **todas as contas e Regions** da organização em um painel único;
  - reúne rightsizing e recursos ociosos (do Compute Optimizer), **compras de Savings Plans e RIs**, migração para **Graviton** e upgrades (ex: gp2 → gp3);
  - calcula a economia **já considerando os seus descontos** e **sem contar duas vezes** a mesma economia (ex: não soma "apagar a instância" com "reduzir o tamanho da mesma instância");
  - permite **priorizar** por economia e esforço de implementação, e exportar as recomendações via **Data Exports**;
  - gratuito.
- **AWS Trusted Advisor:**
  - verificações de boas práticas em custo, segurança, desempenho, tolerância a falhas e quotas;
  - em custo: instâncias com **baixa utilização**, **load balancers ociosos**, **EBS subutilizados**, **Elastic IPs não associados**, RDS ociosos, recomendações de compra de RIs/Savings Plans;
  - o conjunto **completo** de verificações exige o plano de suporte **Business** ou superior;
  - os resultados podem gerar eventos no **EventBridge** para automatizar a limpeza.

[↑ Índice](#índice)

### Escala orientada a métricas e agendada

O segundo pilar do dimensionamento é **acompanhar a demanda**: ter capacidade para o pico só **durante** o pico. Os detalhes das políticas estão em [Políticas de escala](compute-and-load-balancing.md#políticas-de-escala).

- **Target tracking:** mantém uma métrica em um alvo (ex: CPU em 50%, requisições por target em 1.000). É a política mais simples e a recomendada na maioria dos casos.
- **Escala por métrica de negócio:** escalar pelo que realmente mede a carga, como o **backlog da fila por instância** (mensagens no SQS ÷ instâncias), em vez de CPU.
- **Scheduled scaling:** aumentar e reduzir a capacidade em **horários conhecidos** (ex: reduzir para zero às 20h e voltar às 7h nos ambientes de dev).
- **Predictive scaling:** usa o histórico para **prever** a demanda e escalar **antes** do pico, evitando superdimensionar "por segurança".
- **Desligar fora do horário:** para instâncias EC2 e RDS que não estão em um ASG, o **Instance Scheduler on AWS** (solução da AWS) ou **EventBridge Scheduler** + SSM/Lambda param e ligam os recursos por agenda. Um ambiente de dev ligado só em horário comercial (~50 h de 168 h por semana) custa **~70% menos**.
- **Escala a zero:** serviços que escalam até **zero** eliminam o custo ocioso: Lambda, Fargate com service auto scaling, **Aurora Serverless v2** (com pausa automática em 0 ACU), DynamoDB on-demand, Redshift Serverless.

**Outras alavancas de eficiência:**

- **Graviton (ARM):** instâncias com processador Graviton da AWS têm **melhor preço-desempenho** (até ~40%) que as equivalentes x86. Valem para EC2, Lambda (`arm64`, ~20% mais barato por GB-s), Fargate, RDS, Aurora, ElastiCache e OpenSearch. Exigem apenas que o código e as dependências rodem em ARM (linguagens interpretadas e Java costumam migrar sem mudanças).
- **Gerações novas:** famílias mais novas costumam ter preço igual ou menor com mais desempenho (ex: `m5` → `m7g`/`m7i`).
- **Step Functions Standard × Express:** o **Standard** cobra por **transição de estado**; o **Express** cobra por **requisições e duração**. Para workflows **curtos (até 5 min) e de alto volume** (ex: processar eventos de IoT), o Express pode custar uma fração do Standard. Ver [Standard vs. Express](service-communication.md#standard-vs-express).
- **Serverless × servidores:** tráfego **irregular ou baixo** → serverless (paga por uso). Tráfego **alto e constante** → contêineres ou EC2 com Savings Plans podem ficar mais baratos. Ver [Custo e quando o Lambda não é a melhor escolha](compute-and-load-balancing.md#custo-e-quando-o-lambda-não-é-a-melhor-escolha).

[↑ Índice](#índice)

### Dicas para a prova

- "Instâncias **superdimensionadas** em dezenas de contas, recomendações de tamanho" → **Compute Optimizer** ativado na organização.
- "Recomendação considerando **memória**" → **CloudWatch Agent** nas instâncias + Compute Optimizer.
- "Capturar ciclos **mensais** no rightsizing" → **enhanced infrastructure metrics** (93 dias).
- "Visão **única** das oportunidades de economia da organização, sem contar duas vezes" → **Cost Optimization Hub**.
- "Elastic IPs sem uso, load balancers ociosos" → **Trusted Advisor** (ou Cost Optimization Hub para recursos ociosos).
- "Ambientes de **dev/teste** ligados à noite e no fim de semana" → **Instance Scheduler** / scheduled scaling para desligar fora do horário.
- "Pico **diário previsível**, instâncias demoram a subir" → **predictive scaling** ou **scheduled scaling**.
- "Workers escalando por CPU, mas a fila cresce" → escalar pelo **backlog por instância** (target tracking em métrica custom).
- "Reduzir custo de computação **sem mudar a arquitetura**, aplicação em Java/Python" → migrar para **Graviton**.
- "Workflow de **milhões de execuções curtas por dia**" → Step Functions **Express**.

[↑ Índice](#índice)

## Tags e alocação de custos

### Contexto: quem gastou o quê

Com uma conta só e uma aplicação, a fatura responde tudo. Com **200 contas**, **40 times** e clusters **compartilhados**, a pergunta "quanto custa o produto X?" deixa de ter resposta óbvia. Sem essa resposta:

- ninguém se sente **dono** do gasto, e ninguém otimiza;
- não dá para calcular o **custo unitário** (custo por cliente, por pedido);
- não dá para **cobrar** internamente cada unidade de negócio.

A AWS oferece três camadas para atribuir custo, da mais forte para a mais flexível:

1. **Contas** (via AWS Organizations): o limite mais limpo. Tudo o que roda na conta `produto-x-prod` é do produto X, sem depender de ninguém lembrar de colocar tags. É a base de uma estratégia multi-conta.
2. **Tags:** rótulos chave-valor nos recursos (`CostCenter=1234`, `Project=checkout`, `Environment=prod`), para dividir o custo **dentro** de uma conta ou **atravessar** várias contas.
3. **Cost Categories:** **regras** que agrupam contas, tags e serviços em categorias de negócio (ex: "Unidade Varejo" = contas A, B e C + recursos com tag `BU=varejo` nas contas compartilhadas).

[↑ Índice](#índice)

### Estratégia de tags e cost allocation tags

**Tags** sozinhas não aparecem nos relatórios de custo: elas precisam ser **ativadas** como **cost allocation tags**.

- **Tipos de cost allocation tags:**
  - **user-defined:** criadas por você (ex: `CostCenter`, `Project`, `Owner`);
  - **AWS-generated:** criadas pela AWS, com o prefixo `aws:` (ex: `aws:createdBy`, que registra quem criou o recurso; `aws:cloudformation:stack-name`).
- **Ativação:** feita na **conta de gerenciamento** (payer) do Organizations, no console de Billing. Depois de ativada, a tag passa a aparecer no **Cost Explorer**, no **CUR** e no **Budgets**.
- **Não é retroativa por padrão:** a tag só aparece nos custos **a partir da ativação**, e pode levar até **24 horas**. É possível pedir um **backfill** de até 12 meses para tags recém-ativadas.
- **Recursos sem tag:** aparecem como "sem valor" (*No tag key*), e esse grupo é a medida da **qualidade** da estratégia de tags.
- **Nem tudo aceita tag:** alguns custos (ex: parte da transferência de dados, taxas de suporte) não são associados a recursos com tag. Esses custos são **compartilhados** e precisam ser **divididos** por regra (ver [Chargeback e showback](#chargeback-e-showback)).

**Boas práticas de estratégia:**

- Definir um **conjunto pequeno de tags obrigatórias** (ex: `CostCenter`, `Environment`, `Owner`, `Application`), com **nomes e valores padronizados** (`prod`, não `Prod`, `PROD` e `production`).
- **Tags são case-sensitive:** `CostCenter` e `costcenter` são chaves diferentes e aparecem separadas nos relatórios.
- **Aplicar tags por IaC** (CloudFormation, CDK, Terraform), com tags no nível da stack ou do provider, que são propagadas aos recursos.
- **Propagar tags** onde não é automático: ASG → instâncias (`PropagateAtLaunch`), ECS service/task definition → tasks (`propagateTags`), volumes e snapshots.
- **Corrigir em massa** com o **Tag Editor** (Resource Groups).

[↑ Índice](#índice)

### Aplicar tags por política

Uma estratégia de tags só funciona se for **obrigatória**. A AWS tem três mecanismos complementares, e a prova cobra a diferença entre eles (detalhes em [identity-and-federation.md](identity-and-federation.md#tag-policies) e [security.md](security.md#config-rules)):

| Mecanismo | O que faz | Limitação |
|---|---|---|
| **Tag policies** (Organizations) | **Padroniza** chaves e **valores permitidos** (ex: `Environment` só aceita `prod`, `stg`, `dev`) e capitalização. Com *enforcement*, **bloqueia** operações de tag com valores inválidos | **Não obriga** o recurso a ter a tag |
| **SCP** com `aws:RequestTag` / `aws:TagKeys` | **Nega** a criação de recursos **sem** a tag obrigatória (ex: `ec2:RunInstances` sem `CostCenter`) | Preventiva: não corrige o que já existe. Precisa de uma condição por serviço/ação |
| **AWS Config** (rule `required-tags`) | **Detecta** recursos existentes sem as tags e pode **remediar** (SSM Automation) | Detectivo: o recurso já foi criado |

**Combinação típica:**

1. **SCP** impede criar recursos sem `CostCenter`;
2. **tag policy** garante que o valor seja válido;
3. **Config** encontra o legado sem tag e dispara remediação ou alerta;
4. **IaC** aplica as tags por padrão, para que nada disso atrapalhe o time.

![Diagrama Cost Optimization - Tags obrigatórias com SCP, tag policy e AWS Config](./img/cost-optimization/cost-optimization-02.png)

Para recursos criados por serviços gerenciados (ex: um ENI criado pelo Lambda), use a tag **AWS-generated** `aws:createdBy` ou a conta como critério de atribuição.

[↑ Índice](#índice)

### Chargeback e showback

- **Showback:** **mostrar** a cada time quanto ele gastou (relatórios, dashboards), sem cobrar. Cria consciência de custo.
- **Chargeback:** **cobrar** internamente o gasto de cada unidade de negócio (o custo sai do orçamento do time). Exige dados **confiáveis** e regras de divisão aceitas por todos.

**AWS Cost Categories:**

- **regras** que mapeiam custos para categorias de negócio, com base em **conta**, **tag**, **serviço**, **charge type** ou **outra cost category** (hierarquias: Empresa → Unidade → Time);
- **split charges:** dividem um custo **compartilhado** (ex: a conta de rede com Transit Gateway e NAT, o plano de suporte, a conta de segurança) entre as categorias, de forma **proporcional** ao gasto de cada uma, **igual** ou por **percentual fixo**;
- aparecem como dimensão no **Cost Explorer**, no **Budgets**, no **CUR** e no **Cost Anomaly Detection**;
- valem a partir do mês da criação, com aplicação retroativa ao início do mês.

**Recursos compartilhados (o problema mais difícil):**

- **Clusters ECS e EKS compartilhados:** a instância EC2 do cluster tem **uma** tag, mas roda containers de **vários** times. O **split cost allocation data** divide o custo de cada instância entre as **tasks** (ECS) ou **pods** (EKS) de acordo com a CPU e a memória **reservadas ou usadas**, e o resultado aparece no **CUR** por task/pod, com as tags da task, do serviço, do namespace ou do cluster. Precisa ser **ativado** nas preferências do Cost Management.
- **Aplicações multi-tenant em pool:** o custo por cliente não está em nenhuma tag. A aplicação emite **métricas de consumo** por tenant (ex: EMF com `tenant_id`) e essas métricas são combinadas com o **CUR** no Athena para ratear o custo. Ver [multi-tenant](compute-and-load-balancing.md#noisy-neighbor-escala-e-custo-por-tenant).
- **IA generativa (tokens do Bedrock):** o custo é por **token**, por modelo. Para separar por aplicação ou time, crie **application inference profiles** com **tags**: cada aplicação chama o modelo pelo seu perfil, e o custo aparece separado no Cost Explorer e no CUR. Ver [Chargeback de tokens](ai-ml.md#chargeback-de-tokens).
- **Rede e segurança centralizadas:** custo de contas compartilhadas (Transit Gateway, inspeção, logs) rateado com **split charges** das Cost Categories.

**AWS Billing Conductor:** gera uma **fatura customizada** (*pro forma*) por grupo de contas, com **tarifas próprias** (ex: margem de revenda, preço interno sem os descontos de RIs que a central comprou). É a ferramenta de **revendedores** (parceiros) e de empresas que querem cobrar internamente com preços diferentes da fatura real.

> **Paralelo com o Lambda:** em uma conta serverless, quase todo custo é de **recursos com tag**: cada função, fila e tabela pode carregar `Application=checkout`. O problema dos recursos compartilhados aparece quando várias aplicações dividem a **mesma infraestrutura** (um cluster, um NAT, um Transit Gateway), e é isso que o split cost allocation data e os split charges resolvem.

[↑ Índice](#índice)

### Dicas para a prova

- "Atribuir custos por projeto **dentro** de uma conta" → **tags** ativadas como **cost allocation tags** (na conta de gerenciamento).
- "A tag foi criada, mas **não aparece** no Cost Explorer" → falta **ativar** como cost allocation tag (e aguardar até 24 h).
- "Saber **quem criou** cada recurso para atribuir o custo" → tag AWS-generated **`aws:createdBy`**.
- "**Impedir** a criação de recursos sem a tag `CostCenter`" → **SCP** com `aws:RequestTag`/`aws:TagKeys`.
- "Padronizar os **valores** das tags em toda a organização" → **tag policies**.
- "Encontrar recursos **existentes** sem tag e corrigir" → **AWS Config** `required-tags` + remediação (ou Tag Editor).
- "Agrupar contas e tags em **unidades de negócio** e dividir custos compartilhados" → **Cost Categories** com **split charges**.
- "Custo por **time** em um cluster **EKS/ECS compartilhado**" → **split cost allocation data**.
- "Custo de **tokens do Bedrock** por aplicação" → **application inference profiles** com tags.
- "Revenda com **margem** / fatura interna com tarifas próprias" → **AWS Billing Conductor**.
- "Isolamento de custo **mais forte** e sem depender de tags" → **contas separadas** por produto e ambiente.

[↑ Índice](#índice)

## Relatórios, orçamentos e anomalias

### Cost Explorer e Cost and Usage Report

**AWS Cost Explorer** é a ferramenta **interativa** de análise de custo:

- gráficos e tabelas de custo e uso por **serviço**, **conta**, **Region**, **tag**, **cost category**, **tipo de uso**, **operação** (ex: `NatGateway-Bytes`, `DataTransfer-Regional-Bytes`) e mais;
- histórico de **13 meses** (podendo chegar a 38 meses em granularidade mensal) e **previsão** (*forecast*) dos próximos meses;
- granularidade **mensal**, **diária** e, opcionalmente (pago), **horária e por recurso** nos últimos 14 dias;
- relatórios de **Savings Plans e RIs**: **utilization**, **coverage** e **recomendações de compra**;
- **API** para consultas programáticas (cobrada por requisição);
- na organização, a conta de gerenciamento vê **tudo**; as contas-membro veem os **próprios** custos (ou **billing views** customizadas, que dão a um time a visão de custo de um conjunto de contas sem acesso à conta de gerenciamento).

**CUR 2.0 e AWS Data Exports** são a fonte de dados **mais detalhada**:

- o **Cost and Usage Report (CUR)** traz **cada linha de cobrança**: recurso por recurso, hora a hora, com tags, cost categories, preço público, desconto aplicado (RIs, Savings Plans, créditos) e custo amortizado;
- hoje, o CUR é criado pelo **AWS Data Exports**, como **CUR 2.0**: um **esquema fixo**, com seleção de colunas por **SQL**, entregue no **S3** em **Parquet** ou CSV, atualizado várias vezes ao dia;
- o Data Exports também gera exportações no padrão aberto **FOCUS** (*FinOps Open Cost and Usage Specification*), para juntar custos de várias nuvens, e exportações das **recomendações** do Cost Optimization Hub;
- **arquitetura clássica de análise:**
  1. Data Exports entrega o CUR 2.0 no **S3** (conta de gerenciamento ou de FinOps);
  2. **Glue crawler** (ou o template do CloudFormation) cria a tabela;
  3. **Athena** consulta com SQL;
  4. **QuickSight** monta os dashboards (as **Cloud Intelligence Dashboards**, como o CUDOS, são o modelo pronto da AWS).

![Diagrama Cost Optimization - Cost Explorer e pipeline do CUR 2.0 com Athena e QuickSight](./img/cost-optimization/cost-optimization-03.png)

| | Cost Explorer | CUR 2.0 / Data Exports |
|---|---|---|
| Uso | Análise **interativa**, visual, pronta | Dados **brutos** para análise própria |
| Detalhe | Agregado (recurso só em 14 dias, opcional) | **Linha a linha**, por recurso e hora |
| Histórico | 13 meses (38 mensal) | Desde a criação do export (pode pedir backfill) |
| Consumo | Console e API | S3 → Athena, QuickSight, Redshift, ferramentas de FinOps |
| Melhor para | "Por que a conta subiu em março?" | Chargeback, custo unitário, dashboards customizados, junção com dados de negócio |

[↑ Índice](#índice)

### AWS Budgets

**AWS Budgets** define um **limite** e **avisa** (ou **age**) quando ele é atingido.

- **Tipos de budget:**
  - **custo** (ex: US$ 5.000/mês na conta de dev);
  - **uso** (ex: 1.000 horas de EC2, GB de transferência);
  - **utilização e coverage** de **Savings Plans** e **RIs** (ex: avisar se a utilização cair abaixo de 90%).
- **Escopo e filtros:** por conta, serviço, **tag**, **cost category**, Region etc. Pode ser **mensal**, trimestral, anual ou customizado.
- **Alertas:** sobre o valor **real** (*actual*) ou **previsto** (*forecasted*), por percentual ou valor absoluto. Notificações por **e-mail**, **SNS** ou **Amazon Q Developer in chat applications** (Slack, Chime, Teams).
- **Budget actions:** quando o limite é atingido, o Budgets pode **agir**:
  - aplicar uma **IAM policy** (ex: negar a criação de novos recursos) a usuários, grupos ou roles;
  - aplicar uma **SCP** a uma conta ou OU (via Organizations);
  - **parar instâncias EC2 ou RDS** específicas;
  - a ação pode ser **automática** ou exigir **aprovação**, e pode ser **revertida**.
- **Atualização:** os dados de custo do Budgets são atualizados algumas vezes por dia. Budgets **não são tempo real**: não servem para cortar um gasto em minutos.
- **Budgets como código:** criar budgets por conta automaticamente no **vending** de contas (Control Tower / Account Factory, CloudFormation StackSets).

> **Obs:** o Budgets **não bloqueia a cobrança**. Não existe "teto" que desliga a conta. O que existe é **alerta** + **budget action** (que nega permissões ou para instâncias), e o gasto que já aconteceu é cobrado.

[↑ Índice](#índice)

### AWS Cost Anomaly Detection

O Budgets avisa quando o gasto passa de um **limite fixo**. O **Cost Anomaly Detection** avisa quando o gasto **foge do padrão**, mesmo abaixo do limite: um serviço que custava US$ 20/dia e passou a custar US$ 400/dia não estoura um budget mensal de US$ 50.000, mas é um problema.

- **Como funciona:** **machine learning** sobre o histórico de custo, considerando sazonalidade e crescimento normal.
- **Monitores** (o que é observado):
  - **AWS services:** cada serviço da conta é avaliado separadamente;
  - **linked account:** contas específicas;
  - **cost category:** cada valor da categoria (ex: cada unidade de negócio);
  - **cost allocation tag:** cada valor da tag (ex: cada projeto).
- **Alert subscriptions:**
  - limite de alerta por **valor** ou **percentual** do impacto;
  - frequência **individual** (imediata, via **SNS**, que pode acionar Lambda, chat e EventBridge) ou **resumos diários/semanais** por e-mail.
- **Root cause analysis:** cada anomalia mostra as **causas prováveis** (serviço, conta, Region, tipo de uso).
- **Feedback:** você marca a anomalia como verdadeira ou falso positivo, e o modelo melhora.
- **Custo:** gratuito.

![Diagrama Cost Optimization - AWS Budgets vs. Cost Anomaly Detection](./img/cost-optimization/cost-optimization-04.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Analisar por que o custo subiu, por serviço e por tag" → **Cost Explorer**.
- "Dados de custo **detalhados por recurso**, consultados com **SQL**" → **CUR 2.0 (Data Exports)** no S3 + **Athena**.
- "Dashboards de custo customizados para os times" → **CUR** + Athena + **QuickSight** (Cloud Intelligence Dashboards).
- "Juntar custos de **várias nuvens** em um formato padrão" → export **FOCUS** do Data Exports.
- "Avisar quando a **previsão** do mês passar do orçamento" → **Budgets** com alerta **forecasted**.
- "**Impedir** que a conta de dev continue criando recursos ao estourar o orçamento" → **budget action** aplicando **SCP** ou **IAM policy** (ou parando instâncias).
- "Avisar se a **utilização** dos Savings Plans/RIs cair" → **Budgets** de **utilization**.
- "Detectar **gastos inesperados** sem definir limites manualmente" → **Cost Anomaly Detection**.
- "Notificar o time no **Slack** quando houver anomalia" → alert subscription **SNS** → Amazon Q Developer in chat applications.
- "Time precisa ver o custo das **suas contas** sem acessar a conta de gerenciamento" → **billing view** customizada (ou CUR filtrado e compartilhado).

[↑ Índice](#índice)

## Custos de rede

### Transferência de dados e conectividade privada

A tabela de preços, os exemplos numéricos e as comparações estão em [Custos de transferência de dados](vpc.md#custos-de-transferência-de-dados). As regras que a prova cobra:

![Diagrama Custos - Mapa de cobranças de transferência de dados](./img/data-transfer-cost/data-transfer-cost-01.png)

- **Entrada é grátis; saída é cara.** A saída para a internet (~US$ 0,09/GB) é o tráfego mais caro. **Entre Regions** (~US$ 0,02/GB) e **entre AZs** (~US$ 0,01/GB **em cada sentido**) também são cobrados. Na **mesma AZ** com **IP privado**, é grátis.
- **NAT Gateway cobra processamento por GB** (~US$ 0,045/GB). Tráfego para **S3 e DynamoDB** deve usar **gateway endpoints** (gratuitos). Para outros serviços com muito tráfego (ECR, CloudWatch Logs, SQS), **interface endpoints** saem mais baratos por GB que o NAT. Ver [NAT Gateway vs. VPC endpoints](vpc.md#nat-gateway-vs-vpc-endpoints).
- **Peering × Transit Gateway × PrivateLink:**
  - **VPC peering** não tem custo fixo nem de processamento: é o mais barato para **pares de VPCs com muito tráfego**;
  - **Transit Gateway** cobra por attachment/hora e **por GB processado**: vale pela **simplicidade** com muitas VPCs e conexões híbridas;
  - **PrivateLink** cobra por endpoint/hora por AZ e por GB: vale para expor **um serviço** a muitos consumidores;
  - **VPC sharing** (RAM) tem **custo zero** de rede entre contas, porque é a mesma VPC.

  ![Diagrama Custos - NAT Gateway vs. gateway endpoint vs. interface endpoint](./img/data-transfer-cost/data-transfer-cost-02.png)

  Ver [VPC Peering vs. Transit Gateway vs. PrivateLink](vpc.md#vpc-peering-vs-transit-gateway-vs-privatelink).
- **Híbrido:** a saída pelo **Direct Connect** (~US$ 0,02/GB) é bem mais barata que pela internet ou pela VPN. Para volumes altos e constantes, o DX se paga. Ver [Direct Connect vs. VPN vs. internet](vpc.md#direct-connect-vs-vpn-vs-internet).
- **IPv4 público:** todo IPv4 público é cobrado por hora (inclusive os associados a instâncias). Use IPs privados, load balancers e **IPv6** onde possível.
- **Arquitetura com atenção à AZ:**
  - manter aplicação, cache e banco na **mesma AZ** quando o tráfego entre eles é alto, sem abrir mão do Multi-AZ;
  - desativar o **cross-zone load balancing** do NLB quando o tráfego entre AZs pesar (no ALB, ele é sempre ativo e o tráfego entre AZs não é cobrado);
  - no EKS/ECS, usar **topology aware routing** para preferir endpoints da mesma AZ.
- **Replicação entre Regions** (S3 CRR, Aurora Global, DynamoDB global tables) paga transferência inter-Region: replique **só o necessário** (filtros por prefixo/tag no S3, por exemplo).

**Como encontrar o custo de rede:** no Cost Explorer, agrupe por **usage type** (`DataTransfer-Regional-Bytes`, `NatGateway-Bytes`, `DataTransfer-Out-Bytes`). Para saber **quem** gera o tráfego, use **VPC Flow Logs** (com `pkt-dst-aws-service` e `flow-direction`) consultados no Athena.

[↑ Índice](#índice)

### Entrega de conteúdo

O **CloudFront** é ao mesmo tempo uma ferramenta de desempenho **e** de custo. Detalhes em [Custo do CloudFront](caching.md#custo-do-cloudfront).

- **A transferência da origem AWS para o CloudFront é gratuita** (S3, ALB, EC2, API Gateway). A saída do CloudFront para a internet costuma ser **mais barata** que a saída direta do S3 ou do EC2.
- **Cache reduz origem:** cada requisição atendida pelo cache é uma requisição a menos no S3, no ALB, nas instâncias e no banco. Aumentar o **cache hit ratio** (cache key enxuta, TTLs adequados) reduz o custo de **toda** a stack.
- **Origin Shield:** uma camada extra de cache em uma Region na frente da origem. Reduz ainda mais as requisições à origem (importante para origens caras ou on-premises, e para vídeo), com um custo por requisição que passa por ele. Ver [Origin Shield](caching.md#arquitetura-edge-locations-regional-edge-caches-e-origin-shield).
- **Price classes:** excluir as edge locations das regiões mais caras do mundo quando o público está concentrado na América do Norte e na Europa.
- **Compressão** automática (gzip/Brotli): menos bytes transferidos.
- **Compromisso e planos fixos:** **CloudFront Security Savings Bundle** (desconto por compromisso mensal, com créditos de WAF) e **planos de preço fixo** (*flat-rate*), sem cobrança por excedente.
- **S3 Transfer Acceleration** é pago por GB: só vale quando o ganho de velocidade em uploads de longa distância justifica.

[↑ Índice](#índice)

### Dicas para a prova

- "Custo alto de **NAT Gateway**, instâncias privadas acessando S3" → **gateway endpoint** do S3 (e do DynamoDB).
- "Muito tráfego para **ECR/CloudWatch Logs** via NAT" → **interface endpoints**.
- "Duas VPCs trocando **dezenas de TB/mês**, já conectadas pelo Transit Gateway" → **VPC peering** entre elas (sem custo de processamento).
- "Várias contas precisando da mesma rede com **menor custo**" → **VPC sharing** (RAM).
- "Custo alto de **transferência entre AZs**" → manter tráfego intenso na mesma AZ, revisar cross-zone no NLB, topology aware routing; usar **IPs privados**.
- "Alto volume de dados para on-premises" → **Direct Connect** (saída mais barata que internet/VPN).
- "Reduzir a **saída para a internet** de conteúdo estático" → **CloudFront** (origem → CloudFront gratuito).
- "Origem sobrecarregada por requisições de várias edges" → **Origin Shield**.
- "Público só na América do Norte e Europa, reduzir custo do CloudFront" → **price class 100**.
- "Descobrir **qual aplicação** gera o tráfego caro" → **VPC Flow Logs** + Athena e usage types no Cost Explorer.

[↑ Índice](#índice)

## Custos de storage e banco de dados

### Storage

A regra geral de storage é **casar a classe com o padrão de acesso**: dados quentes em armazenamento rápido; dados frios em armazenamento barato; e dados mortos **apagados**.

**Amazon S3** (detalhes em [Lifecycle rules e Intelligent-Tiering](storage.md#lifecycle-rules-e-intelligent-tiering) e [Custo do S3](storage.md#custo-do-s3)):

- **Lifecycle rules** para padrões **previsíveis** (ex: logs → Standard-IA aos 30 dias → Glacier Flexible Retrieval aos 90 → Deep Archive aos 365 → expirar aos 7 anos).
- **Intelligent-Tiering** para padrões **desconhecidos ou variáveis**: move objeto por objeto, **sem taxa de recuperação**, com taxa de monitoramento por objeto (objetos < 128 KB não são monitorados).
- **Atenção às durações mínimas e aos objetos pequenos:**
  - Standard-IA e One Zone-IA cobram **30 dias** mínimos e **128 KB** mínimos por objeto;
  - Glacier Instant e Flexible Retrieval cobram **90 dias** mínimos; Deep Archive, **180 dias**;
  - mover **milhões de objetos pequenos** para classes frias pode **aumentar** o custo (taxa por transição + mínimo por objeto). Agrupe antes (ex: compactar em arquivos maiores).
- **Limpeza:** abortar **multipart uploads incompletos**, expirar **versões não atuais** e **delete markers** órfãos.
- **Visibilidade:** **S3 Storage Lens** (uso e atividade da organização inteira, buckets sem lifecycle, multipart incompletos) e **Storage Class Analysis** (quando mover para IA).
- **Requester Pays:** quem baixa paga a transferência e as requisições (datasets públicos ou de parceiros).

**Amazon EBS** (detalhes em [Monitoramento e custo do EBS](storage.md#monitoramento-e-custo)):

- **gp2 → gp3:** ~20% mais barato por GB, com IOPS e throughput **independentes do tamanho** (no gp2, para ter IOPS, era preciso aumentar o volume). Migração sem downtime com **Elastic Volumes**.
- **io1/io2 → gp3** quando os IOPS necessários cabem no gp3 (até 16.000 IOPS e 1.000 MiB/s; versões recentes passam disso).
- **st1/sc1** (HDD) para dados **sequenciais** grandes e frios (logs, big data).
- O EBS cobra pelo **provisionado**: um volume de 1 TB com 100 GB usados paga 1 TB. Rightsizing com o **Compute Optimizer**.
- Apagar **volumes não anexados** e **snapshots** sem uso; automatizar o ciclo de vida com o **Data Lifecycle Manager** (DLM).
- **EBS Snapshots Archive:** ~75% mais barato para snapshots de retenção longa (mínimo de 90 dias e restauração em 24 a 72 horas).

**Amazon EFS e FSx** (detalhes em [Classes de armazenamento e lifecycle do EFS](storage.md#classes-de-armazenamento-e-lifecycle)):

- **EFS lifecycle management:** move arquivos sem acesso para **Infrequent Access** e **Archive**, e de volta ao Standard quando acessados.
- **EFS One Zone:** ~47% mais barato quando não é preciso redundância entre AZs (dev, dados reconstruíveis).
- **Elastic throughput** no EFS para cargas com picos esporádicos, em vez de provisioned throughput ocioso.
- **FSx:** deduplicação e compressão (FSx for Windows, ONTAP), **SSD × HDD**, tiering do ONTAP para o capacity pool, e escolher **Single-AZ** quando o Multi-AZ não é exigido.

[↑ Índice](#índice)

### Banco de dados

Os descontos por compromisso (Database Savings Plans × RIs) estão em [Custo de bancos de dados: compromissos](databases.md#custo-de-bancos-de-dados-compromissos). As alavancas de **arquitetura**:

**DynamoDB** (detalhes em [Monitoramento e custo do DynamoDB](databases.md#monitoramento-e-custo-do-dynamodb)):

| Modo de capacidade | Como cobra | Quando usar |
|---|---|---|
| **On-demand** | Por requisição (leitura/escrita) | Tráfego **imprevisível**, novo, com picos ou muito ocioso. Escala a zero |
| **Provisioned + auto scaling** | Por hora de RCU/WCU provisionada | Tráfego **previsível** e constante. Pode ter **reserved capacity** (1 ou 3 anos) |

- A troca entre os modos é permitida periodicamente: comece em on-demand e migre para provisionado quando o padrão estiver conhecido.
- **Table class Standard-IA:** armazenamento ~60% mais barato, leituras e escritas mais caras. Para tabelas **grandes** e pouco acessadas (histórico de pedidos, logs).
- **TTL:** apaga itens expirados **sem custo** de escrita.
- **Leitura eventualmente consistente** custa metade da fortemente consistente.
- **Evitar Scan** e projetar nos GSIs só os atributos necessários.

**RDS e Aurora** (detalhes em [Monitoramento e custo do RDS](databases.md#monitoramento-e-custo-do-rds) e [Aurora](databases.md#segurança-monitoramento-e-custo-do-aurora)):

- **Aurora Standard × I/O-Optimized:**
  - **Standard:** preço menor de instância e storage + cobrança **por I/O**;
  - **I/O-Optimized:** **sem cobrança de I/O**, com instância e storage mais caros;
  - regra prática: se o **I/O passa de ~25%** do custo do Aurora, o **I/O-Optimized** sai mais barato. A troca é feita a cada 30 dias.
- **Aurora Serverless v2:** escala em ACUs conforme a carga, e pode **pausar em 0 ACU** quando ocioso. Ideal para dev/teste, cargas intermitentes e multi-tenant com muitos bancos pequenos. Para carga **constante** e alta, instâncias provisionadas com RI costumam ser mais baratas.
- **RDS parado:** uma instância RDS pode ficar **parada por até 7 dias**, e depois é religada automaticamente. Para ambientes ociosos por mais tempo, **snapshot + delete** ou Aurora Serverless v2.
- **Graviton** nas instâncias de banco, e **réplicas de leitura** dimensionadas pela carga real.
- **Extended Support:** versões de engine fora do suporte padrão (ex: MySQL e PostgreSQL antigos) passam a ter **cobrança adicional** por vCPU/hora. **Upgrade** de versão é otimização de custo.
- **Licenças:** BYOL ou migração de engine comercial (Oracle, SQL Server) para **Aurora PostgreSQL/MySQL** elimina o custo de licença (com o **DMS** e o **Schema Conversion**).
- **Storage:** gp3 nas instâncias RDS; **Aurora** cobra pelo usado (sem provisionar).

**Outros:**

- **ElastiCache Serverless** para cargas variáveis; **data tiering** (nós r6gd) para datasets grandes com parte fria em SSD.
- **Redshift:** **pausar e retomar** clusters provisionados fora do horário, **Redshift Serverless** para uso esporádico, **Spectrum** para consultar dados frios no S3 sem carregá-los.
- **Cache na frente do banco:** um ElastiCache ou DAX bem usado pode permitir uma instância de banco **menor** (ver [caching.md](caching.md)).

[↑ Índice](#índice)

### Backup

- **Backups incrementais:** snapshots de EBS, RDS e AWS Backup copiam só os **blocos alterados**, mas o histórico acumula. **Retenção** definida em todo backup plan.
- **AWS Backup:**
  - **backup plans** com **lifecycle**: mover os recovery points para **cold storage** (EBS, EFS, DynamoDB, entre outros) depois de N dias, com mínimo de **90 dias** no cold storage;
  - **expirar** os recovery points automaticamente;
  - **backup policies** do Organizations para aplicar a mesma regra em todas as contas.

  Ver [AWS Backup](disaster-recovery.md#aws-backup).
- **Cópias entre Regions e contas:** pagam transferência e armazenamento em dobro. Copie só o que o **RPO/RTO** e o compliance exigem.
- **EBS Snapshots Archive** e **DLM** para snapshots fora do AWS Backup.
- **Recycle Bin:** protege contra exclusão acidental de snapshots e AMIs, mas o snapshot na lixeira **continua cobrando** durante a retenção.
- **AMIs antigas:** a AMI não cobra, mas os **snapshots** por trás dela sim. Deregistre AMIs sem uso e apague os snapshots.
- **Estratégia de DR e custo:** backup and restore < pilot light < warm standby < multi-site ativo-ativo. Ver [Comparação: RTO, RPO e custo](disaster-recovery.md#comparação-rto-rpo-e-custo).

[↑ Índice](#índice)

### Dicas para a prova

- "Padrão de acesso ao S3 **desconhecido**, reduzir custo sem impacto" → **S3 Intelligent-Tiering**.
- "Logs acessados só nos primeiros 30 dias, guardar 7 anos" → **lifecycle**: Standard → IA → Glacier/Deep Archive → expirar.
- "Custo do S3 aumentando sem objetos novos visíveis" → **multipart uploads incompletos** ou **versões antigas**: regras de lifecycle.
- "Visibilidade de uso do S3 em **toda a organização**" → **S3 Storage Lens**.
- "Reduzir o custo de volumes EBS **sem downtime**" → **gp2 → gp3** com Elastic Volumes.
- "Snapshots guardados por anos para compliance" → **EBS Snapshots Archive** (ou cold storage do AWS Backup).
- "File system compartilhado de dev, sem necessidade de multi-AZ" → **EFS One Zone** + lifecycle para IA.
- "Tabela DynamoDB com tráfego **imprevisível**" → **on-demand**. "Tráfego **estável**" → provisioned + auto scaling + **reserved capacity**.
- "Tabela DynamoDB **grande e pouco acessada**" → table class **Standard-IA**.
- "Aurora com **custo de I/O** alto e imprevisível" → **Aurora I/O-Optimized**.
- "Banco de dev usado poucas horas por dia" → **Aurora Serverless v2** (pausa em 0 ACU).
- "Cobrança de **Extended Support** no RDS" → **upgrade** da versão da engine.
- "Eliminar custo de **licença Oracle/SQL Server**" → migrar para **Aurora** com DMS + Schema Conversion.
- "Backups mantidos por 1 ano com menor custo" → AWS Backup com lifecycle para **cold storage**.

[↑ Índice](#índice)

## Custos de observabilidade

### Logs, métricas e retenção

Em ambientes grandes, a observabilidade pode crescer mais rápido que a própria aplicação. As técnicas completas estão em [Observabilidade com custo controlado](monitoring.md#observabilidade-com-custo-controlado). O resumo:

- **Retenção em todo log group:** o padrão do CloudWatch Logs é **nunca expirar**. Aplicar retenção por **política** (Config rule + remediação) em todas as contas.
- **Classe Infrequent Access** para logs pouco consultados (ingestão mais barata, sem metric filters nem subscriptions).
- **Arquivamento em camadas:** dias ou semanas no CloudWatch; histórico longo no **S3** (via Firehose), com lifecycle para **Glacier** e consulta com **Athena**.
- **Filtrar na origem:** nível de log adequado (INFO, não DEBUG, em produção), filtros no CloudWatch Agent/Fluent Bit, sem payloads inteiros.
- **Métricas custom:** evitar dimensões de **alta cardinalidade** (ID de usuário, ID de requisição): cada combinação é uma métrica cobrada. Usar **EMF** para gerar métricas a partir de logs estruturados.
- **Resolução:** detailed monitoring e high-resolution só onde o alarme precisa reagir rápido.
- **Traces:** **sampling** no X-Ray/OpenTelemetry.
- **Consultas:** restringir intervalo e log groups no Logs Insights.
- **Outras fontes de custo "invisíveis":** **CloudTrail** (trilhas adicionais e data events), **AWS Config** (cada item de configuração registrado: limitar os tipos de recurso ou usar gravação **periódica** em vez de contínua em recursos que mudam muito), **VPC Flow Logs** (enviar ao S3 em Parquet é mais barato que ao CloudWatch Logs) e **GuardDuty** (custo cresce com o volume de logs analisados).
- **Visibilidade:** agrupar o custo do CloudWatch no Cost Explorer por **usage type** e **operação** (ex: `DataProcessing-Bytes` para ingestão de logs) para achar o log group ou a métrica responsável.

**Dicas para a prova:**

- "Custo de **CloudWatch Logs** crescendo sem controle" → **retenção** + **Infrequent Access** + arquivamento no **S3**.
- "Custo de **métricas custom** explodiu" → reduzir **cardinalidade** de dimensões; **EMF**.
- "Custo do **AWS Config** alto por recursos que mudam muito" → limitar os tipos registrados ou usar **gravação periódica**.
- "Flow logs com menor custo para análise" → destino **S3** em **Parquet** + **Athena**.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada tema.

### Por necessidade

| Necessidade | Serviço |
|---|---|
| Desconto em computação flexível entre EC2, Fargate e Lambda | [Compute Savings Plan](#on-demand-savings-plans-e-reserved-instances) |
| Maior desconto em uma família de EC2 fixa | [EC2 Instance Savings Plan / Standard RI](#on-demand-savings-plans-e-reserved-instances) |
| Desconto em RDS, ElastiCache, OpenSearch, Redshift | [Reserved Instances/nodes ou Database Savings Plans](#on-demand-savings-plans-e-reserved-instances) |
| Carga tolerante a interrupção com o menor custo | [Spot e Fargate Spot](#spot-e-fargate-spot) |
| Garantir capacidade em uma AZ | [On-Demand Capacity Reservation](#reserva-de-capacidade) |
| GPUs por dias ou semanas | [Capacity Blocks for ML](#reserva-de-capacidade) |
| Recomendações de tamanho (EC2, EBS, Lambda, Fargate, RDS) | [Compute Optimizer](#aws-compute-optimizer) |
| Todas as recomendações de economia em um painel | [Cost Optimization Hub](#cost-optimization-hub-e-trusted-advisor) |
| Recursos ociosos e verificações de custo | [Trusted Advisor](#cost-optimization-hub-e-trusted-advisor) |
| Desligar ambientes fora do horário, escalar com a demanda | [Escala orientada a métricas e agendada](#escala-orientada-a-métricas-e-agendada) |
| Atribuir custo por projeto/time | [Cost allocation tags](#estratégia-de-tags-e-cost-allocation-tags) |
| Obrigar e padronizar tags | [SCP, tag policies e Config](#aplicar-tags-por-política) |
| Unidades de negócio e rateio de custos compartilhados | [Cost Categories e split charges](#chargeback-e-showback) |
| Custo por task/pod em cluster compartilhado | [Split cost allocation data](#chargeback-e-showback) |
| Fatura customizada com tarifas próprias | [Billing Conductor](#chargeback-e-showback) |
| Análise visual e previsão de custos | [Cost Explorer](#cost-explorer-e-cost-and-usage-report) |
| Dados linha a linha para SQL e dashboards | [CUR 2.0 / Data Exports](#cost-explorer-e-cost-and-usage-report) |
| Alertar ou agir ao atingir um limite | [AWS Budgets](#aws-budgets) |
| Detectar gasto fora do padrão | [Cost Anomaly Detection](#aws-cost-anomaly-detection) |
| Reduzir custo de NAT, tráfego entre AZs e Regions | [Custos de rede](#transferência-de-dados-e-conectividade-privada) |
| Reduzir saída para a internet | [CloudFront](#entrega-de-conteúdo) |
| Classes e ciclo de vida de S3, EBS, EFS | [Storage](#storage) |
| Modo de capacidade e engine de banco mais baratos | [Banco de dados](#banco-de-dados) |
| Retenção de backups com menor custo | [Backup](#backup) |
| Custo de logs, métricas e traces | [Custos de observabilidade](#logs-métricas-e-retenção) |

[↑ Índice](#índice)

### Por cenário

| Pergunta do cenário | Solução |
|---|---|
| Uso estável, empresa migrando para containers e serverless | [Compute Savings Plan](#on-demand-savings-plans-e-reserved-instances) |
| RIs ociosas em uma conta, outras contas sem desconto | [Compartilhamento na consolidated billing](#on-demand-savings-plans-e-reserved-instances) |
| Revender compromisso não usado | [Standard RI + Marketplace](#on-demand-savings-plans-e-reserved-instances) |
| Batch, CI/CD, workers de fila com menor custo | [Spot com diversificação](#spot-e-fargate-spot) |
| Tasks ECS com mínimo garantido e o resto barato | [Capacity provider Fargate + Fargate Spot](#spot-e-fargate-spot) |
| Evento ou DR que não pode falhar por falta de capacidade | [ODCR + Savings Plan](#reserva-de-capacidade) |
| Instâncias com CPU média de 5% | [Rightsizing com Compute Optimizer](#aws-compute-optimizer) |
| Dev/teste ligados 24×7 | [Instance Scheduler / scheduled scaling](#escala-orientada-a-métricas-e-agendada) |
| Reduzir custo de computação sem reescrever | [Graviton](#escala-orientada-a-métricas-e-agendada) |
| Milhões de workflows curtos por dia | [Step Functions Express](#escala-orientada-a-métricas-e-agendada) |
| Tag criada, mas não aparece nos relatórios | [Ativar cost allocation tag](#estratégia-de-tags-e-cost-allocation-tags) |
| Impedir recursos sem tag | [SCP com `aws:RequestTag`](#aplicar-tags-por-política) |
| Custo por time em EKS compartilhado | [Split cost allocation data](#chargeback-e-showback) |
| Custo de tokens do Bedrock por aplicação | [Application inference profiles](#chargeback-e-showback) |
| Dividir custo da conta de rede entre as unidades | [Cost Categories com split charges](#chargeback-e-showback) |
| Dashboards de custo com SQL e dados de negócio | [CUR 2.0 + Athena + QuickSight](#cost-explorer-e-cost-and-usage-report) |
| Bloquear novos recursos ao estourar o orçamento | [Budget actions](#aws-budgets) |
| Pico inesperado de gasto em um serviço | [Cost Anomaly Detection](#aws-cost-anomaly-detection) |
| Custo alto de NAT para S3/DynamoDB | [Gateway endpoints](#transferência-de-dados-e-conectividade-privada) |
| Duas VPCs com muito tráfego pelo Transit Gateway | [VPC peering](#transferência-de-dados-e-conectividade-privada) |
| Saída para a internet cara em conteúdo estático | [CloudFront](#entrega-de-conteúdo) |
| Padrão de acesso ao S3 desconhecido | [Intelligent-Tiering](#storage) |
| Volumes gp2 caros | [gp3](#storage) |
| Aurora com I/O alto | [I/O-Optimized](#banco-de-dados) |
| DynamoDB com tráfego imprevisível ou estável | [On-demand × provisioned](#banco-de-dados) |
| Backups longos caros | [Cold storage do AWS Backup / Snapshots Archive](#backup) |
| CloudWatch Logs caro | [Retenção, Infrequent Access, S3](#logs-métricas-e-retenção) |

[↑ Índice](#índice)
