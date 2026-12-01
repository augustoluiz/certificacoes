---
titulo: Data Engineering
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - Amazon Kinesis Data Streams
  - Amazon Data Firehose
  - Amazon Managed Service for Apache Flink
  - Amazon MSK
  - AWS Batch
  - Amazon EMR
  - AWS Glue
  - AWS Lake Formation
  - Amazon S3 Tables (Apache Iceberg)
  - Amazon AppFlow
  - AWS Clean Rooms
  - Amazon Redshift
  - Amazon Athena
  - Amazon QuickSight
criado-em: 2026-11-30
atualizado-em: 2026-12-01
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, data-engineering, analytics, big-data, streaming, kinesis, firehose, flink, kafka, msk, batch, emr, spark, glue, etl, data-lake, lake-formation, data-warehouse, redshift, athena, quicksight, lakehouse, iceberg, appflow, clean-rooms]
---

# Data Engineering

> **Escopo:** fundamentos de engenharia de dados (OLTP vs. OLAP, batch vs. streaming, ETL/ELT, data lake e data warehouse, formatos colunares e particionamento), ingestão e processamento de streams (Kinesis Data Streams, Data Firehose, Managed Service for Apache Flink, MSK), processamento em lote e big data (AWS Batch, EMR e as estratégias para rodar jobs), catálogo, ETL e governança (Glue, Lake Formation), análise e visualização (Redshift, Athena, QuickSight) e os pipelines de ponta a ponta que juntam esses serviços.
>
> **Por que cai na prova:** a SAP-C03 cobra a escolha do serviço certo para cada etapa de um pipeline de dados. Os cenários típicos são:
>
> - **ingerir milhões de eventos** em tempo real (Kinesis ou MSK) e entregá-los no S3 **sem código** (Firehose);
> - **montar um data lake** no S3 com catálogo (Glue) e **permissões por coluna e linha** entre contas (Lake Formation);
> - **consultar dados no S3 com SQL** gastando pouco (Athena com Parquet e partições);
> - escolher entre **Athena, Redshift e EMR**;
> - rodar **jobs longos e baratos** (Batch com Spot, EMR com task nodes Spot);
> - garantir **DR** de um data warehouse (snapshots cross-region do Redshift com KMS).

## Índice

