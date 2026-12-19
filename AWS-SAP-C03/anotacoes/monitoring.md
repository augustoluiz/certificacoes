---
titulo: Monitoring
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - Amazon CloudWatch (Metrics, Alarms, Dashboards)
  - Amazon CloudWatch Logs
  - CloudWatch Agent
  - CloudWatch Synthetics
  - CloudWatch Insights e Application Signals
  - AWS X-Ray
  - Amazon EventBridge
  - AWS Health
  - Monitoramento de IA/ML (Bedrock, AgentCore, SageMaker Model Monitor)
criado-em: 2026-11-30
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, monitoring, observability, cloudwatch, metrics, alarms, dashboards, logs, log-aggregation, cloudwatch-agent, synthetics, application-signals, x-ray, tracing, opentelemetry, eventbridge, aws-health, multi-account]
---

# Monitoring

> **Escopo:** observabilidade na AWS:
>
> - métricas, alarmes e dashboards (CloudWatch);
> - logs, metric filters, Logs Insights, export e subscriptions (CloudWatch Logs);
> - coleta em servidores (CloudWatch Agent com Systems Manager);
> - testes sintéticos (Synthetics) e a família de Insights (Container, Lambda, Application Signals, RUM);
> - rastreamento distribuído (X-Ray e OpenTelemetry);
> - reação a eventos (EventBridge) e eventos da própria AWS (AWS Health);
> - arquiteturas de monitoramento **multi-conta**.
>
> **Por que cai na prova:** a SAP-C03 cobra o desenho de soluções **operáveis**:
>
> - **detectar problemas** antes do cliente (alarmes, canaries);
> - **reagir automaticamente** (alarme → Auto Scaling, recover, Lambda; EventBridge → remediação);
> - **centralizar logs e métricas** de dezenas de contas (subscriptions, cross-account observability, centralização de logs);
> - **achar o gargalo** em microsserviços (X-Ray);
> - coletar o que o CloudWatch **não mede sozinho** (memória e disco com o agent);
> - responder a **eventos da AWS** que afetam a conta (AWS Health).

## Índice