- **Fundamentos:** [Fundamentos de engenharia de dados](#fundamentos-de-engenharia-de-dados)
- **Streaming:** [Amazon Kinesis Data Streams](#amazon-kinesis-data-streams) · [Amazon Data Firehose](#amazon-data-firehose) · [Amazon Managed Service for Apache Flink](#amazon-managed-service-for-apache-flink) · [Amazon MSK](#amazon-msk)
- **Processamento em lote:** [AWS Batch](#aws-batch) · [Amazon EMR](#amazon-emr)
- **Catálogo, ETL e governança:** [AWS Glue](#aws-glue) · [AWS Lake Formation](#aws-lake-formation)
- **Lakehouse, SaaS e colaboração:** [Lakehouse com Apache Iceberg](#lakehouse-com-apache-iceberg) · [Amazon AppFlow](#amazon-appflow) · [AWS Clean Rooms](#aws-clean-rooms)
- **Análise e visualização:** [Amazon Redshift](#amazon-redshift) · [Amazon Athena](#amazon-athena) · [Amazon QuickSight](#amazon-quicksight)
- **Arquitetura:** [Pipelines de dados de ponta a ponta](#pipelines-de-dados-de-ponta-a-ponta)
- **Ver também:** [Amazon S3](storage.md#amazon-simple-storage-service-s3) · [AWS DataSync](storage.md#aws-datasync) · [AWS Data Exchange](storage.md#aws-data-exchange) · [Amazon DynamoDB](databases.md#amazon-dynamodb) · [Amazon OpenSearch Service](databases.md#amazon-opensearch-service) · [Amazon Timestream](databases.md#amazon-timestream) · [Amazon DocumentDB](databases.md#amazon-documentdb) · [AWS Step Functions](service-communication.md#aws-step-functions) · [Padrões de integração](service-communication.md#padrões-de-integração) · [High Performance Computing](compute-and-load-balancing.md#high-performance-computing-hpc) · [Amazon Security Lake](security.md#amazon-security-lake)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** [visão geral dos temas no NotebookLM](https://notebooklm.link.google/7kdhsP2VpAGD) (requer login no Google).

## Fundamentos de engenharia de dados

### Contexto: o que é engenharia de dados

Toda aplicação gera dados: pedidos, cliques, logs, leituras de sensores, eventos de pagamento. Esses dados nascem no **banco da aplicação** (RDS, DynamoDB) ou como **eventos**, organizados para atender a aplicação: gravar um pedido rápido, buscar um cliente pelo ID. Só que a empresa quer fazer **outras perguntas** sobre eles:

- quanto vendemos por região no último trimestre;
- quais clientes estão prestes a cancelar;
- se existe uma fraude acontecendo agora.

Fazer essas perguntas no banco de produção é lento e atrapalha a aplicação. A **engenharia de dados** é a disciplina de levar os dados de onde eles nascem até onde eles podem ser analisados:

- **coletar** dos sistemas de origem;
- **armazenar** de forma barata e durável;
- **transformar** (limpar, juntar, agregar);
- **disponibilizar** para analistas, dashboards e modelos de machine learning.

Esse caminho se chama **pipeline de dados**.

Em uma arquitetura serverless, você já faz uma parte disso sem dar esse nome: uma Lambda que lê um DynamoDB Stream e grava um resumo em outra tabela é um pipeline pequeno. A diferença na engenharia de dados é a **escala** (terabytes ou petabytes, milhões de eventos por segundo) e a **variedade** de fontes. Por isso existem serviços específicos para cada etapa.

Alguns termos aparecem o tempo todo:

- **Dado estruturado, semiestruturado e não estruturado:**
  - **estruturado:** tabelas com colunas fixas (um banco relacional, um CSV);
  - **semiestruturado:** tem estrutura, mas flexível (JSON, logs, Avro);
  - **não estruturado:** imagens, vídeos, PDFs.
- **Schema:** a descrição da estrutura dos dados (colunas e tipos).
  - **Schema-on-write:** o schema é imposto **na gravação**, como em um banco relacional; o dado que não se encaixa é rejeitado.
  - **Schema-on-read:** os arquivos são gravados **como chegaram**, e o schema é aplicado **na leitura**, como faz o Athena sobre arquivos no S3.
- **Metadados:** dados sobre os dados (onde estão os arquivos, quais colunas têm, como estão particionados). Ficam em um **catálogo**.
- **Big data:** volumes grandes demais para uma única máquina. A solução é **dividir o trabalho entre muitas máquinas** (processamento distribuído), como fazem o EMR, o Glue e o Redshift.

[↑ Índice](#índice)

### OLTP vs. OLAP: bancos para a aplicação e bancos para análise

- **OLTP** (*Online Transaction Processing*):
  - é o banco **da aplicação**, com muitas operações pequenas e rápidas: inserir um pedido, atualizar um saldo, buscar um cliente;
  - cada operação toca **poucas linhas, mas todas as colunas** delas;
  - exemplos: RDS, Aurora, DynamoDB.
- **OLAP** (*Online Analytical Processing*):
  - é o banco **de análise**, com poucas consultas, mas enormes: "soma das vendas por mês e região nos últimos 3 anos";
  - cada consulta lê **milhões de linhas, mas poucas colunas**;
  - exemplos: Redshift, e o Athena sobre arquivos Parquet.

Essa diferença de padrão de acesso muda a forma de guardar os dados no disco:

- **Armazenamento por linha (OLTP):** os valores de uma linha ficam juntos. Buscar o pedido 102 inteiro é uma leitura só.
- **Armazenamento colunar (OLAP):** os valores de **uma coluna** ficam juntos. Somar a coluna `valor` lê só aquele bloco e ignora as outras colunas. Como os valores de uma coluna são parecidos entre si, eles também **comprimem muito melhor**.

![Diagrama Data Engineering - Armazenamento por linha (OLTP) vs. colunar (OLAP)](./img/data-engineering/data-engineering-01.png)

> **Obs:** é por isso que a prova sempre separa os dois mundos: **não** se roda relatório pesado no banco de produção. Os dados são **copiados** para um ambiente de análise (data lake ou data warehouse), em lote ou continuamente.

[↑ Índice](#índice)

### Batch vs. streaming

- **Batch (lote):**
  - os dados são **acumulados** por um período e processados **de uma vez**, em um horário (ex: todo dia às 02:00);
  - é simples, barato e eficiente para grandes volumes;
  - a resposta chega com **atraso** de horas (D+1).
- **Streaming (fluxo contínuo):**
  - cada evento é processado **assim que chega**, em segundos ou milissegundos;
  - atende casos como detecção de fraude, alertas, dashboards ao vivo e recomendações em tempo real;
  - é mais complexo: o processamento nunca termina, precisa lidar com eventos atrasados e fora de ordem, e guardar estado (ex: "contagem dos últimos 5 minutos").
- **Near real-time (quase tempo real):** um meio-termo comum, com **micro-lotes** de segundos ou minutos. O **Data Firehose** trabalha assim, com buffer de até alguns minutos.

![Diagrama Data Engineering - Batch vs. streaming](./img/data-engineering/data-engineering-02.png)

| | Batch | Streaming |
|---|---|---|
| Latência | Minutos a horas | Milissegundos a segundos |
| Volume por execução | Grande e limitado (o lote) | Contínuo e ilimitado |
| Complexidade | Menor | Maior (estado, janelas, ordem) |
| Serviços na AWS | Glue, EMR, Batch, Redshift (COPY), Athena | Kinesis Data Streams, MSK, Managed Flink, Lambda |
| Exemplo | Relatório diário de vendas | Alerta de fraude no cartão |

[↑ Índice](#índice)

### ETL e ELT

O "T" do pipeline, a **transformação**, pode acontecer antes ou depois de carregar o destino:

- **ETL** (*Extract, Transform, Load*):
  - os dados são **extraídos** da origem, **transformados** fora do destino (limpeza, junção, agregação, conversão de formato) e só então **carregados** no destino já prontos;
  - na AWS, a transformação roda no **Glue** ou no **EMR** (Spark).
- **ELT** (*Extract, Load, Transform*):
  - os dados são carregados **brutos** no destino, e a transformação acontece **dentro dele**, com SQL;
  - é o padrão moderno com warehouses potentes como o **Redshift**: o dado entra com `COPY`, zero-ETL ou DMS, e é transformado com SQL e materialized views.

![Diagrama Data Engineering - ETL vs. ELT](./img/data-engineering/data-engineering-03.png)

- **Zero-ETL:** integrações gerenciadas que **replicam** os dados de um banco operacional para o destino analítico **sem você escrever pipeline**. Exemplos: Aurora, RDS e DynamoDB para o Redshift; DynamoDB para o OpenSearch. Na prova, "sem construir nem manter pipelines de ETL" aponta para zero-ETL.

[↑ Índice](#índice)

### Data lake, data warehouse e lakehouse

- **Data warehouse:**
  - um banco **OLAP** com dados **estruturados e já modelados** (schema-on-write), otimizado para SQL rápido e BI;
  - é caro por GB armazenado, mas muito rápido;
  - na AWS: **Redshift**.
- **Data lake:**
  - um repositório central que guarda **qualquer dado**, em qualquer formato e em qualquer volume, **como ele chegou** (schema-on-read);
  - é barato e flexível, e vários motores leem os mesmos arquivos (SQL, Spark, ML);
  - na AWS: **S3** + **Glue Data Catalog** + **Lake Formation**.
- **Lakehouse:**
  - a combinação dos dois: arquivos abertos no S3, com recursos de warehouse (transações ACID, UPDATE e DELETE, *time travel*);
  - usa formatos de tabela como **Apache Iceberg**, que o Athena, o Glue, o EMR e o Redshift leem;
  - o **Amazon S3 Tables** oferece tabelas Iceberg gerenciadas.

O data lake costuma ser organizado em **zonas** (ou camadas), cada uma em um bucket ou prefixo:

- **raw** (*bronze*): o dado como chegou;
- **processed** (*silver*): limpo, deduplicado, convertido para Parquet e particionado;
- **curated** (*gold*): agregado e pronto para o negócio.

Jobs do Glue ou do EMR movem os dados de uma zona para a próxima.

![Diagrama Data Engineering - Zonas de um data lake no S3](./img/data-engineering/data-engineering-04.png)

| | Data lake (S3) | Data warehouse (Redshift) |
|---|---|---|
| Dados | Qualquer formato, brutos e processados | Estruturados e modelados |
| Schema | Na leitura | Na escrita |
| Custo por GB | Muito baixo | Mais alto |
| Consulta | Athena, Redshift Spectrum, EMR, SageMaker | SQL com alto desempenho e concorrência |
| Uso típico | Guardar tudo, exploração, ML | BI, dashboards, relatórios recorrentes |

> **Obs:** na prática, as arquiteturas usam **os dois**: o data lake no S3 guarda tudo barato, e o Redshift recebe a parte que precisa de consultas rápidas e frequentes. Com o **Redshift Spectrum**, o warehouse também consulta o lake diretamente.

[↑ Índice](#índice)

### Formatos de arquivo, compressão e particionamento

Quando os dados ficam em arquivos no S3, **como** eles são gravados define quanto as consultas custam e demoram. Isso vale principalmente para o Athena e o Redshift Spectrum, que cobram **por TB lido**.

- **Formatos por linha:** **CSV** e **JSON** são fáceis de ler e gerar, mas toda consulta lê o arquivo inteiro. O **Avro** também é por linha, com schema embutido, e é muito usado em streaming (Kafka).
- **Formatos colunares:** **Parquet** e **ORC** guardam cada coluna separada, **comprimida**, com estatísticas (mínimo e máximo) por bloco. Uma consulta lê **só as colunas que usa** e pula os blocos que não interessam. É a recomendação padrão para analytics.
- **Compressão:** GZIP, Snappy, ZSTD, LZ4 etc. Menos bytes no S3 significam menos bytes lidos e consultas mais rápidas.
  - Formatos **divisíveis** (*splittable*) permitem que vários nós leiam partes do mesmo arquivo em paralelo.
  - Um CSV inteiro em GZIP **não** é divisível. Já o Parquet comprime **por bloco internamente**, então continua divisível.
- **Particionamento:** organizar os arquivos em pastas por valores de colunas usadas em filtros (ex: `ano=2026/mes=11/`).
  - O catálogo registra as **partições**.
  - Uma consulta com `WHERE ano=2026 AND mes=11` só lê aquela pasta. Esse comportamento se chama ***partition pruning***.
  - Escolha colunas de partição com **cardinalidade moderada** (data, região). Particionar por ID de cliente gera milhões de pastas minúsculas.
- **Tamanho dos arquivos:** muitos arquivos pequenos (KBs) geram overhead de abertura e listagem. O ideal são arquivos de **128 MB ou mais**. Jobs de **compactação** juntam arquivos pequenos, muito comuns em streaming.

![Diagrama Data Engineering - Particionamento e formato colunar](./img/data-engineering/data-engineering-05.png)

[↑ Índice](#índice)

### As camadas de um pipeline na AWS

Quase toda questão de dados pode ser lida como uma escolha por camada:

| Camada | Pergunta | Serviços |
|---|---|---|
| **1. Ingestão** | Como os dados chegam? Em tempo real ou em lote? | Kinesis Data Streams, Data Firehose, MSK, DMS, DataSync, AppFlow (SaaS), IoT Core, Snowball |
| **2. Armazenamento** | Onde ficam, com qual custo e formato? | S3 (data lake), Redshift (warehouse), DynamoDB/RDS (origens OLTP) |
| **3. Catálogo e governança** | Como encontrar os dados e controlar quem acessa? | Glue Data Catalog, Lake Formation |
| **4. Processamento** | Como transformar? | Glue ETL, EMR, Managed Flink, Lambda, Batch |
| **5. Análise e consumo** | Quem usa e como? | Athena, Redshift, QuickSight, OpenSearch, SageMaker |

![Diagrama Data Engineering - Camadas de um pipeline de dados na AWS](./img/data-engineering/data-engineering-06.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Relatórios pesados estão **deixando o banco de produção lento**" → copiar os dados para um ambiente analítico (read replica para casos simples; **data lake/Redshift** para analytics de verdade).
- "Guardar **qualquer tipo de dado**, barato, para análises futuras e ML" → **data lake no S3**.
- "Consultas SQL complexas, rápidas e **frequentes** para BI" → **data warehouse (Redshift)**.
- "Reduzir o **custo e o tempo** das consultas sobre o S3" → converter para **Parquet/ORC**, **comprimir**, **particionar** e evitar arquivos pequenos.
- "Replicar dados do Aurora ou do DynamoDB para analytics **sem construir pipelines**" → **zero-ETL**.
- "Resultado em **segundos**" → streaming. "Uma vez por dia" ou "no fim do mês" → batch, que é mais simples e barato.

[↑ Índice](#índice)

## Amazon Kinesis Data Streams

### Contexto: streams de dados em tempo real

Imagine uma loja online com milhões de cliques por minuto, ou uma frota de caminhões enviando a posição GPS a cada segundo. Esses eventos precisam ser:

- recebidos **sem perda**, mesmo em picos;
- processados **em ordem** (a posição de um caminhão depende da anterior);
- lidos por **vários consumidores diferentes** (um sistema calcula rotas, outro detecta atrasos, outro arquiva tudo);
- **relidos** quando um consumidor novo entra ou quando um bug obriga a reprocessar o último dia.

Uma fila como o SQS não resolve bem esse cenário, porque a mensagem é **apagada** quando o consumidor a processa e cada mensagem vai para **um** consumidor. Um **stream** funciona de outro jeito:

- é um **log ordenado e imutável** de eventos (*append-only*), guardado por um período (a **retenção**);
- cada consumidor lê **no seu próprio ritmo**, guardando a posição em que parou;
- os dados não são apagados quando lidos: eles expiram com o tempo.

É como uma gravação que vários espectadores assistem, cada um pausando e voltando quando quiser.

O **Amazon Kinesis Data Streams (KDS)** é o serviço de streams gerenciado da AWS. Na prova, ele aparece em cenários de **ingestão em tempo real** com **ordem**, **vários consumidores** e **reprocessamento** (*replay*).

[↑ Índice](#índice)

### O que é o Kinesis Data Streams

- **Registro (*record*):** a unidade de dado. É composto por três partes:
  - **partition key**, escolhida pelo produtor, que define o shard;
  - **sequence number**, atribuído pelo Kinesis, que define a ordem dentro do shard;
  - **dados**, até **1 MiB** por padrão. Desde 2025, cada stream pode aceitar registros de até **10 MiB**, para cargas grandes ocasionais.
- **Shard:** a unidade de capacidade e de ordem. Cada shard é uma sequência ordenada de registros. Um stream tem um ou mais shards.
- **Retenção:**
  - **24 horas** por padrão, configurável até **365 dias**, com custo extra;
  - enquanto o registro está retido, qualquer consumidor pode relê-lo (*replay*);
  - os dados **não podem ser apagados** individualmente: eles expiram.
- **Ordem:** garantida **dentro de um shard**, ou seja, para registros com a **mesma partition key**. Entre shards não há ordem.
- **Entrega *at-least-once*:** retries do produtor ou do consumidor podem gerar **duplicatas**. Os consumidores precisam ser **idempotentes** (ver [Padrões de integração](service-communication.md#padrões-de-integração)).
- **Segurança:**
  - criptografia em trânsito (HTTPS) e em repouso com **KMS**;
  - acesso por **IAM**;
  - **interface VPC endpoint** (PrivateLink) para tráfego privado;
  - **resource-based policies** para acesso **cross-account** sem assumir role.

![Diagrama Kinesis Data Streams - Produtores, shards e consumidores](./img/amazon-kinesis-data-streams/amazon-kinesis-data-streams-01.png)

[↑ Índice](#índice)

### Partition key, shards e capacidade

O produtor escolhe a **partition key** de cada registro (ex: o ID do sensor). O Kinesis calcula o **hash MD5** dessa chave e envia o registro para o shard dono daquela faixa de hash. A consequência:

- registros com a **mesma chave** vão sempre para o **mesmo shard**, e por isso ficam **em ordem**;
- uma chave com volume desproporcional cria um **hot shard**, que estoura o limite daquele shard enquanto os outros ficam ociosos. A solução é usar chaves de **alta cardinalidade**, ou acrescentar um sufixo aleatório quando a ordem por chave não importa.

![Diagrama Kinesis Data Streams - Partition key, hash e ordem por shard](./img/amazon-kinesis-data-streams/amazon-kinesis-data-streams-02.png)

**Modos de capacidade:**

| | Provisioned | On-demand |
|---|---|---|
| Como funciona | Você define o número de shards | O Kinesis ajusta os shards sozinho |
| Escrita | **1 MB/s ou 1.000 registros/s por shard** | Começa em 4 MB/s e escala até o **dobro do pico** dos últimos 30 dias |
| Leitura | **2 MB/s por shard** (compartilhado entre consumidores) | Proporcional à escrita |
| Escalar | **Resharding**: *split* (dividir um shard quente) ou *merge* (juntar shards frios), ou `UpdateShardCount` | Automático |
| Cobrança | Por shard-hora + PUT payload units | Por stream-hora + GB escrito e lido |
| Quando usar | Tráfego **previsível**, otimização de custo | Tráfego **imprevisível** ou novo, sem gestão de capacidade |

- **Erro de capacidade:** quando um shard passa do limite, o produtor recebe ***ProvisionedThroughputExceededException***. As soluções são:
  - retry com backoff exponencial;
  - mais shards (ou o modo on-demand);
  - corrigir a partition key, se o problema for um hot shard;
  - agregar registros com a KPL.
- **On-demand Advantage** (2025): um modo de cobrança do on-demand com compromisso mínimo de vazão na conta. Em troca, oferece preço menor por GB e **warm throughput**, que deixa o stream pronto para picos grandes imediatamente.
- Você pode trocar entre provisioned e on-demand **duas vezes a cada 24 horas**.

[↑ Índice](#índice)

### Produtores

- **AWS SDK** (`PutRecord` e `PutRecords`): o mais simples. O `PutRecords` envia até 500 registros por chamada.
- **KPL** (*Kinesis Producer Library*): uma biblioteca Java (C++ por baixo) para alto desempenho:
  - **agregação** (vários registros pequenos em um registro do Kinesis, economizando capacidade e custo);
  - **coleta** (vários registros por chamada);
  - **retries** automáticos;
  - envio **assíncrono**. Em troca, adiciona um pequeno atraso (`RecordMaxBufferedTime`).
- **Kinesis Agent:** um agente Java instalado em servidores Linux que **monitora arquivos de log** e os envia para o Kinesis ou para o Firehose.
- **Integrações de serviços:**
  - **CloudWatch Logs** (*subscription filter*);
  - **IoT Core** (regras);
  - **API Gateway** (integração direta, sem Lambda);
  - **DynamoDB** (Kinesis Data Streams for DynamoDB);
  - **DMS** (CDC de bancos);
  - **EventBridge Pipes**;
  - logs em tempo real do **CloudFront**.

[↑ Índice](#índice)

### Consumidores: shared throughput e enhanced fan-out

Há dois modos de leitura:

- **Shared throughput (padrão):**
  - os consumidores fazem **pull** com `GetRecords`;
  - os **2 MB/s de leitura do shard são divididos** entre todos os consumidores, com limite de 5 chamadas `GetRecords` por segundo por shard;
  - com 3 consumidores, cada um recebe ~0,67 MB/s, e a latência fica em ~200 ms;
  - é barato e funciona bem com poucos consumidores.
- **Enhanced fan-out (EFO):**
  - o Kinesis faz **push** para cada consumidor registrado (`SubscribeToShard`, sobre HTTP/2);
  - cada consumidor ganha **2 MB/s próprios por shard**, com latência de ~70 ms;
  - aceita até 20 consumidores registrados por stream;
  - tem custo extra por consumidor-shard-hora e por GB lido;
  - use quando houver **muitos consumidores** ou quando a **latência** importar.

![Diagrama Kinesis Data Streams - Shared throughput vs. enhanced fan-out](./img/amazon-kinesis-data-streams/amazon-kinesis-data-streams-03.png)

**Tipos de consumidor:**

- **Lambda (event source mapping):** o serviço Lambda faz o polling do stream e invoca a função com **lotes** de registros. É a forma serverless mais comum.
  - **Batch size** (até 10.000 registros) e **batch window** (até 300 s) controlam o tamanho dos lotes.
  - O **parallelization factor** (1 a 10) processa até 10 lotes do **mesmo shard** em paralelo, mantendo a ordem **por partition key**.
  - **Erros:**
    - um lote que falha é **repetido até dar certo ou expirar**, e isso **trava o shard** (os registros seguintes esperam);
    - para não travar, configure **bisect batch on function error** (divide o lote para isolar o registro ruim), **maximum retry attempts**, **maximum record age** e **report batch item failures**;
    - mande os lotes descartados para um **on-failure destination** (SQS, SNS ou S3).
  - **Tumbling windows** de até 15 min permitem agregações simples com estado entre invocações.
  - A Lambda também pode usar **enhanced fan-out**.
- **KCL** (*Kinesis Client Library*): uma biblioteca para apps em EC2, ECS ou EKS.
  - Distribui os shards entre os **workers** por meio de **leases** guardados em uma **tabela do DynamoDB**, criada pela própria KCL.
  - Cada worker grava um **checkpoint** (o último registro processado). Se um worker cai, outro assume o lease e continua do checkpoint.
  - Cada shard é lido por **um** worker de cada aplicação. Mais workers do que shards não aumenta o paralelismo.
  - A tabela do DynamoDB precisa de capacidade suficiente. *Throttling* nela atrasa o consumo.
- **Data Firehose:** entrega o stream no S3, no Redshift, no OpenSearch e em outros destinos, sem código.
- **Managed Service for Apache Flink:** processamento com estado, janelas e SQL.
- **Glue Streaming ETL**, **EMR (Spark Streaming)** e **EventBridge Pipes** também leem o stream.

![Diagrama Kinesis Data Streams - Lambda event source mapping e KCL](./img/amazon-kinesis-data-streams/amazon-kinesis-data-streams-04.png)

[↑ Índice](#índice)

### Monitoramento e operação

- **`GetRecords.IteratorAgeMilliseconds`** (ou **`IteratorAge`** na Lambda): a idade do registro mais antigo ainda não lido. Se ela **cresce**, o consumidor está **ficando para trás** e pode **perder dados** quando a retenção expirar. As soluções:
  - aumentar o paralelismo (mais shards, parallelization factor);
  - usar enhanced fan-out;
  - otimizar o consumidor;
  - aumentar a retenção.
- **`WriteProvisionedThroughputExceeded`** e **`ReadProvisionedThroughputExceeded`:** throttling na escrita ou na leitura.
- **Enhanced shard-level metrics:** métricas por shard, para achar **hot shards**.

[↑ Índice](#índice)

### Kinesis Data Streams vs. SQS

| | Kinesis Data Streams | SQS |
|---|---|---|
| Modelo | **Stream** (log retido) | **Fila** (mensagem apagada após o processamento) |
| Consumidores | **Vários**, cada um lê tudo no seu ritmo | Cada mensagem vai para **um** consumidor |
| Reprocessar (*replay*) | **Sim**, durante a retenção (até 365 dias) | Não (exceto redrive da DLQ) |
| Ordem | Por shard (partition key) | Standard: sem ordem. FIFO: por message group |
| Escala | Por shards (ou on-demand) | Praticamente ilimitada (Standard), sem provisionar |
| Uso típico | Telemetria, clickstream, logs, analytics em tempo real | Desacoplar serviços, filas de trabalho |

[↑ Índice](#índice)

### Dicas para a prova

- "Ingerir **milhões de eventos em tempo real**, com **vários consumidores** e **reprocessamento**" → **Kinesis Data Streams**.
- "Processar eventos **na ordem** por dispositivo, cliente ou pedido" → **partition key** com o ID. A ordem vale **por shard**.
- "*ProvisionedThroughputExceeded*" → **hot shard** (melhore a partition key), mais shards ou **on-demand**, retries com backoff, **KPL** com agregação.
- "Tráfego imprevisível, sem gerenciar shards" → **modo on-demand**.
- "**Vários consumidores** competindo pela leitura, latência alta" → **enhanced fan-out**.
- "**IteratorAge** subindo" → o consumidor não acompanha o stream: aumente o paralelismo e revise erros que travam o shard.
- "Um registro inválido **trava** o processamento na Lambda" → **bisect batch**, **maximum retry attempts**, **on-failure destination**.
- "Guardar os eventos por **mais de 24 h** para reprocessar" → aumentar a **retenção** (até 365 dias).
- "Entregar o stream no **S3** sem código" → **Kinesis Data Streams → Data Firehose**.

[↑ Índice](#índice)

## Amazon Data Firehose

### Contexto: entregar streams sem escrever consumidores

Muitas vezes o objetivo de um stream é simplesmente **levar os dados para algum lugar**: arquivar no S3, carregar no Redshift, indexar no OpenSearch, enviar para o Splunk. Com o Kinesis Data Streams, isso exige escrever e operar um consumidor que:

- agrupa os registros em arquivos de bom tamanho;
- comprime e converte o formato;
- trata falhas e retries.

O **Amazon Data Firehose** (antigo **Kinesis Data Firehose**) faz esse trabalho: é um serviço **totalmente gerenciado e serverless** de **entrega** de streams. Você configura a origem, o destino e algumas transformações, e ele cuida do resto, escalando automaticamente. Ele **não guarda** os dados nem permite replay: recebe, faz buffer, transforma e entrega.

Na prova, a palavra-chave é "**near real-time**" (quase tempo real): por causa do buffer, os dados chegam ao destino com atraso de segundos a minutos.

[↑ Índice](#índice)

### O que é o Firehose

- **Origens:**
  - **Direct PUT**: apps com o SDK, o Kinesis Agent ou o KPL;
  - **Kinesis Data Streams**;
  - **Amazon MSK**;
  - serviços que publicam direto no Firehose: **CloudWatch Logs**, **EventBridge**, **SNS**, **IoT Core**, logs do **WAF**, VPC Flow Logs e outros.
- **Destinos:**
  - **Amazon S3**, inclusive **tabelas Apache Iceberg** (e S3 Tables);
  - **Redshift**: o Firehose grava no S3 e executa um `COPY`;
  - **OpenSearch Service** e **OpenSearch Serverless**;
  - **Splunk**, **Snowflake**;
  - **endpoints HTTP** e parceiros (Datadog, New Relic, MongoDB, Dynatrace etc.).
- **Cobrança:** por **GB ingerido**, mais as conversões de formato e o particionamento dinâmico. Não há capacidade para provisionar.
- **Tamanho máximo de registro:** ~1.000 KiB.
- **Backup e falhas:**
  - pode gravar **todos os registros originais** em um bucket S3 de backup;
  - os registros que falham na entrega ou na transformação vão para um **prefixo de erro** no S3, e nada se perde silenciosamente.

![Diagrama Data Firehose - Origens, etapas de processamento e destinos](./img/amazon-data-firehose/amazon-data-firehose-01.png)

[↑ Índice](#índice)

### Buffer, transformação e conversão de formato

- **Buffer:** o Firehose acumula os registros e entrega quando **o primeiro limite** é atingido:
  - **tamanho** (1 a 128 MB, conforme o destino);
  - **intervalo** (0 a 900 s). Com **zero buffering**, a entrega acontece em segundos.

  Com **tráfego alto**, o limite de tamanho é atingido primeiro. Com **tráfego baixo**, vale o limite de tempo. Buffers maiores geram arquivos maiores no S3 (melhores para consulta) em troca de mais latência.
- **Transformação com Lambda:** o Firehose invoca uma função com lotes de registros para converter (ex: CSV → JSON), enriquecer ou filtrar. A função devolve cada registro como `Ok`, `Dropped` ou `ProcessingFailed`.
- **Conversão de formato:** converte **JSON** para **Parquet** ou **ORC** antes de gravar no S3, usando o schema de uma **tabela do Glue Data Catalog**. É o caminho mais simples para um data lake eficiente para o Athena.
- **Compressão:** GZIP, ZIP, Snappy e Snappy compatível com Hadoop para o S3. Para carregar no Redshift, use **GZIP**.
- **Particionamento dinâmico:**
  - por padrão, o Firehose grava no S3 com prefixos pela **data de chegada** (`AAAA/MM/DD/HH/`);
  - com o **particionamento dinâmico**, ele extrai chaves **do conteúdo** do registro (com JQ ou com a Lambda) e monta prefixos como `cliente=acme/data=2026-11-28/`;
  - as consultas no Athena passam a ler só a partição necessária.

![Diagrama Data Firehose - Particionamento dinâmico no S3](./img/amazon-data-firehose/amazon-data-firehose-02.png)

[↑ Índice](#índice)

### Firehose vs. Kinesis Data Streams

| | Kinesis Data Streams | Data Firehose |
|---|---|---|
| Papel | **Armazenar** o stream para consumidores | **Entregar** o stream em destinos |
| Latência | **Tempo real** (~70 a 200 ms) | **Near real-time** (buffer de 0 a 900 s) |
| Capacidade | Shards (provisioned) ou on-demand | Totalmente automática |
| Retenção e replay | 24 h a 365 dias, com replay | **Não guarda**, sem replay |
| Consumidores | Código próprio (Lambda, KCL, Flink…) | Destinos gerenciados (S3, Redshift, OpenSearch, Splunk, HTTP…) |
| Transformação | No consumidor | Lambda, conversão Parquet/ORC, particionamento dinâmico |
| Cobrança | Shard-hora ou stream-hora + GB | Por GB ingerido |

> **Obs:** o Firehose **não é uma fonte** para outros consumidores: o Spark e a KCL **não leem** do Firehose. Quando há consumidores em tempo real **e** arquivamento, o padrão é **Kinesis Data Streams** como origem, com o **Firehose** como **um dos consumidores**.

[↑ Índice](#índice)

### Dicas para a prova

- "Carregar dados de streaming no **S3, Redshift, OpenSearch ou Splunk**, **sem gerenciar** infraestrutura nem código de consumidor" → **Data Firehose**.
- "**Near real-time**", "latência de até alguns minutos é aceitável" → **Firehose**. "Tempo real", "milissegundos" → **Kinesis Data Streams**.
- "Converter JSON em **Parquet** no caminho para o S3" → **conversão de formato** do Firehose, com schema do Glue.
- "Arquivos no S3 organizados **por cliente** ou por um campo do evento" → **particionamento dinâmico**.
- "Transformar ou filtrar registros no caminho" → **Lambda de transformação**.
- "Muitos arquivos pequenos no S3" → aumentar o **buffer** (tamanho e intervalo).
- "Não perder registros que falharam na entrega" → **backup e prefixo de erro no S3**.
- "Logs do CloudWatch de várias contas em um bucket central" → **subscription filter** → **Firehose** → S3.

[↑ Índice](#índice)

## Amazon Managed Service for Apache Flink

### Contexto: processamento de streams com estado

Ler um evento e reagir a ele (uma Lambda por registro) resolve muitos casos. Mas várias perguntas de streaming exigem olhar **um conjunto de eventos ao longo do tempo**:

- "quantos cliques por página no **último minuto**?";
- "a temperatura deste sensor está **acima da média dos últimos 10 minutos**?";
- "este cartão fez **5 compras em 2 minutos** em países diferentes?".

Para responder, o processamento precisa de **estado**: guardar contagens, médias e janelas abertas entre um evento e outro, sem perder nada se uma máquina cair. Alguns conceitos:

- **Janela (*window*):** o recorte de tempo sobre o qual a agregação é feita.
  - **Tumbling:** janelas fixas e sem sobreposição (ex: um total por minuto).
  - **Sliding/hopping:** janelas que se sobrepõem (ex: os últimos 2 minutos, recalculados a cada 1 minuto).
  - **Session:** a janela fecha depois de um período sem eventos (ex: uma sessão de navegação).
- **Event time vs. processing time:** o momento em que o evento **aconteceu** e o momento em que ele **chegou**. Eventos atrasados ou fora de ordem são normais. Os motores de streaming usam ***watermarks*** para decidir quando uma janela pode ser fechada.
- ***Exactly-once*:** o resultado conta cada evento **exatamente uma vez**, mesmo com falhas. O Flink consegue isso com **checkpoints** do estado.

![Diagrama Managed Service for Apache Flink - Tipos de janela](./img/amazon-managed-service-for-apache-flink/amazon-managed-service-for-apache-flink-02.png)

O **Apache Flink** é o framework open source mais usado para esse tipo de processamento. O **Amazon Managed Service for Apache Flink** (antigo **Kinesis Data Analytics for Apache Flink**) roda aplicações Flink **sem gerenciar cluster**.

[↑ Índice](#índice)

### O que é o Managed Service for Apache Flink

- **Linguagens:** Java, Scala, Python e **SQL** (Flink SQL e Table API).
- **Studio notebooks** (baseados em Apache Zeppelin): para escrever consultas SQL interativas sobre o stream e depois publicá-las como aplicação.
- **Origens e destinos:**
  - lê do **Kinesis Data Streams** e do **MSK** (e de outras fontes, por conectores);
  - grava no **Kinesis Data Streams**, no **Data Firehose**, no **S3**, no **OpenSearch**, no DynamoDB e em outros destinos.
- **Capacidade:** medida em **KPUs** (1 vCPU e 4 GB de memória cada), com **auto scaling**. A cobrança é por KPU-hora.
- **Estado e recuperação:**
  - **checkpoints** automáticos e **snapshots** (manuais ou automáticos) do estado;
  - em caso de falha ou atualização, a aplicação **retoma do ponto em que parou**, com semântica exactly-once.
- **Rede:** pode rodar dentro de uma **VPC** para acessar recursos privados.

![Diagrama Managed Service for Apache Flink - Aplicação com estado entre Kinesis/MSK e destinos](./img/amazon-managed-service-for-apache-flink/amazon-managed-service-for-apache-flink-01.png)

**Casos de uso típicos:**

- **analytics em tempo real**: métricas por janela, rankings, dashboards;
- **detecção de anomalias** e de fraude;
- **ETL de streaming**: limpar, enriquecer e juntar streams antes de gravar no S3 ou no OpenSearch;
- **juntar dois streams** (ex: pedidos com pagamentos).

> **Obs:** o **Kinesis Data Analytics for SQL Applications**, a versão antiga baseada só em SQL, foi **descontinuado**: não aceita novas aplicações desde outubro de 2025, e as aplicações existentes foram removidas a partir de janeiro de 2026. Questões antigas que citam "Kinesis Data Analytics" para SQL em tempo real hoje correspondem ao **Managed Service for Apache Flink** (ou ao **Studio**).

[↑ Índice](#índice)

### Flink vs. Lambda para streams

| | Lambda (event source mapping) | Managed Service for Apache Flink |
|---|---|---|
| Modelo | Uma invocação por lote, sem estado entre lotes (salvo tumbling windows simples) | Aplicação contínua, **com estado** |
| Janelas e joins | Limitados | Completos (tumbling, sliding, session, joins entre streams) |
| Exactly-once | Não (at-least-once, idempotência por sua conta) | Sim, com checkpoints |
| Duração | Até 15 min por invocação | Roda sem parar |
| Quando usar | Reagir a cada evento, transformações simples | Agregações por tempo, detecção de padrões, ETL de streaming complexo |

[↑ Índice](#índice)

### Dicas para a prova

- "Agregações **em tempo real** por janela de tempo", "detecção de anomalias no stream", "SQL sobre streams" → **Managed Service for Apache Flink**.
- "Rodar aplicações **Apache Flink** existentes sem gerenciar cluster" → **Managed Service for Apache Flink**.
- "Explorar o stream com SQL de forma **interativa**" → **Studio notebooks**.
- Pipeline clássico: **Kinesis Data Streams → Flink → Kinesis Data Streams/Firehose → S3, OpenSearch ou Lambda**.
- "Kinesis Data Analytics" em questões antigas → hoje é o **Managed Service for Apache Flink**.

[↑ Índice](#índice)

## Amazon MSK

### Contexto: Apache Kafka

O **Apache Kafka** é a plataforma de streaming open source mais usada no mercado, e é a alternativa ao Kinesis quando a empresa já usa Kafka ou quer o ecossistema dele. Os conceitos são parecidos com os do Kinesis, com outros nomes:

- **Broker:** um servidor do cluster Kafka. Um cluster tem vários brokers, espalhados em AZs.
- **Tópico (*topic*):** o stream lógico (ex: `pedidos`), dividido em **partições**.
- **Partição:** a unidade de **paralelismo** e de **ordem**, equivalente ao shard do Kinesis. A chave da mensagem define a partição. Cada partição tem um **líder** e **réplicas** em outros brokers (o **fator de replicação**, normalmente 3). Se o broker líder cai, uma réplica assume.
- **Consumer group:** um grupo de consumidores que divide as partições entre si. Cada partição é lida por um consumidor do grupo. **Grupos diferentes** leem os mesmos dados de forma **independente**.
- **Offset:** a posição de leitura de cada grupo em cada partição, guardada no próprio Kafka.
- **Retenção:** configurável por tempo ou tamanho, sem limite fixo (o dado fica em disco enquanto você quiser pagar).
- **Kafka Connect:** um framework de **conectores** prontos para **trazer dados** para o Kafka (*source*, ex: CDC de bancos com **Debezium**) e **levar dados** do Kafka para outros sistemas (*sink*, ex: S3, OpenSearch).

![Diagrama MSK - Brokers, partições, réplicas e consumer groups](./img/amazon-msk/amazon-msk-01.png)

[↑ Índice](#índice)

### O que é o MSK

O **Amazon MSK** (*Managed Streaming for Apache Kafka*) é o **Kafka gerenciado** na AWS. Ele cria e opera os brokers, recupera falhas, aplica patches e mantém a compatibilidade com as APIs do Kafka. As aplicações continuam usando os **clientes Kafka normais**.

- **MSK Provisioned:**
  - você escolhe o tipo e o número de brokers, que ficam nas **suas subnets privadas**, em **2 ou 3 AZs**;
  - **brokers Standard** guardam os dados em **EBS** (escalável), com opção de **tiered storage**, uma camada barata para retenção longa;
  - **brokers Express** (2024) têm **até 3× mais vazão** por broker, escalam até 20× mais rápido, usam **armazenamento ilimitado e pago por uso**, sem provisionar disco, e exigem 3 AZs;
  - os clusters novos usam o modo **KRaft**, sem o ZooKeeper.
- **MSK Serverless:** Kafka **sem gerenciar capacidade**. O MSK provisiona e escala computação e armazenamento. É ideal para cargas variáveis ou para começar, com algumas limitações (autenticação só por IAM, cotas por cluster).
- **MSK Connect:** roda conectores **Kafka Connect** gerenciados, com auto scaling.
- **MSK Replicator:** replica tópicos, offsets e configurações entre clusters MSK, **na mesma Region ou entre Regions**, para DR e agregação.
- **Segurança:**
  - **autenticação:** **IAM access control**, **SASL/SCRAM** (credenciais no Secrets Manager), **mTLS** (certificados da ACM Private CA) ou sem autenticação;
  - **criptografia:** **TLS** em trânsito (texto puro também é permitido entre clientes e brokers) e **KMS** em repouso;
  - **acesso privado:** **multi-VPC private connectivity** (PrivateLink) para clientes em outras VPCs e contas.
- **Tamanho de mensagem:** 1 MB por padrão, configurável para mais (ex: 10 MB) nos brokers Standard.

**Consumidores do MSK:**

- **Lambda** (event source mapping, com MSK ou Kafka autogerenciado);
- **Managed Service for Apache Flink**;
- **Data Firehose** (MSK como origem, entregando no S3 e em outros destinos);
- **Glue Streaming ETL** e **EMR** (Spark Streaming);
- aplicações com clientes Kafka em EC2, ECS ou EKS.

![Diagrama MSK - Ecossistema: produtores, MSK Connect, consumidores e MSK Replicator](./img/amazon-msk/amazon-msk-02.png)

[↑ Índice](#índice)

### Kinesis Data Streams vs. MSK

| | Kinesis Data Streams | Amazon MSK |
|---|---|---|
| Tecnologia | Proprietária da AWS (APIs do Kinesis) | **Apache Kafka** open source (APIs do Kafka) |
| Unidade de paralelismo | **Shard** | **Partição** de um tópico |
| Escalar | Split e merge de shards, ou on-demand | **Só adicionar partições** (não dá para remover), ou Serverless/Express |
| Tamanho de mensagem | 1 MiB (até 10 MiB, configurável) | 1 MB por padrão, configurável para mais |
| Retenção | 24 h a 365 dias | Configurável, sem limite fixo (EBS, tiered storage ou Express) |
| Criptografia em trânsito | TLS | TLS ou texto puro |
| Criptografia em repouso | KMS | KMS |
| Operação | Totalmente serverless | Provisioned (você dimensiona brokers) ou Serverless |
| Quando escolher | Integração nativa e simples com a AWS | Já usa Kafka, precisa do ecossistema (Connect, Streams) ou de portabilidade |

[↑ Índice](#índice)

### Dicas para a prova

- "Migrar um cluster **Apache Kafka** on-premises para a AWS **sem reescrever** as aplicações" → **Amazon MSK**.
- "Kafka sem gerenciar capacidade de brokers" → **MSK Serverless** (ou **Express brokers** para alta vazão no Provisioned).
- "Capturar mudanças de um banco (CDC) para o Kafka" → **MSK Connect** com **Debezium** (ou DMS com destino Kafka).
- "Replicar tópicos para outra Region para DR" → **MSK Replicator**.
- "Clientes em outras contas e VPCs acessando o cluster privado" → **multi-VPC private connectivity**.
- "Autenticar clientes com **IAM**" → **IAM access control** do MSK.
- "Processar mensagens do Kafka com serverless" → **Lambda** com event source mapping do MSK.
- "Streaming na AWS sem preferência por Kafka" → normalmente **Kinesis**, que é mais simples de operar.

[↑ Índice](#índice)

## AWS Batch

### Contexto: jobs em lote

Muitas cargas não são requisições nem eventos, e sim **trabalhos** que precisam rodar até o fim:

- renderizar um vídeo;
- processar 50 mil imagens de satélite;
- rodar uma simulação financeira;
- treinar um modelo;
- gerar relatórios no fim do mês.

Esses trabalhos (*jobs*) podem durar horas, precisar de muita CPU, memória ou GPU, e geralmente podem esperar em uma **fila** até haver capacidade. O desafio é ter **computação suficiente quando há jobs** e **nenhuma** quando não há, sem gerenciar um cluster nem um agendador.

A Lambda resolve parte disso, mas tem limite de **15 minutos**, 10 GB de memória, sem GPU e com disco temporário limitado. O **AWS Batch** é o serviço **gerenciado de jobs em lote**:

- você envia jobs como **containers**;
- o Batch mantém a **fila**, escolhe e lança as instâncias certas (inclusive **Spot**);
- executa os jobs e **escala até zero** quando terminam;
- você paga **só pelos recursos** (EC2 ou Fargate) usados, sem custo pelo Batch em si.

[↑ Índice](#índice)

### O que é o AWS Batch

- **Job:** uma unidade de trabalho, executada como um **container** (imagem do ECR ou de outro registry).
- **Job definition:** o modelo do job: a imagem, os vCPUs, a memória, a GPU, a **IAM role** do job, as variáveis, a política de **retries** e o **timeout**.
- **Job queue:** a fila onde os jobs esperam.
  - Cada fila tem uma **prioridade** e está ligada a um ou mais compute environments.
  - **Scheduling policies** (*fair-share*) dividem a capacidade de forma justa entre usuários ou times.
- **Compute environment:** onde os jobs rodam.
  - **Managed:** o Batch escolhe os tipos e a quantidade de instâncias. As opções são **EC2 On-Demand**, **EC2 Spot**, **Fargate** ou **Fargate Spot**, e você define o máximo de vCPUs.
  - **Unmanaged:** você gerencia as instâncias (ECS) e o Batch só agenda os jobs.
- **Orquestração:** os jobs rodam no **ECS** ou no **EKS**.
- **Recursos importantes:**
  - **array jobs**: um job com **até 10.000 filhos** (ex: um por arquivo), cada um com seu índice em `AWS_BATCH_JOB_ARRAY_INDEX`;
  - **dependências** entre jobs (o job B só começa quando o A termina);
  - **multi-node parallel jobs**: um job em vários nós ao mesmo tempo, para HPC fortemente acoplado com MPI.

![Diagrama AWS Batch - Job definition, job queues, scheduler e compute environments](./img/aws-batch/aws-batch-01.png)

- **Spot:** a estratégia de alocação **`SPOT_PRICE_CAPACITY_OPTIMIZED`** escolhe pools com menor chance de interrupção e bom preço. Jobs interrompidos podem ser repetidos com **retry strategy**. Para isso, os jobs devem ser **idempotentes** ou ter checkpoint.
- **Rede:** o compute environment roda nas **suas subnets**. Em subnets privadas, as instâncias precisam alcançar os endpoints do ECS, do ECR e do S3 (via **NAT Gateway** ou **VPC endpoints**). Sem isso, os jobs ficam presos em `RUNNABLE`.

[↑ Índice](#índice)

### Batch vs. Lambda

| | AWS Lambda | AWS Batch |
|---|---|---|
| Tempo máximo | **15 minutos** | **Sem limite** |
| Runtime | Runtimes da Lambda ou imagens de container para Lambda | **Qualquer** container |
| Recursos | Até 10 GB de memória, sem GPU, `/tmp` de até 10 GB | Qualquer tipo de instância, **GPU**, EBS e instance store |
| Infraestrutura | Serverless | EC2 (gerenciado pelo Batch) ou **Fargate** |
| Fila de jobs | Não nativa (use SQS) | **Nativa**, com prioridades e dependências |
| Melhor para | Tarefas curtas e orientadas a evento | Jobs longos, pesados ou em grande quantidade |

[↑ Índice](#índice)

### Arquiteturas com o Batch

- **Reativa:** um arquivo novo no S3 gera um evento no **EventBridge**, e uma regra envia o job ao Batch (`SubmitJob`). O job processa o arquivo e grava os resultados no S3 e o status no DynamoDB.
- **Agendada e orquestrada:** o **EventBridge Scheduler** inicia uma **Step Functions**, que encadeia jobs do Batch com a integração **`.sync`** (espera cada job terminar) e avisa o resultado pelo SNS.

![Diagrama AWS Batch - Arquiteturas reativa e orquestrada](./img/aws-batch/aws-batch-02.png)

> **Obs:** o Batch também aparece no contexto de **HPC fracamente acoplado** (milhares de tarefas independentes). Ver [Orquestração: ParallelCluster, PCS e Batch](compute-and-load-balancing.md#orquestração-parallelcluster-pcs-e-batch).

[↑ Índice](#índice)

### Estratégias para rodar jobs na AWS

A pergunta "como rodar um job agendado ou disparado por evento?" tem várias respostas, e a prova espera que você escolha pelo **tempo de execução**, pelo **tipo de carga** e pelo **custo**:

| Estratégia | Como | Quando usar | Limitações |
|---|---|---|---|
| **1. EC2 + cron** | Uma instância com `crontab` | Legado, migração rápida | Instância ligada 24 h, ponto único de falha |
| **2. EventBridge + Lambda** | Regra agendada (cron/rate) invoca a Lambda | Tarefas curtas e leves | 15 min, 10 GB de memória |
| **3. Reativo** | S3, API Gateway etc. → SQS/EventBridge → Lambda | Processar cada item quando ele chega | Mesmos limites da Lambda |
| **4. EventBridge + Batch** | Regra ou agenda envia o job ao Batch | Jobs longos, pesados, em grande quantidade, com Spot e GPU | Overhead de containers e de lançar instâncias |
| **5. EventBridge + Fargate** | Regra executa uma **task do ECS** no Fargate | Um container avulso, sem fila de jobs | Sem fila nem prioridades |
| **6. Amazon EMR** | Step Functions ou agenda cria um cluster e envia **steps** | Big data distribuído (Spark, Hive) | Exige conhecimento de big data |

![Diagrama AWS Batch - Seis estratégias para rodar jobs](./img/aws-batch/aws-batch-03.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Jobs que levam **horas**", "containers com GPU", "**milhares de jobs** independentes, com menor custo" → **AWS Batch** com **Spot**.
- "Um job por arquivo, para milhares de arquivos" → **array jobs**.
- "Executar o job **mais longo que 15 minutos** que hoje roda na Lambda" → **Batch** ou **Fargate**.
- "Jobs presos em **RUNNABLE**" → falta de capacidade (máximo de vCPUs, cota, tipo de instância) ou **sem acesso de rede** ao ECS/ECR (NAT ou endpoints).
- "Pipeline de jobs com dependências e espera pelo término" → **Step Functions** com `.sync`, ou **dependências** do próprio Batch.
- "Tarefa agendada curta" → **EventBridge Scheduler + Lambda**. "Container agendado sem fila" → **EventBridge + ECS/Fargate**.

[↑ Índice](#índice)

## Amazon EMR

### Contexto: Hadoop, Spark e processamento distribuído

Quando os dados têm terabytes ou petabytes, uma única máquina não dá conta. A ideia do **processamento distribuído** é dividir o trabalho:

1. os dados são quebrados em **blocos**;
2. cada nó de um cluster processa alguns blocos **em paralelo** (a fase **map**);
3. os resultados parciais com a mesma chave são reunidos no mesmo nó (o **shuffle**);
4. esse nó combina os resultados (a fase **reduce**).

Esse é o modelo **MapReduce**.

![Diagrama EMR - Ideia do MapReduce: dividir, map, shuffle e reduce](./img/amazon-emr/amazon-emr-02.png)

O ecossistema open source em torno disso:

- **Apache Hadoop:** o projeto original, com o **HDFS** (sistema de arquivos distribuído nos discos dos nós) e o **MapReduce**.
- **Apache Spark:** o motor mais usado hoje. Segue a mesma ideia, mas mantém os dados intermediários **em memória**, o que o torna muito mais rápido. Suporta SQL, streaming e machine learning.
- **Apache Hive:** SQL sobre dados no Hadoop. O **Hive metastore** guarda o catálogo das tabelas.
- **Presto/Trino:** SQL interativo e rápido sobre o data lake. É o motor por trás do Athena.
- **HBase:** um banco NoSQL sobre o HDFS. **Flink:** streaming. **Hudi** e **Iceberg:** formatos de tabela transacionais.

O **Amazon EMR** (*Elastic MapReduce*) é a plataforma gerenciada da AWS para rodar essas ferramentas: ele provisiona e configura os clusters, instala as aplicações e integra tudo com o S3.

[↑ Índice](#índice)

### O que é o EMR

- **Opções de implantação:**
  - **EMR on EC2:** clusters de instâncias EC2 (até centenas de nós). Dá o maior controle: tipos de instância, Spot, configuração das aplicações.
  - **EMR on EKS:** roda jobs Spark em um cluster **EKS** existente, compartilhando a infraestrutura com outras cargas em containers.
  - **EMR Serverless:** você envia jobs Spark ou Hive **sem gerenciar cluster**. O EMR provisiona e escala os workers e cobra por vCPU e memória usados.
- **Armazenamento:**
  - **HDFS:** nos discos dos **core nodes**. É **temporário**: os dados somem quando o cluster é encerrado. Use para dados intermediários.
  - **EMRFS:** permite que o cluster leia e grave **direto no S3**, que é o armazenamento **persistente**. Assim, o cluster pode ser desligado sem perder dados.
- **Catálogo:** o **Glue Data Catalog** pode servir como **Hive metastore**, e as mesmas tabelas ficam visíveis no Athena e no Redshift Spectrum.
- **Integrações:** S3, DynamoDB (conector do EMR), Kinesis, MSK, Glue Data Catalog, Lake Formation e **EMR Studio** (notebooks).
- **Rede:** o cluster EMR on EC2 roda em **uma subnet**, portanto em **uma AZ**.
- **Escala:** **managed scaling** adiciona e remove nós conforme a carga.

[↑ Índice](#índice)

### Tipos de nó e opções de compra

- **Primary node** (antigo *master*): coordena o cluster, distribui as tarefas e monitora a saúde dos nós. É **long-running**: se cair, o cluster cai. Para alta disponibilidade, use **3 primary nodes**.
- **Core nodes:** executam tarefas **e guardam dados do HDFS**. Também são long-running: perder core nodes pode perder dados do HDFS.
- **Task nodes** (opcionais): **só executam tarefas** e não guardam dados. Podem ser adicionados e removidos à vontade, por isso são ideais para **Spot**.

![Diagrama EMR - Primary, core e task nodes, com EMRFS no S3 e Glue Data Catalog](./img/amazon-emr/amazon-emr-01.png)

**Opções de compra por tipo de nó:**

| Nó | Recomendação | Por quê |
|---|---|---|
| Primary | On-Demand (ou Reserved, para clusters permanentes) | Não pode ser interrompido |
| Core | On-Demand ou Reserved | Guarda dados do HDFS |
| Task | **Spot** | Interrupção só atrasa o job, não perde dados |

- **Cluster long-running vs. transient:**
  - **Long-running** fica ligado, para uso interativo ou muitos jobs. Considere Reserved Instances.
  - **Transient** é criado para rodar os **steps** de um job e **encerrado** no fim. Os dados ficam no S3, e esse é o padrão mais barato para jobs agendados.
- **Instance groups vs. instance fleets:**
  - **instance groups:** um tipo de instância por grupo (primary, core, task);
  - **instance fleets:** até 5 tipos de instância por frota, com uma **capacidade alvo** e mistura de On-Demand e Spot. Aumenta muito a chance de conseguir capacidade Spot.

[↑ Índice](#índice)

### Segurança do EMR

- **Security configurations:** criptografia **em repouso** (EBS, HDFS, EMRFS no S3 com SSE ou KMS) e **em trânsito** (TLS).
- **Autenticação:** **Kerberos**, integração com **Lake Formation** (permissões por coluna) e **runtime roles** (uma IAM role por job ou step, em vez de uma role única para o cluster).
- **Rede:** clusters em **subnets privadas**, com acesso ao S3 por **gateway endpoint**. O **block public access** impede security groups abertos para a internet.

[↑ Índice](#índice)

### Dicas para a prova

- "Processar **petabytes** com **Spark, Hive, Presto, HBase** ou **Hadoop**" → **Amazon EMR**.
- "Migrar um cluster **Hadoop on-premises**" → **EMR**, com dados no **S3 (EMRFS)** em vez do HDFS.
- "Reduzir o custo do EMR" → **task nodes em Spot**, clusters **transient**, **instance fleets**, **managed scaling**, Reserved para primary e core em clusters permanentes.
- "Não perder dados quando o cluster é desligado" → dados no **S3 via EMRFS**, não no HDFS.
- "Spark sem gerenciar cluster" → **EMR Serverless** (ou **Glue**, para ETL).
- "Spark no cluster **EKS** que a empresa já tem" → **EMR on EKS**.
- "Metastore compartilhado entre EMR, Athena e Redshift Spectrum" → **Glue Data Catalog**.

[↑ Índice](#índice)

## AWS Glue

### Contexto: catálogo de metadados e ETL serverless

Um data lake com milhares de arquivos no S3 tem um problema: **arquivos não têm schema**. Para consultar `s3://lake/pedidos/` com SQL, alguém precisa saber:

- que ali há arquivos Parquet;
- quais são as colunas e os tipos;
- quais pastas são partições.

Essa informação são os **metadados**, e o lugar onde eles ficam é o **catálogo**. No ecossistema Hadoop, esse papel é do **Hive metastore**.

Além disso, os dados quase nunca chegam prontos: precisam ser limpos, deduplicados, juntados com outras fontes e convertidos para formatos eficientes. É o trabalho de **ETL**, que normalmente roda em **Spark**.

O **AWS Glue** resolve as duas coisas de forma **serverless**:

- o **Glue Data Catalog** é o catálogo central;
- os **Glue ETL jobs** executam Spark (e outros motores) sem cluster para gerenciar.

[↑ Índice](#índice)

### Glue Data Catalog e crawlers

- **Data Catalog:**
  - guarda **databases**, **tabelas** (local dos dados, formato, colunas, tipos) e **partições**;
  - **não guarda os dados**, só os metadados;
  - existe **um catálogo por conta e Region**, compatível com o Hive metastore;
  - é usado pelo **Athena**, pelo **Redshift Spectrum**, pelo **EMR**, pelos **Glue jobs** e pelo **Lake Formation**.
- **Crawler:**
  - lê amostras dos dados (S3, bancos via JDBC, DynamoDB), **infere o schema** e cria ou atualiza tabelas e partições no catálogo;
  - pode rodar **agendado** ou sob demanda, e fazer **crawls incrementais** a partir de eventos do S3;
  - **classifiers** reconhecem os formatos (CSV, JSON, Parquet, Avro, logs).
- **Alternativas ao crawler** para registrar partições novas:
  - o próprio job do Glue ou do Firehose atualiza o catálogo;
  - `MSCK REPAIR TABLE` ou `ALTER TABLE ADD PARTITION` no Athena;
  - **partition projection** no Athena, que dispensa registrar partições.
- **Partition indexes:** aceleram consultas em tabelas com muitas partições.
- **Compartilhamento:** o catálogo pode ser compartilhado entre contas (via Lake Formation ou resource policy).

![Diagrama Glue - Crawler, Data Catalog e serviços que o consultam](./img/aws-glue/aws-glue-01.png)

[↑ Índice](#índice)

### Glue ETL jobs

- **Tipos de job:**
  - **Spark** (Python/PySpark ou Scala): ETL em escala, distribuído;
  - **Spark Streaming**: ETL **contínuo** lendo do Kinesis ou do MSK;
  - **Python shell**: scripts leves, sem Spark;
  - **Ray**: processamento distribuído em Python.
- **Capacidade e custo:** medida em **DPUs** (*Data Processing Units*), com tipos de worker (G.1X, G.2X etc.). A cobrança é por **DPU-hora**, por segundo. A opção **Flex** usa capacidade ociosa da AWS e sai **mais barata**, para jobs sem urgência.
- **Job bookmarks:** o Glue **guarda o que já foi processado** (arquivos, partições ou linhas, pela chave). A próxima execução processa **só os dados novos**, sem duplicar.
- **Triggers e workflows:**
  - **triggers** iniciam jobs e crawlers por **agenda**, **evento** (EventBridge) ou **condição** (quando o job anterior termina);
  - **workflows** encadeiam crawlers e jobs em um pipeline.
- **Glue Studio:** editor **visual** de jobs, que gera o código Spark.
- **Connections:**
  - para ler bancos via JDBC (RDS, Redshift, on-premises), o job cria **ENIs** em uma subnet da sua VPC;
  - a subnet precisa de rota para as fontes e de acesso ao S3 (**gateway endpoint** ou NAT).

![Diagrama Glue - ETL job com trigger, job bookmark e atualização do catálogo](./img/aws-glue/aws-glue-02.png)

**Recursos complementares do Glue:**

- **Glue DataBrew:** preparação de dados **visual, sem código**, com centenas de transformações prontas. É voltado a analistas.
- **Glue Data Quality:** regras de qualidade (ex: "coluna `email` não pode ser nula", "valores únicos") avaliadas no catálogo ou dentro dos jobs.
- **Glue Schema Registry:** registra e valida schemas (Avro, JSON Schema, Protobuf) de mensagens do **Kinesis** e do **MSK**, controlando a evolução do formato.
- **Detecção de dados sensíveis:** identifica PII nos jobs, para mascarar ou remover.

[↑ Índice](#índice)

### Glue vs. EMR vs. Lambda para transformação

| | Lambda | Glue ETL | EMR |
|---|---|---|---|
| Modelo | Serverless, por evento | **Spark serverless** | Cluster (ou EMR Serverless) com várias ferramentas |
| Volume | Pequeno (por evento ou arquivo) | Médio a grande | Grande a gigantesco |
| Controle | Total no código | Médio (configuração do Spark, workers) | **Total** (instâncias, aplicações, Spot) |
| Ferramentas | Qualquer código | Spark, Python, Ray | Spark, Hive, Presto, HBase, Flink, Hudi… |
| Quando usar | Transformações leves e rápidas | ETL de data lake **sem gerenciar infraestrutura** | Cargas big data complexas, ferramentas específicas, máximo controle de custo |

[↑ Índice](#índice)

### Dicas para a prova

- "Descobrir automaticamente o **schema** dos dados no S3 e torná-los consultáveis no Athena" → **Glue crawler** + **Data Catalog**.
- "ETL **serverless** com Spark" → **Glue ETL job**.
- "Processar **só os arquivos novos** a cada execução" → **job bookmarks**.
- "Converter CSV/JSON em **Parquet particionado**" → **Glue job** (ou o Firehose, se os dados chegam por streaming).
- "Catálogo compartilhado entre EMR, Athena e Redshift Spectrum" → **Glue Data Catalog**.
- "Analistas preparando dados **sem código**" → **Glue DataBrew**.
- "Validar a **qualidade** dos dados no pipeline" → **Glue Data Quality**.
- "Controlar a evolução de schemas no Kinesis ou no MSK" → **Glue Schema Registry**.
- "Job do Glue não consegue acessar o RDS ou o S3" → **connection** com subnet e security group corretos, e **S3 gateway endpoint** ou NAT.
- "Reduzir o custo de jobs **não urgentes**" → **Glue Flex**.

[↑ Índice](#índice)

## AWS Lake Formation

### Contexto: governar um data lake

Montar o data lake é a parte fácil. O difícil é **controlar quem vê o quê**:

- o time de marketing pode ver vendas, mas **sem a coluna CPF**;
- o gerente de São Paulo vê **só as linhas da sua região**;
- a conta de analytics lê tabelas que estão em **outras contas**.

Com IAM e bucket policies, isso vira um pesadelo. As permissões do S3 são por **objeto e prefixo**, não por **coluna** ou **linha**. Seria preciso duplicar dados em vários buckets, e as políticas cresceriam sem controle.

O **AWS Lake Formation** é a camada de **governança** do data lake:

- as permissões são definidas no nível de **database, tabela, coluna, linha e célula**, como em um banco de dados;
- os serviços de análise (Athena, Redshift Spectrum, EMR, Glue) **respeitam essas permissões automaticamente**.

Ele funciona sobre o **Glue Data Catalog**.

[↑ Índice](#índice)

### O que é o Lake Formation

- **Registro de locais:** você **registra** os locais do S3 do data lake no Lake Formation. A partir daí, ele controla o acesso a esses dados.
- **Permissões:**
  - **GRANT** e **REVOKE** em databases, tabelas e **colunas** (incluir ou excluir colunas) para usuários, roles, grupos do Identity Center e contas;
  - **data filters**: **row-level** (ex: `regiao = 'SP'`) e **cell-level** (linha e coluna ao mesmo tempo);
  - **LF-Tags** (*tag-based access control*): você etiqueta databases, tabelas e colunas (ex: `dominio=vendas`, `sensivel=sim`) e concede acesso **por tag**, o que escala para milhares de tabelas.
- **Credential vending:**
  - quando o Athena consulta uma tabela, o Lake Formation verifica as permissões e **entrega credenciais temporárias** para ler só os arquivos necessários;
  - o serviço devolve **só as colunas e linhas permitidas**;
  - o usuário **não precisa** de permissão direta no bucket.
- **Blueprints:** modelos para **ingerir** dados no lake (cargas completas ou incrementais de bancos, logs), que criam workflows do Glue.
- **Hybrid access mode:** permite migrar aos poucos, mantendo algumas tabelas com permissões IAM e outras com o Lake Formation.
- **Auditoria:** os acessos ficam registrados no **CloudTrail**.

![Diagrama Lake Formation - Verificação de permissões e credenciais temporárias](./img/aws-lake-formation/aws-lake-formation-01.png)

[↑ Índice](#índice)

### Compartilhamento entre contas e data mesh

- **Cross-account:** tabelas e databases são compartilhados com outras contas por **nome do recurso** ou por **LF-Tags**, usando o **AWS RAM** por baixo. Na conta consumidora, o administrador cria **resource links** (atalhos no catálogo local) para consultar as tabelas compartilhadas.
- **Governança centralizada (data mesh):**
  - os **domínios** (contas produtoras) mantêm os **dados no seu S3** e registram as tabelas em uma **conta central de governança**;
  - a conta central concede acesso às **contas consumidoras**;
  - os dados **não são copiados**, e as permissões ficam em um lugar só.
- **Integração com o Identity Center:** com o *trusted identity propagation*, a identidade do usuário final (não só a role) chega até o Lake Formation, permitindo permissões e auditoria **por pessoa**.

![Diagrama Lake Formation - Conta central de governança e compartilhamento entre contas](./img/aws-lake-formation/aws-lake-formation-02.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Controle de acesso por **coluna**, **linha** ou **célula** em um data lake no S3" → **Lake Formation**.
- "Permissões para **milhares de tabelas** sem políticas individuais" → **LF-Tags**.
- "Compartilhar tabelas do data lake com **outras contas** sem copiar os dados" → **Lake Formation cross-account** (RAM + resource links).
- "Vários domínios de negócio com governança central" → **data mesh** com conta central do Lake Formation.
- "Ocultar colunas com **PII** de alguns analistas no Athena" → **permissões de coluna** ou data filters no Lake Formation.
- "Ingerir dados de bancos no data lake com pouco esforço" → **blueprints**.
- Lake Formation **vs.** bucket policy: a bucket policy controla **objetos**; o Lake Formation controla **tabelas, colunas e linhas** e funciona com os motores de consulta.

[↑ Índice](#índice)

## Amazon Redshift

### Contexto: data warehouse colunar e MPP

Um **data warehouse** é o banco onde a empresa concentra os dados **para análise**: vendas, clientes, estoque, marketing, tudo modelado para responder perguntas de negócio com SQL. Ele é **OLAP**: as consultas varrem milhões ou bilhões de linhas e agregam poucas colunas.

Dois conceitos explicam por que ele é rápido:

- **Armazenamento colunar:** cada coluna é guardada separadamente e comprimida (ver [OLTP vs. OLAP](#oltp-vs-olap-bancos-para-a-aplicação-e-bancos-para-análise)). A consulta lê só as colunas que usa.
- **MPP** (*Massively Parallel Processing*): os dados são distribuídos entre vários nós, e **cada nó processa a sua parte em paralelo**. O resultado é combinado no final.

O **Amazon Redshift** é o data warehouse da AWS, baseado no PostgreSQL. Apesar dessa base, **não serve para OLTP**. Ele escala até **petabytes**, se integra com BI (QuickSight, Tableau, Power BI) e consulta também o data lake no S3.

[↑ Índice](#índice)

### O que é o Redshift

- **Arquitetura:**
  - o **leader node** recebe a consulta, monta o plano de execução e junta os resultados;
  - os **compute nodes** executam a consulta em paralelo. Cada nó é dividido em **slices**.
- **Modos:**
  - **Provisioned:**
    - você escolhe o tipo e o número de nós;
    - nos nós **RA3**, o armazenamento fica no **Redshift Managed Storage** (sobre o S3), **separado da computação**, e você escala um sem o outro;
    - vale a pena para **uso contínuo**, com **Reserved Nodes** para economizar.
  - **Redshift Serverless:** sem gerenciar nós. A capacidade é medida em **RPUs**, escala automaticamente e é **cobrada só enquanto há consultas**. Ideal para uso intermitente ou imprevisível.
- **Alta disponibilidade:**
  - os clusters provisionados RA3 podem ser **Multi-AZ** (implantação em duas AZs, com failover automático);
  - fora isso, o cluster fica em **uma AZ**, e a recuperação de desastre usa **snapshots**.
- **Ingestão:**
  - **`COPY`** do S3: a forma mais eficiente de carregar em massa. Lê vários arquivos **em paralelo**, então divida os dados em vários arquivos;
  - **Data Firehose** (grava no S3 e faz o `COPY`);
  - **DMS** (migração e CDC de bancos);
  - **zero-ETL** a partir do Aurora, do RDS e do DynamoDB (replicação gerenciada, quase em tempo real);
  - **streaming ingestion**: lê direto do **Kinesis Data Streams** e do **MSK** em materialized views.
- **`UNLOAD`:** exporta resultados para o S3 (inclusive em Parquet).
- **Desempenho:**
  - **distribution style** (`AUTO`, `KEY`, `EVEN` ou `ALL`) define como as linhas se espalham pelos nós;
  - **sort keys** ordenam os dados para pular blocos;
  - **materialized views** guardam resultados pré-calculados;
  - o Redshift ajusta boa parte disso **automaticamente**.
- **Segurança:**
  - roda na **VPC**;
  - IAM e usuários do banco, integração com o Identity Center;
  - criptografia com **KMS** (ou HSM);
  - **row-level security**, **dynamic data masking** e **audit logging**.
- **Enhanced VPC Routing:** força o tráfego de `COPY` e `UNLOAD` a passar **pela VPC**, onde valem security groups, VPC endpoints e flow logs. Sem ele, esse tráfego vai pela rede da AWS fora da VPC. Com ele ativo, o cluster precisa de um **S3 gateway endpoint** ou de um **NAT** para alcançar o S3.

![Diagrama Redshift - Leader node, compute nodes, managed storage e ingestão](./img/amazon-redshift/amazon-redshift-01.png)

[↑ Índice](#índice)

### Snapshots e recuperação de desastres

- **Snapshots:**
  - são backups **point-in-time** do cluster, guardados no S3 e **incrementais**: só o que mudou é salvo;
  - **automáticos**: a cada **8 horas** ou a cada **5 GB** de mudanças por nó (ou por agenda), com retenção configurável (1 a 35 dias);
  - **manuais**: ficam até você apagá-los.
- **Restore:** um snapshot é restaurado em um **cluster novo**. Também dá para restaurar **uma tabela** específica.
- **Cópia cross-region:**
  - o cluster pode **copiar automaticamente** seus snapshots (automáticos e manuais) para **outra Region**, com retenção própria;
  - é a base da estratégia de DR: em um desastre, restaure o snapshot na outra Region.
- **Cluster criptografado com KMS:**
  - as chaves KMS são **regionais**, então a Region de destino precisa de uma chave própria;
  - você cria um **snapshot copy grant** na Region de destino, que autoriza o Redshift a usar a chave de lá, e o informa ao habilitar a cópia no cluster de origem.
- **Serverless:** usa **recovery points** automáticos (a cada 30 minutos, por 24 h) e snapshots.

![Diagrama Redshift - Cópia de snapshots cross-region com KMS e snapshot copy grant](./img/amazon-redshift/amazon-redshift-02.png)

[↑ Índice](#índice)

### Redshift Spectrum, federated query e data sharing

- **Redshift Spectrum:**
  - consulta dados que estão **no S3, sem carregá-los** no cluster, e pode **juntá-los** com as tabelas locais;
  - as tabelas externas ficam no **Glue Data Catalog** (*external schema*);
  - uma camada de **milhares de nós gerenciados** pela AWS lê o S3 e devolve só o resultado filtrado e agregado ao cluster;
  - **exige um cluster** (ou Serverless) e cobra **por TB lido no S3**. As mesmas boas práticas do Athena se aplicam: Parquet, compressão e partições.
- **Federated query:** consulta **bancos operacionais** (RDS e Aurora PostgreSQL e MySQL) diretamente do Redshift, sem ETL. Serve para juntar dados "quentes" do banco com o histórico do warehouse.
- **Data sharing:**
  - compartilha dados **ao vivo** e **sem copiar** entre clusters e workgroups Serverless (RA3 ou Serverless), **entre contas** e **entre Regions**;
  - padrão para separar cargas: um cluster de ETL produz os dados e clusters de BI os consomem;
  - também funciona via **Data Exchange**, para clientes externos.

![Diagrama Redshift - Redshift Spectrum consultando o S3](./img/amazon-redshift/amazon-redshift-03.png)

[↑ Índice](#índice)

### Workload management e concurrency scaling

- **WLM** (*Workload Management*): organiza as consultas em **filas** com prioridades e recursos próprios, para que uma consulta pesada não trave as rápidas.
  - **Automatic WLM:** o Redshift gerencia a memória e a concorrência. Você define as **prioridades** das filas.
  - **Manual WLM:** você define as filas, a concorrência e a memória de cada uma.
  - **Query monitoring rules:** ações para consultas que passam de limites (registrar, mudar de fila, cancelar).
  - Existe uma fila de **superuser** para administração.
- **Short Query Acceleration (SQA):** identifica consultas **curtas** e as executa em uma área dedicada, sem esperar atrás das longas.
- **Concurrency scaling:** quando as filas acumulam, o Redshift adiciona **clusters temporários** automaticamente para atender a demanda, com desempenho consistente para milhares de usuários.
  - Você escolhe quais filas podem usar o recurso.
  - A cobrança é **por segundo**, com créditos gratuitos que se acumulam diariamente.

![Diagrama Redshift - Filas do WLM e concurrency scaling](./img/amazon-redshift/amazon-redshift-04.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Data warehouse para **BI** com SQL complexo sobre **petabytes**" → **Redshift**.
- "Uso **intermitente** ou imprevisível, sem gerenciar nós" → **Redshift Serverless**. "Uso **contínuo**" → Provisioned com **Reserved Nodes**.
- "Carregar grandes volumes do S3" → **`COPY`** com **vários arquivos** em paralelo (e compressão).
- "Replicar o Aurora ou o DynamoDB para o Redshift sem pipeline" → **zero-ETL**.
- "Consultar dados do **S3** junto com as tabelas do Redshift, sem carregar" → **Redshift Spectrum**.
- "Juntar dados do **Aurora/RDS** com o warehouse em tempo real" → **federated query**.
- "Outro cluster ou conta precisa dos dados **sem cópia**" → **data sharing**.
- "**DR** do Redshift em outra Region" → **cópia automática de snapshots cross-region**. Se for **criptografado com KMS** → **snapshot copy grant** na Region de destino.
- "`COPY`/`UNLOAD` devem passar pela VPC (endpoints, flow logs)" → **Enhanced VPC Routing**.
- "Consultas curtas lentas atrás de consultas longas" → **WLM** com filas e prioridades, **SQA**.
- "Picos de **muitos usuários** simultâneos" → **concurrency scaling**.

[↑ Índice](#índice)

## Amazon Athena

### Contexto: SQL direto sobre arquivos

Imagine que todos os logs de acesso do ALB dos últimos dois anos estão no S3, e alguém pergunta "quais IPs mais geraram erro 500 ontem?". Carregar terabytes em um banco só para responder isso seria caro e lento.

O **Amazon Athena** é um serviço **serverless de consultas SQL** sobre dados **no S3**, no modelo **schema-on-read**:

- você define a tabela (ou um crawler do Glue define);
- escreve SQL;
- paga **pelo volume de dados lido**.

Não há cluster, carga de dados nem servidor ligado.

[↑ Índice](#índice)

### O que é o Athena

- **Motor:** baseado em **Trino/Presto** (SQL ANSI), com tabelas no **Glue Data Catalog**.
- **Formatos:** CSV, JSON, **Parquet**, **ORC**, Avro, logs.
- **Tabelas Apache Iceberg:** suportam `UPDATE`, `DELETE` e `MERGE` (transações ACID), *time travel* e otimização de arquivos, e transformam o data lake em um **lakehouse**.
- **Cobrança:**
  - **US$ 5,00 por TB lido** (mínimo de 10 MB por consulta). Consultas que falham e comandos DDL não são cobrados;
  - ou **capacidade provisionada** (DPUs por hora), para cargas constantes e previsíveis.
- **Workgroups:**
  - separam usuários e times, cada um com seu **bucket de resultados**, criptografia e métricas;
  - têm **limites de dados lidos** por consulta e por workgroup (controle de custo) e permissões IAM.
- **Resultados:** gravados em um bucket S3 de resultados. O **query result reuse** reaproveita resultados recentes de consultas iguais.
- **CTAS e INSERT INTO:** criam tabelas novas a partir de consultas, por exemplo **convertendo CSV em Parquet particionado** sem Glue.
- **Athena for Apache Spark:** notebooks com Spark interativo e serverless.

**Casos de uso clássicos:**

- análise de **logs** gravados no S3 (CloudTrail, ALB, CloudFront, VPC Flow Logs, WAF);
- análise de **custos** (Cost and Usage Report);
- consultas **ad hoc** no data lake;
- **fonte de dados** para o QuickSight.

![Diagrama Athena - Consultas serverless sobre o S3 com o Glue Data Catalog](./img/amazon-athena/amazon-athena-01.png)

[↑ Índice](#índice)

### Desempenho e custo

Como o Athena cobra por TB lido, **ler menos** significa pagar menos e responder mais rápido:

- **Formato colunar:** use **Parquet** ou **ORC**. A consulta lê só as colunas necessárias e pula blocos pelas estatísticas.
- **Compressão:** Snappy, ZSTD, GZIP etc. Menos bytes para ler.
- **Particionamento:** organize por colunas usadas em `WHERE` (data, região).
  - Com **partition projection**, o Athena calcula as partições a partir de regras na definição da tabela, sem consultar o catálogo e sem precisar de crawler. É ideal para partições por data com muitos valores.
- **Arquivos maiores:** prefira arquivos de **128 MB ou mais**. Muitos arquivos pequenos aumentam o overhead.
- **Selecione só as colunas necessárias:** evite `SELECT *`.
- **Bucketing:** agrupa os dados por uma coluna de alta cardinalidade dentro das partições.

Exemplo: 1 TB de CSV sem partição custa US$ 5,00 por consulta. Os mesmos dados em Parquet comprimido (~200 GB), particionados por mês, lendo duas colunas de um mês, varrem poucos GB e custam centavos.

[↑ Índice](#índice)

### Federated query

O **Athena Federated Query** consulta fontes **fora do S3** com o mesmo SQL:

- as fontes podem ser DynamoDB, RDS e Aurora, Redshift, CloudWatch Logs, DocumentDB, OpenSearch, bancos on-premises e outras;
- as consultas podem **juntar** essas fontes com tabelas do data lake.

Ele usa **data source connectors**, que são **funções Lambda**. Há conectores prontos (Serverless Application Repository), e você pode escrever os seus com o SDK. Os resultados podem ser gravados no S3, por exemplo com CTAS.

![Diagrama Athena - Federated query com conectores Lambda](./img/amazon-athena/amazon-athena-02.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Analisar dados no **S3** com **SQL**, **serverless**, sem carregar em banco" → **Athena**.
- "Consultar logs do **CloudTrail**, **ALB**, **VPC Flow Logs** ou o **CUR**" → **Athena** (tabela sobre o bucket de logs).
- "Reduzir o **custo** do Athena" → **Parquet/ORC**, **compressão**, **partições**, arquivos maiores, selecionar só as colunas necessárias.
- "Muitas partições por data, sem crawler" → **partition projection**.
- "Limitar o gasto de cada time" → **workgroups** com limites de dados lidos.
- "SQL juntando **DynamoDB, RDS e S3**" → **Athena Federated Query**.
- "`UPDATE`/`DELETE` em dados do data lake (ex: GDPR)" → tabelas **Apache Iceberg** no Athena.
- "Consultas complexas, frequentes e com muita concorrência para BI" → **Redshift**, não Athena.

[↑ Índice](#índice)

## Amazon QuickSight

### Contexto: business intelligence

Os dados analisados precisam chegar às pessoas de negócio na forma de **gráficos e dashboards**: vendas do dia, funil de conversão, indicadores operacionais. Ferramentas de **BI** (*Business Intelligence*) fazem essa ponte: conectam nas fontes, permitem montar visualizações e compartilhá-las.

O **Amazon QuickSight** é o serviço de BI **serverless** da AWS, com recursos de **machine learning** (detecção de anomalias, previsões, perguntas em linguagem natural) e cobrança **por usuário** ou **por sessão** de leitura.

> **Obs:** em outubro de 2025, o QuickSight passou a se chamar **Amazon Quick Sight**, como parte do **Amazon Quick Suite**, que junta BI e assistentes de IA. Dashboards, datasets e APIs continuaram os mesmos. Na prova, o nome **QuickSight** ainda é o mais comum.

[↑ Índice](#índice)

### O que é o QuickSight

- **Fontes de dados:**
  - **RDS, Aurora, Redshift, Athena, S3, OpenSearch**, Timestream;
  - **SaaS** (Salesforce, Jira etc.);
  - bancos **on-premises** via JDBC;
  - arquivos (CSV, Excel).
- **SPICE:**
  - um motor **em memória** que guarda uma **cópia** dos dados (o *dataset*) para consultas muito rápidas, **sem carregar a origem**;
  - é atualizado por agenda (*refresh*);
  - a alternativa é a **direct query**, que consulta a origem a cada visualização.
- **Analysis vs. dashboard:**
  - a **analysis** é onde o **autor** monta os visuais;
  - o **dashboard** é a **versão publicada** e somente leitura, compartilhada com usuários e grupos. Para compartilhar, é preciso **publicar**;
  - quem vê o dashboard também pode ver os dados por trás dele, a menos que haja restrições.
- **Usuários:**
  - **authors** criam análises e **readers** consomem dashboards;
  - os **grupos** existem na edição Enterprise;
  - a identidade pode vir do IAM, do **Identity Center** ou do **Active Directory**.
- **Embedded analytics:** dashboards incorporados **dentro da sua aplicação**, inclusive para usuários anônimos ou não cadastrados no QuickSight.
- **ML Insights e Q:** anomalias, previsões e narrativas automáticas. Perguntas em linguagem natural ficam com o **Amazon Q in QuickSight**.

![Diagrama QuickSight - Fontes, SPICE, analysis, dashboard e leitores](./img/amazon-quicksight/amazon-quicksight-01.png)

**Edição Enterprise** (o que costuma decidir a questão):

- **row-level security (RLS):** cada usuário vê só as suas linhas (ex: o gerente regional vê só a sua região);
- **column-level security (CLS):** esconde colunas de alguns usuários;
- **VPC connections:** acesso **privado** a fontes em subnets privadas (RDS, Redshift sem acesso público);
- integração com **Active Directory** e **Identity Center**, criptografia com chaves **KMS** do cliente e grupos.

[↑ Índice](#índice)

### Dicas para a prova

- "Dashboards interativos **serverless** para usuários de negócio" → **QuickSight**.
- "Dashboards **rápidos** sem sobrecarregar o banco de origem" → **SPICE**.
- "Cada gerente vê só os dados da sua região" → **row-level security** (Enterprise).
- "Esconder colunas sensíveis de parte dos usuários" → **column-level security** (Enterprise).
- "Conectar em um **RDS/Redshift privado**" → **VPC connection** (Enterprise).
- "Dashboards **dentro da aplicação** para clientes" → **embedded analytics**.
- Combinação clássica: **S3 → Glue Data Catalog → Athena → QuickSight**.

[↑ Índice](#índice)

## Lakehouse com Apache Iceberg

### Contexto: o que falta em um data lake

Um data lake "puro" é uma pasta gigante de arquivos Parquet no S3. Funciona muito bem para **ler**, mas tem limitações que aparecem rápido:

- **Corrigir ou apagar** registros é difícil: para remover um cliente (ex: um pedido de exclusão pela LGPD/GDPR), é preciso **reescrever** os arquivos inteiros.
- **Leituras e escritas simultâneas** podem ver dados pela metade: não há **transações**.
- **Mudar o schema** (adicionar ou renomear uma coluna) ou a **forma de particionar** pode quebrar consultas e exige reprocessar tudo.
- Não existe "**voltar no tempo**" para ver como a tabela estava ontem.

O **lakehouse** resolve isso adicionando uma **camada de metadados transacional** sobre os mesmos arquivos abertos no S3. O formato mais usado na AWS é o **Apache Iceberg**.

[↑ Índice](#índice)

### O que é o Apache Iceberg

O **Apache Iceberg** é um **formato de tabela aberto** (*open table format*). Os dados continuam em arquivos **Parquet** no S3, mas o Iceberg mantém **arquivos de metadados** que dizem exatamente quais arquivos formam a tabela em cada momento (**snapshots**). Com isso, ele oferece:

- **Transações ACID:** `INSERT`, `UPDATE`, `DELETE` e `MERGE` seguros, mesmo com vários motores escrevendo e lendo.
- **Time travel:** consultar a tabela **como estava** em um snapshot ou data anterior, e fazer rollback.
- **Evolução de schema:** adicionar, renomear ou remover colunas sem reescrever os dados.
- **Particionamento oculto e evolução de partição:** o Iceberg calcula as partições sozinho (ex: por dia a partir de um timestamp), e a forma de particionar pode **mudar** sem reprocessar o histórico.
- **Formato aberto:** **Athena, Glue, EMR (Spark, Trino, Flink), Redshift, Firehose** e ferramentas fora da AWS leem e escrevem as mesmas tabelas. Não há aprisionamento a um motor.

**Manutenção:** cada escrita cria arquivos novos e snapshots. Com o tempo, surgem **muitos arquivos pequenos** e snapshots antigos, que deixam as consultas lentas e caras. É preciso **compactar** arquivos e **expirar** snapshots periodicamente.

[↑ Índice](#índice)

### Iceberg na AWS

| Opção | O que oferece |
|---|---|
| **Tabelas Iceberg em bucket S3 comum + Glue Data Catalog** | Você controla os arquivos. O Glue Data Catalog oferece **otimização automática** (compactação, expiração de snapshots, remoção de arquivos órfãos) |
| **Amazon S3 Tables** | **Table buckets**: um tipo de bucket feito para tabelas Iceberg, com **manutenção automática** (compactação, gestão de snapshots, limpeza de arquivos não referenciados) e desempenho de consulta e de transações maior que em buckets comuns. Integra com o Glue Data Catalog e o Lake Formation |
| **Firehose → Iceberg** | Entrega de streams **direto em tabelas Iceberg**, inclusive com roteamento para tabelas diferentes e operações de update/delete |
| **Redshift** | Consulta tabelas Iceberg do lake (e pode escrever), combinando com os dados do warehouse |
| **Lake Formation** | Permissões por coluna, linha e célula também sobre tabelas Iceberg |

![Diagrama lakehouse com Apache Iceberg - S3 Tables, Glue Data Catalog e motores de consulta](./img/data-engineering/data-engineering-07.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Fazer `UPDATE`/`DELETE` de registros no data lake (ex: direito ao esquecimento)" → tabelas **Apache Iceberg** (Athena, Glue, EMR).
- "Consultar a tabela **como estava** em uma data anterior" → **time travel** do Iceberg.
- "Tabelas Iceberg com **menor esforço operacional** de manutenção" → **S3 Tables** (ou otimização automática do Glue Data Catalog).
- "Vários motores (Athena, Spark, Redshift) sobre os **mesmos dados**, sem cópias" → lakehouse com **Iceberg** + Glue Data Catalog.
- "Streams entregues direto em tabelas transacionais" → **Firehose → Iceberg**.

[↑ Índice](#índice)

## Amazon AppFlow

### Contexto: dados presos em aplicações SaaS

Boa parte dos dados de uma empresa vive em **aplicações SaaS** (*Software as a Service*): CRM no Salesforce, tickets no Zendesk ou no ServiceNow, marketing no Marketo, ERP no SAP, analytics no Google Analytics. Para analisar esses dados junto com os do data lake, alguém precisa **tirá-los** de lá. Escrever integrações com a API de cada SaaS (autenticação, paginação, limites de taxa, mudanças de versão) dá muito trabalho.

[↑ Índice](#índice)

### O que é o AppFlow

O **Amazon AppFlow** é um serviço **gerenciado e sem código** de integração entre **aplicações SaaS** e serviços da AWS, nos **dois sentidos**:

- **Origens e destinos:** dezenas de **conectores** prontos (Salesforce, SAP OData, ServiceNow, Zendesk, Slack, Marketo, Google Analytics...) e, na AWS, **S3**, **Redshift**, EventBridge, entre outros. Também é possível **gravar de volta** no SaaS (ex: atualizar o Salesforce com dados enriquecidos na AWS).
- **Gatilhos dos flows:**
  - **sob demanda**;
  - **agendado**, com transferência **incremental** (só o que mudou desde a última execução);
  - **por evento** (ex: um registro criado no Salesforce dispara o flow).
- **Transformações simples:** mapeamento de campos, filtros, **mascaramento** de dados sensíveis, validações e concatenação.
- **Saída no S3:** em **Parquet**, CSV ou JSON, com **particionamento**, pronta para o Glue Data Catalog e o Athena.
- **Segurança:** criptografia com **KMS** e, para SaaS que suportam, tráfego **privado** via **PrivateLink**, sem passar pela internet.

[↑ Índice](#índice)

### Dicas para a prova

- "Trazer dados do **Salesforce/SAP/ServiceNow/Zendesk** para o S3 ou o Redshift **sem escrever código**" → **AppFlow**.
- "Sincronizar só os registros **novos ou alterados** do SaaS" → flow **agendado incremental**.
- "Os dados do SaaS **não podem trafegar pela internet**" → AppFlow com **PrivateLink** (quando o SaaS suporta).
- "Reagir em tempo real a um registro criado no SaaS" → flow **por evento** (ou integração SaaS → **EventBridge** partner event source).

[↑ Índice](#índice)

## AWS Clean Rooms

### Contexto: analisar dados junto sem entregar os dados

Muitas análises de valor exigem **juntar dados de empresas diferentes**:

- um anunciante e um site de mídia querem saber quantos clientes têm **em comum**, para medir uma campanha;
- um banco e uma varejista querem estudar o comportamento de compra de um público;
- hospitais querem pesquisar resultados de tratamentos sem expor prontuários.

Nenhuma das partes pode simplesmente **enviar** os dados para a outra: há **privacidade**, **LGPD/GDPR**, contratos e segredos comerciais. A solução antiga era contratar um terceiro de confiança ou montar ambientes complexos de troca de dados.

[↑ Índice](#índice)

### O que é o Clean Rooms

O **AWS Clean Rooms** cria uma **"sala limpa"** de dados: um ambiente de **colaboração** em que várias partes analisam o **conjunto combinado** dos seus dados **sem copiar nem expor** os dados brutos umas às outras.

- **Collaboration:** o espaço compartilhado entre os membros (até dezenas de participantes), com papéis definidos: quem pode **consultar**, quem **recebe os resultados** e quem **paga** pelo processamento.
- **Os dados não saem da origem:** cada parte associa **tabelas configuradas** que apontam para os seus dados no **S3 / Glue Data Catalog** (ou em outras fontes suportadas, como Snowflake). Nada é copiado para a outra conta.
- **Analysis rules:** cada dono de dados define **o que pode ser feito** com a sua tabela:
  - **aggregation:** só resultados **agregados** (COUNT, SUM, AVG), com **limites mínimos** de agregação (ex: grupos com pelo menos 100 pessoas), para que ninguém identifique indivíduos;
  - **list:** listar a **interseção** (ex: quais segmentos existem nos dois lados), sem as linhas originais;
  - **custom:** apenas consultas ou templates **previamente aprovados**.
- **Privacidade reforçada:**
  - **differential privacy:** adiciona "ruído" matemático aos resultados para impedir a reidentificação de pessoas;
  - **computação criptográfica** (C3R): os dados podem ser **criptografados** antes de entrar na colaboração e continuar protegidos durante a análise.
- **Clean Rooms ML:** modelos de **lookalike** (encontrar públicos parecidos) treinados sem compartilhar os dados.
- **Auditoria:** consultas registradas, com log disponível para os membros.

![Diagrama AWS Clean Rooms - collaboration entre duas contas sem copiar os dados brutos](./img/aws-clean-rooms/aws-clean-rooms-01.png)

> **Obs:** a diferença para outras formas de compartilhar dados: o **Lake Formation** e o **Redshift data sharing** dão **acesso às tabelas** (a outra conta lê os dados). O **Data Exchange** **entrega ou vende** os dados. O **Clean Rooms** permite **analisar juntos sem que ninguém veja os dados do outro**.

[↑ Índice](#índice)

### Dicas para a prova

- "Duas empresas querem analisar dados **em conjunto** sem **compartilhar os dados brutos**" → **AWS Clean Rooms**.
- "Medir a **sobreposição de públicos** entre anunciante e publisher, protegendo PII" → Clean Rooms com **aggregation/list analysis rules**.
- "Impedir a **reidentificação** de indivíduos nos resultados" → **differential privacy** (e limites mínimos de agregação).
- "Dar a outra conta **acesso de leitura** às tabelas do data lake" → **Lake Formation** (não é Clean Rooms).

[↑ Índice](#índice)

## Pipelines de dados de ponta a ponta

### Camada de tempo real

O padrão mais comum para streaming na AWS usa **um stream de entrada** com **vários consumidores independentes**:

- **processamento em tempo real:** o Managed Flink calcula métricas por janela e detecta anomalias, publicando os resultados em outro stream ou no OpenSearch (dashboards ao vivo);
- **alertas:** uma Lambda lê o stream de alertas e notifica pelo SNS;
- **arquivo histórico:** o Firehose copia **todos** os eventos brutos para o S3, alimentando o data lake.

![Diagrama Pipelines - Camada de tempo real com Kinesis, Flink, Firehose, Lambda e SNS](./img/data-pipelines/data-pipelines-01.png)

[↑ Índice](#índice)

### Camada analítica

A outra metade do pipeline trabalha em **lote**:

- **ingestão:** os dados chegam ao S3 continuamente, pelo Firehose a cada minuto;
- **transformação:** um job do **Glue**, disparado por evento ou por agenda, converte para **Parquet particionado** e atualiza o **catálogo**;
- **consumo:** o **Athena** responde perguntas ad hoc, o **Redshift** (`COPY` ou Spectrum) atende o BI recorrente e o **QuickSight** mostra os dashboards.

![Diagrama Pipelines - Camada analítica com Firehose, S3, Glue, Athena, Redshift e QuickSight](./img/data-pipelines/data-pipelines-02.png)

**Orquestração de pipelines em lote:**

- **Glue workflows/triggers:** para pipelines que são só crawlers e jobs do Glue.
- **Step Functions:** orquestração serverless de Glue, EMR, Batch, Lambda, Athena e Redshift (Data API), com retries e tratamento de erros (ver [AWS Step Functions](service-communication.md#aws-step-functions)).
- **Amazon MWAA** (*Managed Workflows for Apache Airflow*): **Airflow gerenciado**, para quem já usa DAGs do Airflow ou precisa do ecossistema de operadores dele.
- **AWS Data Pipeline:** serviço antigo, em **modo de manutenção** (sem novos clientes). Em questões novas, prefira Glue, Step Functions ou MWAA.

[↑ Índice](#índice)

### Comparação: streams, filas e armazenamento

| | Kinesis Data Streams | SQS Standard | SQS FIFO | SNS | DynamoDB | S3 |
|---|---|---|---|---|---|---|
| Dados | Imutáveis | Imutáveis | Imutáveis | Imutáveis | **Mutáveis** | **Mutáveis** |
| Retenção | 24 h a 365 dias (Firehose exporta para o S3) | 1 min a 14 dias | 1 min a 14 dias | **Nenhuma** | Infinita (ou TTL) | Infinita (ou lifecycle) |
| Ordem | Por shard | Nenhuma | Por message group | Nenhuma (exceto SNS FIFO) | Nenhuma | Nenhuma |
| Escala | Shards ou on-demand | Praticamente ilimitada | 300 msg/s (mais com batching e high throughput) | Praticamente ilimitada | RCU/WCU ou on-demand | Ilimitada (3.500 PUT / 5.500 GET por s por prefixo) |
| Leitores | EC2, Lambda, Firehose, Flink, KCL | EC2, Lambda | EC2, Lambda | HTTP, Lambda, e-mail, SQS… | DynamoDB Streams, apps | SDK, S3 Event Notifications |
| Latência | ~70 a 200 ms (Firehose: buffer de segundos a minutos) | Baixa (10 a 100 ms) | Baixa | Baixa | Milissegundos | Baixa |

[↑ Índice](#índice)

### Comparação: EMR, Athena e Redshift

| | Amazon EMR | Amazon Athena | Amazon Redshift |
|---|---|---|---|
| O que é | Plataforma de big data (Spark, Hive, Presto, HBase…) | SQL serverless sobre o S3 | Data warehouse colunar e MPP |
| Infraestrutura | Clusters (ou EMR Serverless/EKS) | **Nenhuma** | Cluster provisionado ou Serverless |
| Onde ficam os dados | S3 (EMRFS), HDFS temporário, DynamoDB | **S3** (ou fontes federadas) | Managed storage (e S3 via Spectrum) |
| Consultas | Qualquer processamento: ETL, ML, streaming | SQL simples a moderado, ad hoc | SQL **avançado**, alta concorrência, BI |
| Custo | Instâncias (Spot, On-Demand, RI) | **Por TB lido** | Por nó-hora ou RPU-hora (Reserved para uso contínuo) |
| Quando escolher | Ferramentas big data, controle total, transformações complexas | Consultas eventuais, logs, exploração do lake | Dashboards e relatórios frequentes, modelagem de warehouse |

> **Obs:** a escolha costuma seguir a **frequência e a complexidade** das consultas. **Eventual e simples** → Athena. **Frequente, complexa e com muitos usuários** → Redshift. **Processamento** (não só consulta) com Spark ou Hadoop → EMR (ou Glue).

[↑ Índice](#índice)

### Dicas para a prova

- "Mesmos eventos para **tempo real** e para **histórico**" → **Kinesis Data Streams** com **vários consumidores** (Flink ou Lambda + Firehose → S3).
- "Ingestão de IoT para análise **barata** e consultas ad hoc" → **IoT Core → Kinesis/Firehose → S3 (Parquet) → Glue Data Catalog → Athena → QuickSight**.
- "Orquestrar Glue, EMR e Batch com tratamento de erros" → **Step Functions**. "Já usa Airflow" → **MWAA**.
- "AWS Data Pipeline" em alternativas → normalmente **não** é a melhor resposta hoje.
- "Athena ou Redshift?" → **frequência, concorrência e complexidade** das consultas.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Visão geral: qual serviço de dados usar

| Necessidade | Serviço |
|---|---|
| Ingerir eventos em tempo real, com ordem, vários consumidores e replay | [Kinesis Data Streams](#amazon-kinesis-data-streams) |
| Entregar streams no S3, Redshift, OpenSearch ou Splunk sem código | [Data Firehose](#amazon-data-firehose) |
| Agregações e detecção de padrões em tempo real, com estado | [Managed Service for Apache Flink](#amazon-managed-service-for-apache-flink) |
| Kafka gerenciado, migração de Kafka | [Amazon MSK](#amazon-msk) |
| Jobs longos em containers, com Spot e GPU | [AWS Batch](#aws-batch) |
| Big data com Spark, Hive, Presto ou Hadoop | [Amazon EMR](#amazon-emr) |
| Catálogo de metadados e ETL serverless | [AWS Glue](#aws-glue) |
| Permissões por coluna, linha e célula no data lake, compartilhamento entre contas | [AWS Lake Formation](#aws-lake-formation) |
| Data warehouse para BI com SQL complexo | [Amazon Redshift](#amazon-redshift) |
| SQL serverless sobre o S3 | [Amazon Athena](#amazon-athena) |
| Dashboards e BI serverless | [Amazon QuickSight](#amazon-quicksight) |
| Montar o pipeline de ponta a ponta | [Pipelines de dados](#pipelines-de-dados-de-ponta-a-ponta) |

[↑ Índice](#índice)

### Fundamentos

| Pergunta do cenário | Solução |
|---|---|
| Relatório pesado deixa o banco de produção lento | [OLTP vs. OLAP](#oltp-vs-olap-bancos-para-a-aplicação-e-bancos-para-análise) |
| Resposta em segundos ou uma vez por dia? | [Batch vs. streaming](#batch-vs-streaming) |
| Transformar antes ou depois de carregar? Sem pipeline? | [ETL, ELT e zero-ETL](#etl-e-elt) |
| Data lake, data warehouse ou lakehouse? | [Data lake e data warehouse](#data-lake-data-warehouse-e-lakehouse) |
| Consultas no S3 caras e lentas | [Formatos e particionamento](#formatos-de-arquivo-compressão-e-particionamento) |
| Qual serviço para cada etapa do pipeline? | [Camadas de um pipeline](#as-camadas-de-um-pipeline-na-aws) |

[↑ Índice](#índice)

### Streaming (Kinesis, Firehose, Flink, MSK)

| Pergunta do cenário | Solução |
|---|---|
| Eventos em tempo real, ordem por chave, replay | [Kinesis Data Streams](#o-que-é-o-kinesis-data-streams) |
| ProvisionedThroughputExceeded, hot shard, provisioned ou on-demand? | [Partition key e capacidade](#partition-key-shards-e-capacidade) |
| Muitos consumidores, latência alta, Lambda travando no erro | [Consumidores](#consumidores-shared-throughput-e-enhanced-fan-out) |
| Consumidor ficando para trás | [Monitoramento](#monitoramento-e-operação) |
| Kinesis ou SQS? | [Comparação](#kinesis-data-streams-vs-sqs) |
| Entregar no S3/Redshift/OpenSearch, near real-time | [Data Firehose](#o-que-é-o-firehose) |
| JSON → Parquet, partição por campo, Lambda no caminho | [Buffer e transformação](#buffer-transformação-e-conversão-de-formato) |
| Kinesis Data Streams ou Firehose? | [Comparação](#firehose-vs-kinesis-data-streams) |
| Janelas de tempo, anomalias, SQL sobre streams | [Managed Flink](#o-que-é-o-managed-service-for-apache-flink) |
| Flink ou Lambda? | [Comparação](#flink-vs-lambda-para-streams) |
| Migrar Kafka, MSK Serverless, CDC, DR do Kafka | [Amazon MSK](#o-que-é-o-msk) |
| Kinesis ou MSK? | [Comparação](#kinesis-data-streams-vs-msk) |

[↑ Índice](#índice)

### Processamento em lote (Batch, EMR)

| Pergunta do cenário | Solução |
|---|---|
| Jobs longos, GPU, milhares de jobs com Spot | [AWS Batch](#o-que-é-o-aws-batch) |
| Batch ou Lambda? | [Comparação](#batch-vs-lambda) |
| Job por arquivo no S3, pipeline agendado | [Arquiteturas com o Batch](#arquiteturas-com-o-batch) |
| Cron, Lambda, Batch, Fargate ou EMR? | [Estratégias para rodar jobs](#estratégias-para-rodar-jobs-na-aws) |
| Spark, Hive, Hadoop; EMR on EC2, on EKS ou Serverless? | [Amazon EMR](#o-que-é-o-emr) |
| Reduzir custo do EMR, Spot, transient | [Tipos de nó e compra](#tipos-de-nó-e-opções-de-compra) |
| Criptografia, Kerberos, permissões por job | [Segurança do EMR](#segurança-do-emr) |

[↑ Índice](#índice)

### Catálogo, ETL e governança (Glue, Lake Formation)

| Pergunta do cenário | Solução |
|---|---|
| Descobrir schemas, catálogo para Athena/EMR/Spectrum | [Data Catalog e crawlers](#glue-data-catalog-e-crawlers) |
| ETL serverless, só arquivos novos, DataBrew, Data Quality | [Glue ETL jobs](#glue-etl-jobs) |
| Lambda, Glue ou EMR para transformar? | [Comparação](#glue-vs-emr-vs-lambda-para-transformação) |
| Acesso por coluna, linha ou célula; LF-Tags | [Lake Formation](#o-que-é-o-lake-formation) |
| Compartilhar tabelas entre contas, data mesh | [Cross-account](#compartilhamento-entre-contas-e-data-mesh) |
| UPDATE/DELETE, time travel e vários motores sobre o lake | [Lakehouse com Iceberg](#iceberg-na-aws) |
| Dados de SaaS (Salesforce, SAP) para o S3 sem código | [AppFlow](#o-que-é-o-appflow) |
| Analisar dados com outra empresa sem compartilhar os brutos | [Clean Rooms](#o-que-é-o-clean-rooms) |

[↑ Índice](#índice)

### Análise e visualização (Redshift, Athena, QuickSight)

| Pergunta do cenário | Solução |
|---|---|
| Data warehouse, Provisioned ou Serverless, ingestão, Enhanced VPC Routing | [Redshift](#o-que-é-o-redshift) |
| DR do Redshift, snapshots cross-region com KMS | [Snapshots](#snapshots-e-recuperação-de-desastres) |
| Consultar o S3 ou o Aurora a partir do Redshift, compartilhar sem copiar | [Spectrum, federated query e data sharing](#redshift-spectrum-federated-query-e-data-sharing) |
| Consultas curtas lentas, muitos usuários simultâneos | [WLM e concurrency scaling](#workload-management-e-concurrency-scaling) |
| SQL serverless no S3, logs, CUR, workgroups | [Athena](#o-que-é-o-athena) |
| Athena caro ou lento | [Desempenho e custo](#desempenho-e-custo) |
| SQL sobre DynamoDB, RDS e S3 juntos | [Federated query](#federated-query) |
| Dashboards, SPICE, RLS/CLS, embedded | [QuickSight](#o-que-é-o-quicksight) |

[↑ Índice](#índice)

### Arquitetura (pipelines)

| Pergunta do cenário | Solução |
|---|---|
| Tempo real e histórico a partir dos mesmos eventos | [Camada de tempo real](#camada-de-tempo-real) |
| Ingestão → data lake → SQL → dashboards; orquestração | [Camada analítica](#camada-analítica) |
| Kinesis, SQS, SNS, DynamoDB ou S3? | [Streams, filas e armazenamento](#comparação-streams-filas-e-armazenamento) |
| EMR, Athena ou Redshift? | [Comparação](#comparação-emr-athena-e-redshift) |

[↑ Índice](#índice)