- **Fundamentos:** [Fundamentos de observabilidade](#fundamentos-de-observabilidade)
- **CloudWatch:** [Métricas](#amazon-cloudwatch-métricas) · [Alarmes](#amazon-cloudwatch-alarmes) · [Dashboards](#amazon-cloudwatch-dashboards) · [Logs](#amazon-cloudwatch-logs) · [CloudWatch Agent](#cloudwatch-agent) · [Synthetics](#cloudwatch-synthetics) · [Insights e Application Signals](#cloudwatch-insights-e-application-signals)
- **Rastreamento e eventos:** [AWS X-Ray](#aws-x-ray) · [EventBridge para monitoramento](#eventbridge-para-monitoramento) · [AWS Health](#aws-health)
- **Arquitetura:** [Monitoramento multi-conta](#monitoramento-multi-conta) · [Remediação com limites de segurança](#remediação-com-limites-de-segurança)
- **Cargas específicas e custo:** [Monitoramento de IA e ML](#monitoramento-de-cargas-de-ia-e-ml) · [Observabilidade com custo controlado](#observabilidade-com-custo-controlado)
- **Ver também:** [Amazon EventBridge](service-communication.md#amazon-eventbridge) · [AWS CloudTrail](security.md#aws-cloudtrail) · [AWS Config](security.md#aws-config) · [Amazon GuardDuty](security.md#amazon-guardduty) · [AWS Security Hub](security.md#aws-security-hub) · [VPC Flow Logs](vpc.md#vpc-flow-logs) · [Amazon Data Firehose](data-engineering.md#amazon-data-firehose) · [Amazon Athena](data-engineering.md#amazon-athena) · [Amazon OpenSearch Service](databases.md#amazon-opensearch-service)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** [visão geral dos temas no NotebookLM](https://notebooklm.link.google/wpS0vXCgRNXG) (requer login no Google).

## Fundamentos de observabilidade

### Contexto: monitorar e observar

Uma aplicação em produção precisa responder a perguntas o tempo todo:

- está funcionando?
- está lenta?
- quantos erros está gerando?
- o que aconteceu às 3h da manhã?

Em uma Lambda isolada, o console mostra invocações, erros e logs, e isso basta. Em uma arquitetura com dezenas de serviços, várias contas e milhares de instâncias, as respostas exigem coletar sinais de todos os componentes e cruzá-los.

Dois termos aparecem muito:

- **Monitoramento:** acompanhar **indicadores conhecidos** e avisar quando saem do normal (CPU acima de 80%, taxa de erro acima de 1%). Responde a perguntas que você **já sabia** que ia fazer.
- **Observabilidade:** a capacidade de entender **o estado interno** do sistema a partir dos sinais que ele emite, inclusive para **problemas novos**, que ninguém previu. Depende de ter sinais ricos e de poder cruzá-los.

Esses sinais são chamados de **telemetria** e costumam ser divididos em quatro tipos:

- **Métricas:** valores numéricos ao longo do tempo (CPU, requisições por minuto, latência). São baratas, agregáveis e ideais para **alarmes** e **dashboards**.
- **Logs:** registros de texto (ou JSON) de cada coisa que aconteceu. São detalhados e servem para **investigar**.
- **Traces:** o caminho de **uma requisição** atravessando vários serviços, com o tempo de cada trecho. Mostram **onde** está o problema em sistemas distribuídos.
- **Eventos:** mudanças de estado e ações (uma instância parou, alguém apagou um bucket, a AWS agendou uma manutenção). Servem para **reagir** e **auditar**.

![Diagrama Monitoring - Métricas, logs, traces e eventos](./img/monitoring/monitoring-01.png)

[↑ Índice](#índice)

### Conceitos que aparecem nas questões

- **Resolução e granularidade:** de quanto em quanto tempo um valor é coletado (1 s, 1 min, 5 min). Resolução maior detecta picos curtos, mas custa mais.
- **Estatísticas e percentis:**
  - a **média** esconde problemas: com 99 requisições de 100 ms e uma de 10 s, a média é ~200 ms, mas um cliente esperou 10 s;
  - o **p99** (percentil 99) é o valor abaixo do qual ficam 99% das requisições. É a métrica certa para **latência**.
- **SLI, SLO e SLA:**
  - o **SLI** (*indicator*) é o que se mede (ex: % de requisições com sucesso em menos de 300 ms);
  - o **SLO** (*objective*) é a meta interna (ex: 99,9% no mês);
  - o **SLA** (*agreement*) é o compromisso contratual com o cliente.
- **Alarme com base em sintoma vs. causa:** alertar quando o **cliente** é afetado (erros, latência) gera menos ruído do que alertar por cada causa possível (CPU, memória).
- **Push vs. pull:** no **push**, a aplicação ou o agente **envia** a telemetria (é o modelo do CloudWatch). No **pull**, o coletor **busca** os dados periodicamente (é o modelo do Prometheus).
- **OpenTelemetry (OTel):** o padrão aberto e neutro de fornecedor para instrumentar aplicações e coletar métricas, logs e traces. A AWS mantém a sua distribuição, o **ADOT** (*AWS Distro for OpenTelemetry*), e está migrando a instrumentação do X-Ray para o OTel.

[↑ Índice](#índice)

### Mapa dos serviços

| Pergunta | Serviço |
|---|---|
| Os recursos e a aplicação estão saudáveis? Alertar e escalar | **CloudWatch Metrics + Alarms** |
| O que aconteceu? Buscar e analisar logs | **CloudWatch Logs** (Logs Insights), OpenSearch, Athena |
| Memória, disco e logs de arquivos em EC2 ou on-premises | **CloudWatch Agent** |
| O site ou a API está respondendo para o usuário? | **CloudWatch Synthetics**, RUM |
| Onde está a lentidão entre os microsserviços? | **X-Ray** / Application Signals |
| Reagir a mudanças de estado e a chamadas de API | **EventBridge** (+ CloudTrail) |
| A AWS tem um problema ou manutenção que me afeta? | **AWS Health** |
| Quem fez o quê na conta? | **CloudTrail** (ver [security.md](security.md#aws-cloudtrail)) |
| A configuração dos recursos está conforme? | **AWS Config** (ver [security.md](security.md#aws-config)) |
| Prometheus e Grafana gerenciados | **Amazon Managed Service for Prometheus** e **Amazon Managed Grafana** |

[↑ Índice](#índice)

## Amazon CloudWatch: métricas

### O que é uma métrica no CloudWatch

O **Amazon CloudWatch** é o serviço central de monitoramento da AWS. Quase todos os serviços publicam métricas nele automaticamente, sem configuração.

- **Namespace:** o "agrupador" das métricas.
  - Os serviços usam `AWS/<serviço>` (`AWS/EC2`, `AWS/Lambda`, `AWS/ApplicationELB`).
  - As métricas custom usam o nome que você escolher (o CloudWatch Agent usa `CWAgent`).
- **Métrica:** o nome do que é medido (`CPUUtilization`, `Invocations`, `TargetResponseTime`).
- **Dimensões:** pares chave-valor que identificam **de qual recurso** é a métrica (ex: `InstanceId=i-0abc`, `FunctionName=pedidos`).
  - Cada combinação de nome + dimensões é uma **métrica diferente** e é cobrada separadamente.
  - Cada métrica aceita até 30 dimensões.
- **Datapoints:** pares (horário, valor), com **unidade** (Percent, Count, Bytes, Milliseconds…).
- **Estatísticas:** as agregações calculadas por **período**: Average, Sum, Minimum, Maximum, SampleCount e **percentis** (p50, p90, p99…).
- **Retenção:** os datapoints são guardados por até **15 meses** e vão sendo **agregados** com o tempo:

  | Resolução do datapoint | Disponível por |
  |---|---|
  | Menos de 60 s (alta resolução) | 3 horas |
  | 60 s (1 minuto) | 15 dias |
  | 300 s (5 minutos) | 63 dias |
  | 3.600 s (1 hora) | 455 dias (15 meses) |

![Diagrama CloudWatch - Anatomia de uma métrica, estatísticas e retenção](./img/amazon-cloudwatch-metrics/amazon-cloudwatch-metrics-01.png)

> **Obs:** métricas **não podem ser apagadas**: elas expiram pela retenção. Uma métrica sem dados novos por 15 meses some das consultas.

[↑ Índice](#índice)

### Métricas padrão, detalhadas e custom

- **Métricas padrão dos serviços:**
  - publicadas automaticamente e grátis;
  - no **EC2**, o padrão é a cada **5 minutos** (*basic monitoring*). Com o **detailed monitoring** (pago), passa a ser a cada **1 minuto**, o que é útil para Auto Scaling reagir mais rápido;
  - o EC2 publica CPU, rede, disco **de instance store** e **status checks**. **Não** publica **memória**, uso de **disco dos volumes** nem **processos**: o hypervisor não enxerga o que acontece dentro do sistema operacional. Para isso, use o [CloudWatch Agent](#cloudwatch-agent).
- **Métricas custom:** publicadas pela sua aplicação.
  - **`PutMetricData`** (API/SDK): envia valores com dimensões. Aceita datapoints de até 2 semanas no passado e 2 horas no futuro.
    - Na **resolução padrão** (*standard*), os dados são agregados por **1 minuto**.
    - Na **alta resolução** (*high resolution*), a granularidade chega a **1 segundo**, e os alarmes podem avaliar a cada 10 ou 30 segundos.
  - **EMF** (*Embedded Metric Format*): a aplicação escreve **logs em JSON** com um bloco especial, e o CloudWatch **extrai as métricas automaticamente**. Na Lambda, é o jeito mais barato e simples de gerar métricas custom: não há chamadas síncronas de API, só um `print` estruturado.
  - **CloudWatch Agent:** métricas do sistema operacional, StatsD e collectd.
- **Metric math:** fórmulas sobre métricas (ex: `errors / requests * 100` para a taxa de erro), que também podem ser usadas em alarmes.
- **Metrics Insights:** consultas em **SQL** sobre métricas (ex: as 10 instâncias com maior CPU).

[↑ Índice](#índice)

### Anomaly detection e metric streams

- **Anomaly detection:**
  - o CloudWatch aplica **machine learning** ao histórico da métrica e cria uma **banda de valores esperados**, considerando padrões de hora e de dia da semana;
  - o alarme dispara quando o valor sai da banda, sem você definir um limite fixo;
  - ótimo para métricas com sazonalidade (tráfego que varia ao longo do dia).
- **Metric streams:**
  - enviam as métricas **continuamente** (quase em tempo real) para o **Data Firehose**, que entrega no **S3** ou em ferramentas de terceiros (**Datadog, Dynatrace, New Relic, Splunk**);
  - os formatos são JSON ou OpenTelemetry;
  - é a forma recomendada de **exportar métricas** em vez de fazer polling da API `GetMetricData`;
  - você pode filtrar por namespace.

![Diagrama CloudWatch - Fontes e destinos das métricas](./img/amazon-cloudwatch-metrics/amazon-cloudwatch-metrics-02.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Monitorar a **memória** ou o **disco** das instâncias EC2" → **CloudWatch Agent** (o EC2 não publica essas métricas).
- "Auto Scaling demora para reagir" → **detailed monitoring** (1 minuto) ou métricas de **alta resolução**.
- "Métricas de negócio a partir da Lambda com o menor custo" → **EMF** (logs estruturados).
- "Enviar métricas do CloudWatch para o **Datadog/Splunk** ou para o S3 em tempo quase real" → **metric streams** → Firehose.
- "Alertar quando o comportamento foge do **padrão sazonal**" → **anomaly detection**.
- "Latência para os usuários" → use **percentis** (p99), não a média.

[↑ Índice](#índice)

## Amazon CloudWatch: alarmes

### Como um alarme é avaliado

Um **alarme** observa **uma métrica** (ou uma expressão de metric math, ou uma banda de anomaly detection) e muda de **estado** conforme uma condição:

- **Estados:**
  - **OK:** a métrica está dentro do limite;
  - **ALARM:** a condição foi atingida;
  - **INSUFFICIENT_DATA:** não há dados suficientes (alarme novo, métrica parou de chegar).
- **Configuração:**
  - **period**: o tamanho de cada janela de avaliação (ex: 1 minuto);
  - **statistic**: a estatística usada em cada período (ex: Average);
  - **threshold**: o limite (ex: > 70%);
  - **evaluation periods**: quantos períodos recentes são olhados;
  - **datapoints to alarm**: quantos desses períodos precisam violar o limite. É a regra "**M de N**" (ex: 3 de 5), que **evita alarmes por picos isolados**.
- **Dados ausentes** (*missing data*): define como tratar os períodos sem dados:
  - `missing` (padrão: o período não entra na contagem);
  - `notBreaching` (conta como OK);
  - `breaching` (conta como violação; útil para "a métrica sumiu = problema");
  - `ignore` (mantém o estado atual).

![Diagrama CloudWatch - Avaliação de um alarme (3 de 5 períodos)](./img/amazon-cloudwatch-alarms/amazon-cloudwatch-alarms-01.png)

[↑ Índice](#índice)

### Ações dos alarmes

Quando o alarme muda de estado, ele pode executar ações:

- **EC2 actions:** **stop**, **terminate**, **reboot** ou **recover** a instância.
- **Auto Scaling:** executar uma *scaling policy* (adicionar ou remover instâncias).
- **SNS:** notificar por e-mail, SMS, Lambda, filas, ou ferramentas de chat via **Amazon Q Developer in chat applications** (o antigo AWS Chatbot).
- **Lambda:** invocar uma função **diretamente**.
- **Systems Manager:** criar um **OpsItem** no OpsCenter ou um **incidente** no Incident Manager.
- **EventBridge:** toda mudança de estado de alarme gera um **evento**, que pode acionar qualquer alvo do EventBridge (Step Functions, SSM Automation etc.).

![Diagrama CloudWatch - Ações de um alarme](./img/amazon-cloudwatch-alarms/amazon-cloudwatch-alarms-02.png)

**EC2 recover:**

- o alarme usa a métrica **`StatusCheckFailed_System`**: uma falha **no host físico** da AWS (energia, rede, hardware);
- a ação **recover** move a instância para outro host, mantendo **o mesmo ID**, **IPs privados**, **Elastic IP**, **metadados** e **volumes EBS**;
- os dados em **instance store** são perdidos;
- falhas **da instância** (`StatusCheckFailed_Instance`, como um kernel travado) são resolvidas com **reboot**;
- muitos tipos de instância já têm **recuperação automática simplificada** por padrão, mas o alarme continua sendo a resposta clássica da prova.

[↑ Índice](#índice)

### Composite alarms

Um **composite alarm** combina o estado de outros alarmes com uma regra lógica (**AND**, **OR**, **NOT**), por exemplo: "CPU alta **E** latência alta, **OU** erros 5xx".

- **Reduz o ruído:** os alarmes individuais ficam **sem ações**, e só o composite notifica. Um incidente gera um alerta, não dez.
- **Action suppressor:** outro alarme (ex: "janela de manutenção ativa") **suprime** as ações do composite enquanto estiver em ALARM.

![Diagrama CloudWatch - Composite alarm com action suppressor](./img/amazon-cloudwatch-alarms/amazon-cloudwatch-alarms-03.png)

**Outros recursos de alarmes:**

- **Alarmes sobre metric math** (ex: taxa de erro calculada) e sobre **anomaly detection** (fora da banda).
- **Alarmes sobre Metrics Insights** (consulta SQL): por exemplo, "**qualquer** instância com CPU > 90%", sem criar um alarme por instância.
- **Teste de alarmes:** `SetAlarmState` força um estado temporariamente, para testar notificações e automações.
- **Alarmes multi-conta:** com a [cross-account observability](#cross-account-observability), a monitoring account cria alarmes sobre métricas das source accounts.

[↑ Índice](#índice)

### Dicas para a prova

- "Recuperar automaticamente uma instância após **falha de hardware** do host, mantendo IP e ID" → alarme em **`StatusCheckFailed_System`** com ação **recover**.
- "Evitar alarmes por **picos momentâneos**" → **datapoints to alarm** (M de N) e períodos adequados.
- "Alertar se a métrica **parar de chegar**" → missing data como **breaching**.
- "Muitos alertas para o mesmo incidente" → **composite alarms**.
- "Silenciar alarmes durante a manutenção" → **action suppressor** (ou desabilitar ações temporariamente).
- "Escalar o ASG por uma métrica custom (ex: tamanho da fila por instância)" → alarme ou **target tracking** sobre a métrica custom (ou metric math).
- "Executar um runbook quando o alarme disparar" → alarme → **EventBridge** → **SSM Automation**.

[↑ Índice](#índice)

## Amazon CloudWatch: dashboards

- **Dashboards:** painéis com gráficos, números e alarmes.
  - São **globais**: um mesmo dashboard mostra métricas de **várias Regions** e, com a configuração cross-account, de **várias contas**.
- **Automatic dashboards:** prontos por serviço (EC2, Lambda, DynamoDB…), sem configurar nada.
- **Compartilhamento:**
  - com pessoas **sem acesso à conta**: por **link público**, por **e-mail** com usuário e senha (via Cognito) ou por **SSO** (IdP SAML);
  - também podem ser criados como código (CloudFormation, CDK).
- **Fontes de outros sistemas:** widgets com consultas do **Logs Insights**, alarmes, texto em markdown e **widgets custom** (uma Lambda gera o conteúdo).
- **Custo:** os primeiros 3 dashboards (com até 50 métricas) são gratuitos. Depois, há um valor fixo por dashboard por mês.
- **Amazon Managed Grafana:** a alternativa para quem já usa Grafana ou quer juntar CloudWatch, Prometheus, OpenSearch, X-Ray e fontes de terceiros em um só lugar.

**Dicas para a prova:**

- "Visão única de métricas de **várias Regions e contas**" → **dashboard do CloudWatch** com cross-account/cross-region (ou Managed Grafana).
- "Compartilhar um dashboard com quem **não tem conta na AWS**" → **sharing** do dashboard (público, e-mail ou SSO).

[↑ Índice](#índice)

## Amazon CloudWatch Logs

### Contexto: logs centralizados

Em um servidor único, os logs ficam em arquivos (`/var/log/app.log`) e você os lê com `tail` e `grep`. Em uma frota de instâncias, containers efêmeros e Lambdas, isso não funciona:

- os containers somem com os seus arquivos;
- ninguém consegue entrar em 200 máquinas para procurar um erro;
- é preciso **reter** os logs por meses para auditoria.

A solução é enviar os logs para um **serviço central**, com busca, retenção e integrações. O **CloudWatch Logs** é esse serviço na AWS, e muitos serviços já mandam logs para ele nativamente. Na Lambda, todo `console.log` vai direto para lá.

[↑ Índice](#índice)

### Organização, retenção e classes

- **Log group:** o agrupador, geralmente um por aplicação ou serviço (ex: `/aws/lambda/pedidos`, `/app/pedidos`). As configurações ficam nele:
  - **retenção**: de **1 dia a 10 anos**, ou **nunca expirar** (o padrão, que acumula custo);
  - **criptografia com KMS**: os logs já são criptografados por padrão, mas você pode associar uma chave KMS própria ao log group;
  - **classe de log**: **Standard** (todos os recursos) ou **Infrequent Access**. A segunda tem ingestão mais barata, para logs consultados raramente, e **não tem** alguns recursos, como metric filters e subscription filters.
- **Log stream:** a sequência de eventos de **uma fonte** dentro do grupo (uma instância, um container, uma execução da Lambda).
- **Log event:** um registro, com horário e mensagem.

**Principais fontes:**

- **SDK** e a **API `PutLogEvents`**;
- **CloudWatch Agent** (arquivos de log de EC2 e servidores on-premises);
- **Lambda** (automático);
- **ECS** (driver `awslogs` ou FireLens) e **EKS** (Fluent Bit);
- **Elastic Beanstalk**;
- **API Gateway** (logs de execução e de acesso);
- **VPC Flow Logs** e **Route 53** (query logs do Resolver e de zonas públicas);
- **CloudTrail** (uma trilha pode enviar os eventos para um log group);
- logs de **RDS/Aurora**, **CodeBuild** e outros serviços.

![Diagrama CloudWatch Logs - Fontes, log group e formas de consumir](./img/amazon-cloudwatch-logs/amazon-cloudwatch-logs-01.png)

[↑ Índice](#índice)

### Metric filters, Logs Insights e Live Tail

- **Metric filter:**
  - procura um **padrão** nos eventos que chegam (ex: `"ERROR"`, ou um campo JSON `$.status = 500`) e **publica uma métrica** (contagem ou um valor extraído do log);
  - sobre essa métrica, você cria **alarmes**;
  - o filtro **não é retroativo**: só conta eventos que chegam **depois** de ser criado.

  ![Diagrama CloudWatch Logs - Metric filter gerando métrica e alarme](./img/amazon-cloudwatch-logs/amazon-cloudwatch-logs-02.png)

- **Logs Insights:**
  - linguagem de consulta interativa (filtrar, extrair campos, agregar, ordenar, gerar gráficos) sobre **vários log groups** ao mesmo tempo, inclusive de outras contas com a cross-account observability;
  - também aceita **OpenSearch PPL** e **SQL**;
  - cobra **por GB varrido**, e as consultas podem ser **salvas** e adicionadas a dashboards;
  - é a ferramenta para **investigar o passado**.
- **Live Tail:** acompanha os eventos **em tempo real**, como um `tail -f` com filtros.
- **Contributor Insights:** regras que mostram os **top-N contribuidores** a partir dos logs (ex: os IPs que mais geram erros, as URLs mais acessadas).
- **Detecção de anomalias e padrões:** o CloudWatch agrupa mensagens parecidas em **padrões** e aponta **anomalias** (um tipo de erro que nunca aparecia).
- **Data protection policies:** detectam e **mascaram dados sensíveis** (PII, cartões, credenciais) nos logs. Só quem tem a permissão `logs:Unmask` vê os valores originais.

[↑ Índice](#índice)

### Export para o S3 e subscription filters

Há duas formas de tirar os logs do CloudWatch Logs:

- **Export para o S3** (`CreateExportTask`):
  - exporta um **intervalo de tempo** de um log group para um bucket;
  - **não é tempo real**: pode levar até **12 horas**, e só uma tarefa por conta roda de cada vez;
  - serve para arquivamento pontual ou análise com o Athena.
- **Subscription filter:**
  - envia os eventos que batem com um padrão (ou todos) **em tempo real** para:
    - **Kinesis Data Streams** (vários consumidores);
    - **Data Firehose** (S3, OpenSearch, Splunk, Redshift);
    - **Lambda** (processar ou alertar);
    - **OpenSearch** (por meio de uma Lambda criada pelo console);
  - cada log group aceita **até 2** subscription filters;
  - um **account-level subscription filter** se aplica a **todos** os log groups da conta.

![Diagrama CloudWatch Logs - Export para o S3 vs. subscription filter](./img/amazon-cloudwatch-logs/amazon-cloudwatch-logs-03.png)

> **Obs:** para levar logs ao S3 **continuamente** (quase em tempo real), a resposta é **subscription filter → Firehose → S3**, não o export.

[↑ Índice](#índice)

### Agregação de logs entre contas e Regions

Em uma organização com dezenas de contas, os logs precisam chegar a uma **conta central** (log archive ou observabilidade). Há três caminhos:

- **Subscription cross-account (padrão clássico):**
  1. na conta central, cria-se um **destination**, um recurso lógico que aponta para um **Kinesis Data Stream** ou um **Firehose**;
  2. uma **destination policy** define **quais contas** (ou a organização inteira) podem enviar dados para ele;
  3. nas contas de origem, cada log group ganha um **subscription filter** apontando para o destination;
  4. na conta central, o stream segue para o **Firehose → S3** (ou OpenSearch).
- **Centralização de logs do CloudWatch (2025):**
  - **regras de centralização**, integradas ao **AWS Organizations**, **copiam** os log groups de toda a organização, de OUs ou de contas escolhidas para uma conta de destino, inclusive **entre Regions**;
  - não há stream nem pipeline para manter;
  - os eventos ganham os campos `@aws.account` e `@aws.region`;
  - só os dados **novos** são copiados, e há cobrança por GB copiado.
- **Cross-account observability:** **não copia** os logs, mas permite **consultá-los** a partir da monitoring account (ver [Monitoramento multi-conta](#monitoramento-multi-conta)).

![Diagrama CloudWatch Logs - Agregação cross-account com destination, Kinesis e Firehose](./img/amazon-cloudwatch-logs/amazon-cloudwatch-logs-04.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Gerar alarme quando aparecer um **erro específico** no log" → **metric filter** + alarme.
- "Investigar logs de vários serviços com consultas" → **Logs Insights**.
- "Levar os logs ao **S3 continuamente**" → **subscription filter → Data Firehose → S3**. "Exportação pontual" → **CreateExportTask**.
- "Análise de logs em **tempo real** com busca full-text e dashboards" → subscription → **OpenSearch**.
- "Centralizar logs de **todas as contas** em uma conta" → **subscription cross-account** (destination + Kinesis/Firehose) ou **regras de centralização** do CloudWatch Logs.
- "Reduzir o custo de logs" → **retenção** adequada, classe **Infrequent Access** para logs pouco consultados e export ou arquivamento no S3.
- "Mascarar **PII** nos logs" → **data protection policy**.
- "Criptografar os logs com chave própria" → **KMS** associada ao **log group**.
- "Top 10 IPs que mais geram erro" → **Contributor Insights**.

[↑ Índice](#índice)

## CloudWatch Agent

### O que é o CloudWatch Agent

O **CloudWatch Agent** (o *unified agent*, que substituiu o antigo CloudWatch Logs agent) roda dentro de **instâncias EC2** e de **servidores on-premises** (Linux e Windows) e envia:

- **métricas do sistema operacional** que o CloudWatch não enxerga de fora: **memória**, **uso de disco**, **swap**, conexões de rede (netstat) e **processos** (procstat), além de contadores de performance do Windows;
- **métricas custom** via **StatsD** e **collectd**;
- **arquivos de log** (`/var/log/...`, logs da aplicação, **Windows Event Log**) para o CloudWatch Logs;
- **traces** (X-Ray e OpenTelemetry), nas versões atuais.

As métricas do agent ficam no namespace **`CWAgent`** (ou outro que você configurar).

**Permissões:**

- **EC2:** uma **instance profile** com a policy **`CloudWatchAgentServerPolicy`**;
- **On-premises:** credenciais de um usuário IAM, ou o servidor registrado como **managed node** do Systems Manager por **hybrid activation**.

[↑ Índice](#índice)

### Integração com o Systems Manager

Em uma frota, ninguém instala e configura o agente máquina por máquina. O padrão é usar o **AWS Systems Manager**:

- **Parameter Store:** guarda o **arquivo de configuração** do agente (JSON), único para toda a frota. Para mudar o que é coletado, basta atualizar o parâmetro.
- **Run Command:** **instala** o agente (documento `AWS-ConfigureAWSPackage`) e aplica a configuração (`AmazonCloudWatch-ManageAgent`) em várias instâncias de uma vez, por tags.
- **State Manager:** mantém o estado desejado: garante que o agente **continua instalado e configurado**, inclusive em **instâncias novas** do Auto Scaling.
- **Distributor:** distribui pacotes de software, incluindo o agente.

![Diagrama CloudWatch Agent - Instalação e configuração com Systems Manager](./img/amazon-cloudwatch-agent/amazon-cloudwatch-agent-01.png)

**Dicas para a prova:**

- "Monitorar **memória** e **disco** de EC2" ou "enviar **logs de arquivos** de servidores para o CloudWatch" → **CloudWatch Agent**.
- "Configurar o agente em **centenas de instâncias** de forma centralizada" → configuração no **Parameter Store**, instalação com **Run Command** ou **State Manager**.
- "Servidores **on-premises** enviando métricas e logs" → CloudWatch Agent + **hybrid activation** do SSM (ou credenciais IAM).
- "Agente instalado, mas sem métricas" → falta a **role** (`CloudWatchAgentServerPolicy`) ou **acesso de rede** ao endpoint do CloudWatch (NAT ou **VPC interface endpoint**).

[↑ Índice](#índice)

## CloudWatch Synthetics

### Contexto: monitoramento sintético

Métricas de servidor podem estar todas verdes enquanto o cliente não consegue finalizar uma compra: o DNS falhou, o certificado expirou, um botão quebrou no último deploy. E se não há tráfego (de madrugada, ou numa funcionalidade pouco usada), nenhuma métrica de erro aparece.

O **monitoramento sintético** resolve isso com **robôs** que executam, **24 horas por dia**, o que um usuário faria (abrir a página, fazer login, chamar a API) e medem se funcionou e quanto demorou.

[↑ Índice](#índice)

### O que é o Synthetics

- **Canary:** um script em **Node.js, Python ou Java** que roda em **Lambda** (gerenciada pelo Synthetics).
  - Usa frameworks de automação de navegador **headless** (Puppeteer, **Playwright**, Selenium) ou só chamadas HTTP.
  - Roda **sob agenda** (no mínimo **a cada 1 minuto**) ou uma única vez.
- **Resultados:**
  - métricas como **`SuccessPercent`** e **`Duration`** no CloudWatch;
  - **screenshots**, arquivos **HAR** (o registro das requisições do navegador) e logs salvos no **S3**.
- **Alarmes:** sobre as métricas do canary, para avisar o time ou disparar automações (ex: uma Lambda que faz **failover no Route 53**).
- **Endpoints privados:** o canary pode rodar **dentro da VPC** para testar aplicações internas.
- **Várias Regions:** cada canary roda em **uma Region**. Para medir a experiência de usuários em vários lugares, crie canaries em várias Regions.
- **Blueprints** (modelos prontos):
  - **heartbeat monitor**: carrega a URL e guarda o screenshot e o HAR;
  - **API canary**: testa funções de leitura e escrita de APIs REST;
  - **broken link checker**: verifica todos os links da página;
  - **visual monitoring**: compara o screenshot com uma referência, para detectar mudanças visuais;
  - **canary recorder**: grava ações no navegador com o *Synthetics Recorder*;
  - **GUI workflow builder**: verifica um fluxo de várias ações (ex: preencher e enviar um formulário de login).

![Diagrama CloudWatch Synthetics - Canary, métricas, artefatos e alarmes](./img/amazon-cloudwatch-synthetics/amazon-cloudwatch-synthetics-01.png)

**Dicas para a prova:**

- "Detectar problemas no site ou na API **antes dos clientes**, mesmo sem tráfego" → **Synthetics canaries**.
- "Testar o fluxo de **login e checkout** continuamente" → canary com scripts de navegador (ou GUI workflow builder).
- "Detectar **mudanças visuais** indesejadas após deploys" → **visual monitoring**.
- "Testar uma API **interna**" → canary **na VPC**.
- "Medir a experiência de **usuários reais**" → **CloudWatch RUM** (o Synthetics é sintético).

[↑ Índice](#índice)

## CloudWatch Insights e Application Signals

Além de métricas e logs "crus", o CloudWatch tem recursos **prontos** para tipos específicos de carga. Basta habilitá-los para ganhar dashboards, métricas e análises sem montar tudo à mão.

![Diagrama CloudWatch - Família de Insights e Application Signals](./img/amazon-cloudwatch-insights/amazon-cloudwatch-insights-01.png)

- **Container Insights:** métricas e logs de **ECS**, **EKS** e Kubernetes em EC2, por cluster, serviço, task, pod e container (CPU, memória, rede, reinícios). No EKS, usa o add-on de observabilidade (CloudWatch Agent + Fluent Bit). A versão com **observabilidade avançada** mostra métricas por container e um painel de saúde.
- **Lambda Insights:** uma **extensão (layer)** que coleta métricas do ambiente de execução: uso de **memória**, CPU, rede, **cold starts**. Ajuda a dimensionar a memória e a investigar lentidão.
- **Database Insights:** monitoramento de carga e de consultas lentas do **RDS** e do **Aurora**, evolução do Performance Insights.
- **Application Signals:**
  - **APM** (*Application Performance Monitoring*): instrumenta as aplicações (EKS, ECS, EC2, Lambda) com **OpenTelemetry** e gera métricas padronizadas de **latência, erros e volume** por serviço e operação, com o mapa de dependências;
  - permite definir **SLOs** e acompanhar o quanto do "orçamento de erros" já foi consumido.
- **Application Insights:** detecta e configura o monitoramento de aplicações comuns (.NET, SQL Server, Java, SAP), criando alarmes e correlacionando problemas.
- **CloudWatch RUM** (*Real User Monitoring*): um script no front-end coleta dados de **usuários reais**: tempo de carregamento, erros JavaScript, sessões, por navegador e local.
- **Internet Monitor:** mostra como problemas **na internet** (ISPs, rotas) afetam a disponibilidade e o desempenho para os usuários da sua aplicação, por localização.
- **Network Flow Monitor:** monitora o desempenho de rede (perdas, latência) entre os recursos da AWS.
- **Observabilidade open source gerenciada:**
  - o **Amazon Managed Service for Prometheus** guarda métricas no padrão Prometheus (comum em Kubernetes);
  - o **Amazon Managed Grafana** oferece dashboards Grafana gerenciados, integrados ao Identity Center.

**Dicas para a prova:**

- "Métricas de **CPU e memória por container/pod** no ECS ou EKS" → **Container Insights**.
- "Por que a Lambda está lenta? Uso de memória, cold start" → **Lambda Insights**.
- "APM com **SLOs** e mapa de serviços" → **Application Signals**.
- "Experiência real dos usuários no navegador" → **RUM**. "Teste sintético" → **Synthetics**.
- "Já usa **Prometheus/Grafana** no Kubernetes e quer gerenciado" → **Managed Prometheus** + **Managed Grafana**.

[↑ Índice](#índice)

## AWS X-Ray

### Contexto: rastreamento distribuído

Em um monolito, uma requisição lenta é investigada com um profiler ou com os logs de **um** processo. Em microsserviços, a mesma requisição passa por várias etapas, por exemplo:

1. API Gateway;
2. uma Lambda;
3. DynamoDB;
4. uma fila SQS;
5. outra Lambda;
6. uma API externa.

Se ela levou 3 segundos, **qual** etapa foi a culpada? Cada serviço tem seus próprios logs, e juntar as peças à mão é inviável.

O **rastreamento distribuído** (*distributed tracing*) resolve isso:

- cada requisição recebe um **trace ID** na entrada;
- o ID é **propagado** em um header para todos os serviços que ela atravessa;
- cada serviço registra o seu trecho (início, fim, erro, chamadas feitas) com esse ID;
- o resultado é a **linha do tempo completa** da requisição e um **mapa** de quem chama quem.

[↑ Índice](#índice)

### O que é o X-Ray

- **Trace:** o registro completo de **uma requisição**, de ponta a ponta. Todos os trechos compartilham o mesmo **trace ID**, propagado no header **`X-Amzn-Trace-Id`** (ou no padrão W3C `traceparent`, no OpenTelemetry).
- **Segmento:** o trabalho feito por **um serviço** (ex: a execução da Lambda).
- **Subsegmento:** uma parte do segmento (ex: a chamada ao DynamoDB ou à API externa feita pela Lambda).
- **Annotations vs. metadata:**
  - **annotations** são pares chave-valor **indexados**, usados para **filtrar** traces (ex: `cliente=123`, `plano=premium`);
  - **metadata** guarda dados extras **não indexados**.
- **Trace map** (antigo *service map*): o grafo dos serviços e das dependências, com latência, taxa de erro e de *throttling* em cada aresta.
- **Sampling:** gravar 100% das requisições é caro. As **sampling rules** definem a amostra. O padrão é **a primeira requisição de cada segundo + 5%** das demais, e você pode criar regras por serviço, URL ou método.
- **Insights e groups:** detecção automática de anomalias e agrupamento de traces por expressão de filtro.
- **Transaction Search:** envia **todos os spans** para o CloudWatch Logs, com busca e análise de 100% das transações, e indexa uma parte como traces do X-Ray.
- **Segurança:** os dados são criptografados (opcionalmente com KMS). Os serviços e agentes precisam de permissão IAM (`xray:PutTraceSegments`, `xray:PutTelemetryRecords`, por exemplo a policy `AWSXRayDaemonWriteAccess`).

![Diagrama X-Ray - Trace de uma requisição por vários serviços](./img/aws-x-ray/aws-x-ray-01.png)

[↑ Índice](#índice)

### Instrumentação e integrações

- **Lambda:**
  - ative o **active tracing**: o próprio serviço cria os segmentos, sem daemon;
  - a role de execução precisa das permissões do X-Ray;
  - para subsegmentos das chamadas do código (SDK da AWS, HTTP), use o SDK do OpenTelemetry (layer do ADOT) ou o SDK do X-Ray.
- **EC2, ECS, EKS e on-premises:**
  - a aplicação é instrumentada com um **SDK** e envia os dados a um **coletor local**;
  - o coletor pode ser o **ADOT Collector** ou o **CloudWatch Agent**, como processo na instância ou **sidecar** no container. Antigamente, era o **X-Ray daemon**, que escutava em **UDP 2000**;
  - o coletor envia os dados para a API do X-Ray.
- **Serviços integrados:** **API Gateway** (tracing por stage), **SNS**, **SQS** (propaga o trace para o consumidor), **Step Functions**, **App Runner**, **Elastic Beanstalk** (opção no ambiente) e **EventBridge**.
  - O **ALB não gera segmento**: ele só **adiciona o header** de trace na requisição, para o próximo serviço continuar o trace.
- **Multi-conta:** com a [cross-account observability](#cross-account-observability), a monitoring account vê traces de várias contas.

![Diagrama X-Ray - Instrumentação em Lambda, containers e serviços integrados](./img/aws-x-ray/aws-x-ray-02.png)

> **Obs:** os **SDKs e o daemon do X-Ray** entraram em **modo de manutenção em fevereiro de 2026** e chegam ao **fim do suporte em fevereiro de 2027**. A recomendação da AWS é instrumentar com **OpenTelemetry** (ADOT). O **serviço** X-Ray continua normalmente. Em questões, "X-Ray SDK + daemon" ainda aparece como o jeito clássico de instrumentar.

[↑ Índice](#índice)

### Dicas para a prova

- "Encontrar **qual microsserviço** causa a latência ou os erros" → **X-Ray** (traces e trace map).
- "Filtrar traces por **cliente** ou por **tipo de pedido**" → **annotations** (indexadas), não metadata.
- "Reduzir o custo do tracing em alto volume" → **sampling rules**.
- "Lambda não aparece no X-Ray" → habilitar **active tracing** e dar as **permissões IAM** à role.
- "X-Ray em **EC2/ECS**" → SDK/OpenTelemetry + **daemon ou ADOT Collector** (sidecar no ECS), com permissão de escrita no X-Ray.
- "Instrumentação **neutra de fornecedor**" → **OpenTelemetry (ADOT)**.

[↑ Índice](#índice)

## EventBridge para monitoramento

O **Amazon EventBridge** (antigo CloudWatch Events) é coberto em detalhes em [Service Communication](service-communication.md#amazon-eventbridge). No contexto de monitoramento, ele é a peça que **transforma sinais em ações**:

- **Eventos de mudança de estado dos serviços:**
  - EC2 mudou de estado;
  - o Auto Scaling lançou ou terminou instâncias;
  - um job do Batch falhou;
  - uma regra do Config ficou NON_COMPLIANT;
  - um alarme do CloudWatch mudou de estado;
  - eventos do **AWS Health**, findings do **GuardDuty** e do **Security Hub**.
- **Chamadas de API via CloudTrail:** qualquer chamada de API registrada pelo CloudTrail (ex: `ConsoleLogin` do **root**, `DeleteBucket`, `StopLogging`) pode disparar uma regra. Ver [Interceptando chamadas de API com o CloudTrail](service-communication.md#interceptando-chamadas-de-api-com-o-cloudtrail).
- **Agendas:** regras com **cron** ou **rate**, ou o **EventBridge Scheduler**, para tarefas periódicas (relatórios, limpeza, testes).
- **Alvos:**
  - **SNS** para notificar;
  - **Lambda** ou **SSM Automation** para **remediar automaticamente** (ex: reverter um security group aberto);
  - **Step Functions** para fluxos maiores;
  - o **event bus de outra conta**, para centralizar.
- **Multi-conta:**
  - o event bus da conta central aceita eventos das outras contas por **resource-based policy** (inclusive para toda a organização);
  - **archive e replay** guardam e reprocessam eventos;
  - o **schema registry** descobre o formato dos eventos.

![Diagrama EventBridge - Eventos de monitoramento, regras e alvos de remediação](./img/eventbridge-monitoring/eventbridge-monitoring-01.png)

**Dicas para a prova:**

- "Notificar quando o **usuário root** fizer login" → CloudTrail + **regra do EventBridge** (`ConsoleLogin`) → SNS.
- "**Remediar automaticamente** um recurso fora do padrão" → evento (Config, CloudTrail, Security Hub) → EventBridge → **Lambda/SSM Automation**.
- "Centralizar eventos de todas as contas em uma conta" → regras que enviam para o **event bus central**, com **resource-based policy** liberando a organização.
- "Cron serverless" → **EventBridge Scheduler** (ou regra agendada).

[↑ Índice](#índice)

### Remediação com limites de segurança

**Contexto:** a remediação automática é poderosa, mas uma automação **sem freio** pode causar um incidente maior que o original:

- uma regra mal escrita "corrige" **centenas de recursos** que estavam certos;
- duas automações brigam entre si, uma desfazendo a outra, em **loop**;
- um script de reinício derruba **todas as instâncias** ao mesmo tempo;
- a correção falha e é repetida sem parar, gerando custo e chamadas à API.

Por isso, a prova fala em **remediação controlada** (*controlled remediation*): automatizar, mas com **limites de segurança**.

| Limite de segurança | Como aplicar na AWS |
|---|---|
| **Velocidade (rate limit)** | **SSM Automation** e **Run Command** com **`MaxConcurrency`** (quantos alvos ao mesmo tempo, ex: 10%) · **reserved concurrency** na Lambda de remediação · EventBridge com fila **SQS** no meio |
| **Parada por erros (circuit breaker)** | **`MaxErrors`** no SSM (ex: para tudo após 5% de falhas) · contador no **DynamoDB** ou alarme sobre a métrica de remediações que **desativa a regra** do EventBridge · **deployment circuit breaker** do ECS |
| **Retries com backoff** | Retry com **backoff exponencial e jitter** (Step Functions, SDKs) e **número máximo** de tentativas · **automatic retries** limitadas na remediação do **AWS Config** |
| **Escopo (blast radius)** | Aplicar por **tags**, **OU** ou conta, começando por um grupo pequeno (canary) · **bulkhead**: automações separadas por ambiente |
| **Janelas e bloqueios** | **SSM Change Calendar** bloqueia automações em períodos de congelamento · **maintenance windows** |
| **Aprovação humana** | Passo **`aws:approve`** no SSM Automation · **`.waitForTaskToken`** no Step Functions para ações de alto impacto |
| **Rollback** | **Instance refresh** do ASG com **checkpoints** e rollback automático por alarme · **CodeDeploy** com rollback por alarme · **stop conditions** do FIS |
| **Idempotência** | A ação pode rodar duas vezes sem efeito colateral (ex: "garantir que a porta 22 esteja fechada", e não "alternar a regra") |

![Diagrama remediação controlada - EventBridge, fila, SSM Automation e circuit breaker](./img/eventbridge-monitoring/eventbridge-monitoring-02.png)

**Dicas para a prova:**

- "Automação de remediação **não pode afetar todos os recursos de uma vez**" → **`MaxConcurrency`** e **`MaxErrors`** no SSM Automation.
- "Remediações devem **parar** se começarem a falhar" → **circuit breaker** (`MaxErrors`, alarme que desativa a regra).
- "Ações críticas exigem **aprovação**" → **`aws:approve`** no SSM ou callback no Step Functions.
- "Não executar automações durante o **congelamento de mudanças**" → **SSM Change Calendar**.

[↑ Índice](#índice)

## AWS Health

### O que é o AWS Health

O **AWS Health** informa os eventos **da própria AWS** que podem afetar os seus recursos:

- **incidentes** em serviços da AWS;
- **manutenções agendadas** (ex: reinício de uma instância RDS, **aposentadoria** de uma instância EC2 por hardware degradado);
- **mudanças de conta**;
- alertas de **segurança**, como uma access key exposta publicamente (`AWS_RISK_CREDENTIALS_EXPOSED`).

Os eventos são de dois tipos:

- **públicos**: o status geral dos serviços em cada Region;
- **específicos da conta**: com a lista dos **seus recursos afetados** e ações recomendadas.

Os eventos chegam por três caminhos:

- **AWS Health Dashboard:**
  - o console, que juntou o antigo *Service Health Dashboard* com o *Personal Health Dashboard*;
  - mostra os eventos da conta e o status público dos serviços;
  - é **global**.
- **AWS Health API:**
  - acesso programático aos eventos;
  - exige plano de suporte **Business, Enterprise On-Ramp ou Enterprise**.
- **Organizational view:**
  - mostra os eventos de **todas as contas da organização**, na management account ou em uma **delegated administrator**;
  - também acessível pela API.

**Automação com o EventBridge:**

- os eventos do Health chegam ao EventBridge (fonte `aws.health`), e regras podem acionar SNS, Lambda, SSM ou chat;
- exemplos clássicos:
  - **`AWS_RISK_CREDENTIALS_EXPOSED`** → uma Lambda **desativa a access key** exposta e avisa o time de segurança;
  - **manutenção agendada de EC2** → uma notificação para o time ou uma automação que para e inicia a instância (movendo-a para outro host) antes da data.

![Diagrama AWS Health - Dashboard, API, organizational view e automação com EventBridge](./img/aws-health/aws-health-01.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Saber quando uma **manutenção ou incidente da AWS** afeta **meus** recursos" → **AWS Health** (Health Dashboard).
- "Receber **e-mail** ou automatizar a resposta a eventos do Health" → **EventBridge** (`aws.health`) → SNS/Lambda.
- "Access key exposta no GitHub" → evento **`AWS_RISK_CREDENTIALS_EXPOSED`** → EventBridge → Lambda que **desativa a chave**.
- "Eventos do Health de **todas as contas** da organização" → **organizational view** (management ou delegated admin).
- "Consultar eventos do Health por API" → **Health API**, que exige plano de suporte **Business ou superior**.

[↑ Índice](#índice)

## Monitoramento multi-conta

### Contexto: observabilidade em uma organização

Em um ambiente com muitas contas (uma por aplicação, time ou ambiente), cada conta tem suas métricas, logs e traces. O time de operações precisa:

- **ver tudo junto**, com dashboards e alarmes sobre várias contas;
- **guardar** logs de auditoria em um lugar **imutável** e separado;
- **reagir** a eventos de segurança de forma central.

Isso normalmente se traduz em contas dedicadas, seguindo o modelo de landing zone (Control Tower):

- **Log archive:** o destino **imutável** dos registros de auditoria: CloudTrail da organização, Config e flow logs, em S3 com **Object Lock** e acesso restrito.
- **Observabilidade** (ou *monitoring*): onde ficam os dashboards, alarmes e consultas sobre todas as contas.
- **Security tooling:** onde ficam o Security Hub, o GuardDuty, o Detective e o event bus central de segurança, como **delegated administrator**.

![Diagrama Monitoramento multi-conta - Contas de log archive, observabilidade e security tooling](./img/multi-account-monitoring/multi-account-monitoring-02.png)

[↑ Índice](#índice)

### Cross-account observability

A **CloudWatch cross-account observability** permite que uma **monitoring account** veja e use a telemetria de várias **source accounts**:

- métricas, logs, traces, Application Signals e outros;
- em **dashboards**, **alarmes**, **Logs Insights** e no **trace map**;
- tudo **sem copiar dados**.

**Como funciona:**

- a monitoring account cria um **sink** (pelo serviço **Observability Access Manager**, OAM);
- cada source account cria um **link** para o sink, escolhendo os tipos de dado compartilhados;
- com o **AWS Organizations**, as **contas novas** entram automaticamente;
- funciona **dentro de uma Region**, com até **100.000 source accounts** por monitoring account e até **5 monitoring accounts** por source account.

![Diagrama Monitoramento multi-conta - Cross-account observability com sink e links](./img/multi-account-monitoring/multi-account-monitoring-01.png)

**Comparação das opções multi-conta:**

| Opção | Copia os dados? | Escopo | Quando usar |
|---|---|---|---|
| **Cross-account observability** (OAM) | Não | Mesma Region | Dashboards, alarmes, consultas e traces de várias contas em um só lugar |
| **Dashboards cross-account cross-region** (console) | Não | Várias contas e Regions | Visualizar métricas de outras contas e Regions (via roles de compartilhamento) |
| **Centralização de logs do CloudWatch** | **Sim** | Contas e **Regions** da organização | Cópia central dos logs para retenção, auditoria e consulta |
| **Subscription cross-account** (destination + Kinesis/Firehose) | **Sim** | Contas (por Region) | Logs em tempo real para S3, OpenSearch, SIEM ou processamento próprio |
| **CloudTrail organization trail** | **Sim** (no S3) | Toda a organização | Auditoria de API centralizada e imutável |

[↑ Índice](#índice)

### Dicas para a prova

- "Uma conta central com **dashboards e alarmes** sobre métricas de **várias contas**" → **CloudWatch cross-account observability**.
- "Consultar logs de várias contas **sem copiá-los**" → **cross-account observability** + Logs Insights.
- "Cópia central dos logs de **todas as contas e Regions**" → **regras de centralização** do CloudWatch Logs (ou subscriptions → Kinesis/Firehose → S3).
- "Auditoria centralizada e imutável" → **organization trail** do CloudTrail → bucket na conta **log archive** com **Object Lock**.
- "Traces de microsserviços em contas diferentes no mesmo mapa" → X-Ray com **cross-account observability**.

[↑ Índice](#índice)

## Monitoramento de cargas de IA e ML

### Contexto: o que muda ao monitorar IA

Uma aplicação de IA tem as métricas de qualquer aplicação (latência, erros, throughput), mas também riscos próprios:

- **Custo variável:** cada chamada a um modelo de IA generativa é cobrada por **tokens** (pedaços de texto de entrada e de saída). Um prompt maior ou um agente em loop multiplica o custo.
- **Latência diferente:** modelos geram texto aos poucos. O que o usuário sente é o **tempo até o primeiro token** e a velocidade de geração, não só a latência total.
- **Qualidade que degrada em silêncio:** o modelo responde com HTTP 200, mas a resposta pode estar **errada** ou fora da política. Em ML tradicional, o mundo muda e os dados de produção ficam diferentes dos dados de treino (**drift**), e as previsões pioram sem nenhum erro técnico.
- **Agentes:** um agente faz **vários passos** (raciocina, chama ferramentas, consulta bases). Para depurar, é preciso ver **cada passo**, como em um trace distribuído.

[↑ Índice](#índice)

### IA generativa: Bedrock e AgentCore

- **Métricas do Bedrock no CloudWatch** (namespace `AWS/Bedrock`, por modelo):
  - invocações e **latência** de invocação;
  - **tokens de entrada e de saída**;
  - **throttling** e erros de cliente e de servidor.
  - Base para alarmes de custo (tokens por hora) e de capacidade (throttling).
- **Model invocation logging:**
  - registra o **conteúdo** de cada chamada (prompt, resposta, metadados) no **CloudWatch Logs** e/ou no **S3**;
  - vem **desabilitado** por padrão; o destino fica na **mesma conta e Region**;
  - base para auditoria (ver [security.md](security.md#auditoria-de-cargas-de-ia)) e para análise de qualidade.
- **CloudWatch generative AI observability:**
  - painéis prontos de **invocações de modelos** (contagem, tokens, erros, latência) e de **agentes**;
  - visão de ponta a ponta: sessões, traces e passos.
- **AgentCore Observability:**
  - métricas, logs e **traces** dos agentes (runtime, memória, gateway, ferramentas), no formato **OpenTelemetry**;
  - para ver os traces, é preciso ativar o **Transaction Search** do CloudWatch.
- **Tokens por aplicação ou time:** usar **application inference profiles** (com tags) para separar o consumo e o custo de cada aplicação. Ver [cost-optimization.md](cost-optimization.md#chargeback-e-showback).
- **Qualidade:** avaliar respostas com o **Bedrock Evaluations** e acompanhar as intervenções do **Guardrails** (métricas de bloqueio). Ver [ai-ml.md](ai-ml.md#observabilidade-e-avaliação-de-ia).

[↑ Índice](#índice)

### ML tradicional: SageMaker AI

- **Métricas de endpoint** (`AWS/SageMaker`):
  - invocações e invocações por instância (base do **auto scaling** do endpoint);
  - **`ModelLatency`** (tempo do modelo) e **`OverheadLatency`** (tempo da infraestrutura do SageMaker);
  - erros 4xx e 5xx, uso de CPU, GPU e memória.
- **SageMaker Model Monitor:** compara os dados de produção com uma **baseline** (os dados de treino) em agendas periódicas e detecta:
  - **qualidade dos dados:** mudanças estatísticas nas entradas (*data drift*);
  - **qualidade do modelo:** acurácia caindo, comparando previsões com os resultados reais (*ground truth*);
  - **drift de viés** e **drift de atribuição de features** (com o SageMaker Clarify).
- As violações viram **métricas no CloudWatch** → alarme → EventBridge → **pipeline de retreino** ou alerta ao time.

![Diagrama monitoramento de IA/ML - Bedrock, AgentCore e SageMaker Model Monitor](./img/monitoring/monitoring-02.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Acompanhar **consumo de tokens**, latência e throttling dos modelos do Bedrock" → métricas **`AWS/Bedrock`** no CloudWatch + painéis de **generative AI observability**.
- "Guardar **prompts e respostas** para auditoria ou análise" → **model invocation logging** (S3 e/ou CloudWatch Logs).
- "Depurar **cada passo** de um agente de IA" → **AgentCore Observability** (traces OpenTelemetry + Transaction Search).
- "As previsões do modelo **pioraram** sem erros técnicos" → **drift**: **SageMaker Model Monitor** com baseline e alarmes.
- "Retreinar automaticamente quando houver drift" → violação do Model Monitor → CloudWatch alarm → EventBridge → pipeline de retreino.

[↑ Índice](#índice)

## Observabilidade com custo controlado

### Contexto: a observabilidade também tem conta

Em ambientes grandes, a conta de observabilidade pode crescer mais rápido que a da própria aplicação. Os principais geradores de custo no CloudWatch são:

- **ingestão de logs** (por GB enviado);
- **armazenamento de logs** sem retenção definida;
- **métricas custom**, cobradas por métrica: cada **combinação de dimensões** é uma métrica nova;
- **consultas** do Logs Insights (por GB analisado);
- traces, canaries, dashboards e alarmes em grande quantidade.

O objetivo não é coletar menos, e sim coletar **o que tem valor**, guardar pelo **tempo certo** e no **lugar certo**.

[↑ Índice](#índice)

### Técnicas

| Alavanca | Como reduzir o custo |
|---|---|
| **Filtrar na origem** | Nível de log adequado em produção (INFO/WARN, não DEBUG). Filtrar no **CloudWatch Agent** ou no **Fluent Bit/FireLens** antes de enviar. Não registrar payloads inteiros |
| **Classe de log** | **Infrequent Access** para logs consultados raramente (ingestão mais barata, sem metric filters e subscriptions) |
| **Retenção** | Definir retenção em **todo** log group (o padrão é nunca expirar). Aplicar por **política**: Config rule ou automação que corrige log groups sem retenção |
| **Arquivamento em camadas** | Logs recentes no CloudWatch (dias ou semanas). Histórico longo no **S3**, via Firehose ou export, com **lifecycle** para **Glacier**. Consulta pontual com **Athena** |
| **Agregação de métricas** | Agregar antes de publicar. Evitar dimensões de **alta cardinalidade** (ID de usuário, ID de requisição) em métricas: isso vai para os **logs**. Usar **EMF**, que gera métricas a partir de logs estruturados sem chamadas `PutMetricData` |
| **Resolução e frequência** | **Detailed monitoring** (1 min) e **high-resolution** (1 s) só onde o alarme precisa reagir rápido |
| **Traces** | **Sampling** (X-Ray/OpenTelemetry): rastrear uma fração das requisições, mais 100% dos erros quando possível |
| **Metric streams** | Usar **filtros** de namespace e métrica, em vez de enviar tudo para a ferramenta externa |
| **Consultas** | Restringir o **intervalo de tempo** e os **log groups** no Logs Insights. Usar **field indexes** e consultas salvas |
| **Visibilidade** | Analisar o próprio custo do CloudWatch no **Cost Explorer** por **operação** e por log group, e criar alarmes de **Budgets** |

![Diagrama observabilidade com custo controlado - filtro na origem, retenção e arquivamento em camadas](./img/monitoring/monitoring-03.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Reduzir o custo de logs mantendo **7 anos** de histórico para compliance" → retenção curta no CloudWatch + **arquivamento no S3** (Firehose) com lifecycle para **Glacier Deep Archive**, consulta com **Athena**.
- "Logs raramente consultados, com **menor custo de ingestão**" → **Infrequent Access** (sem metric filters e subscriptions).
- "Custo de **métricas custom** explodiu" → dimensões de **alta cardinalidade**: reduzir dimensões, agregar, mover o detalhe para os logs (**EMF**).
- "Log groups sem retenção em **todas as contas**" → definir retenção por **política** (Config rule + remediação).
- "Traces caros em alto volume" → **sampling**.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Visão geral: qual serviço de monitoramento usar

| Necessidade | Serviço |
|---|---|
| Métricas de recursos e da aplicação, com histórico de 15 meses | [CloudWatch Metrics](#amazon-cloudwatch-métricas) |
| Alertar, escalar, recuperar instâncias | [CloudWatch Alarms](#amazon-cloudwatch-alarmes) |
| Painéis com várias contas e Regions | [CloudWatch Dashboards](#amazon-cloudwatch-dashboards) |
| Logs centralizados, busca, métricas a partir de logs | [CloudWatch Logs](#amazon-cloudwatch-logs) |
| Memória, disco e arquivos de log de servidores | [CloudWatch Agent](#cloudwatch-agent) |
| Testar o site/API 24 h como um usuário | [CloudWatch Synthetics](#cloudwatch-synthetics) |
| Containers, Lambda, APM com SLOs, usuários reais | [Insights e Application Signals](#cloudwatch-insights-e-application-signals) |
| Achar o gargalo entre microsserviços | [AWS X-Ray](#aws-x-ray) |
| Reagir a mudanças de estado e chamadas de API | [EventBridge](#eventbridge-para-monitoramento) |
| Incidentes e manutenções da AWS que me afetam | [AWS Health](#aws-health) |
| Observabilidade em várias contas | [Monitoramento multi-conta](#monitoramento-multi-conta) |
| Remediação automática sem causar um incidente maior | [Remediação com limites de segurança](#remediação-com-limites-de-segurança) |
| Tokens, latência, agentes e drift de modelos | [Monitoramento de IA e ML](#monitoramento-de-cargas-de-ia-e-ml) |
| Reduzir o custo de logs, métricas e traces | [Observabilidade com custo controlado](#observabilidade-com-custo-controlado) |

[↑ Índice](#índice)

### Métricas, alarmes e dashboards

| Pergunta do cenário | Solução |
|---|---|
| Memória e disco do EC2 não aparecem | [CloudWatch Agent](#métricas-padrão-detalhadas-e-custom) |
| Auto Scaling lento, granularidade maior | [Detailed monitoring e alta resolução](#métricas-padrão-detalhadas-e-custom) |
| Métricas custom baratas na Lambda | [EMF](#métricas-padrão-detalhadas-e-custom) |
| Exportar métricas para Datadog/Splunk/S3 | [Metric streams](#anomaly-detection-e-metric-streams) |
| Limite variável por horário (sazonalidade) | [Anomaly detection](#anomaly-detection-e-metric-streams) |
| Evitar alarme por pico, métrica que some | [Avaliação do alarme](#como-um-alarme-é-avaliado) |
| Recuperar instância após falha do host | [EC2 recover](#ações-dos-alarmes) |
| Muitos alertas para o mesmo incidente, manutenção | [Composite alarms](#composite-alarms) |
| Painel compartilhado, várias Regions | [Dashboards](#amazon-cloudwatch-dashboards) |

[↑ Índice](#índice)

### Logs, agent e testes sintéticos

| Pergunta do cenário | Solução |
|---|---|
| Retenção, KMS, custo de logs | [Organização e classes](#organização-retenção-e-classes) |
| Alarme a partir de erro no log, investigar, PII | [Metric filters e Insights](#metric-filters-logs-insights-e-live-tail) |
| Logs para o S3 contínuo ou pontual, OpenSearch | [Export vs. subscription](#export-para-o-s3-e-subscription-filters) |
| Logs de várias contas e Regions em uma conta | [Agregação](#agregação-de-logs-entre-contas-e-regions) |
| Instalar e configurar o agente na frota | [Agent + Systems Manager](#integração-com-o-systems-manager) |
| Testar o fluxo do usuário continuamente | [Synthetics](#o-que-é-o-synthetics) |
| Containers, Lambda, APM, RUM | [Insights e Application Signals](#cloudwatch-insights-e-application-signals) |

[↑ Índice](#índice)

### Traces, eventos e multi-conta

| Pergunta do cenário | Solução |
|---|---|
| Qual serviço está lento? Filtrar por cliente | [X-Ray](#o-que-é-o-x-ray) |
| Instrumentar Lambda, ECS, EC2; OpenTelemetry | [Instrumentação](#instrumentação-e-integrações) |
| Root login, remediação automática, cron | [EventBridge](#eventbridge-para-monitoramento) |
| Manutenção da AWS, access key exposta | [AWS Health](#o-que-é-o-aws-health) |
| Contas de log archive, observabilidade e segurança | [Contexto multi-conta](#contexto-observabilidade-em-uma-organização) |
| Dashboards e alarmes sobre várias contas | [Cross-account observability](#cross-account-observability) |

[↑ Índice](#índice)
