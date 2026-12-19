---
titulo: Migration
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS Transform
  - AWS Transform MGN (antigo AWS Application Migration Service)
  - Migration Evaluator
  - AWS Application Discovery Service e AWS Migration Hub (em aposentadoria)
  - AWS DMS
  - AWS SCT e DMS Schema Conversion
  - AWS DataSync
  - AWS Snow Family
  - AWS Data Transfer Terminal
  - Amazon Elastic VMware Service (EVS)
criado-em: 2026-12-01
atualizado-em: 2026-12-18
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, migration, modernization, 7rs, rehost, replatform, refactor, mgn, aws-transform, dms, sct, cdc, mainframe, vmware, strangler-fig, wave-planning]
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
> **Por que cai na prova:** a SAP-C03 cobra o desenho da **jornada** de migração, não só a ferramenta:
>
> - **escolher a estratégia** certa para cada aplicação (os 7 Rs) diante de prazo, custo e risco (task 4.1);
> - **descobrir** o que existe e as **dependências** antes de mover, e agrupar em **ondas**;
> - migrar servidores com **parada mínima** (replicação contínua + cutover);
> - migrar **bancos** sem parar o negócio (full load + **CDC**) e entre **motores diferentes** (SCT);
> - decidir entre transferência **online e offline** pelo volume e pela banda;
> - **modernizar** legado de forma incremental e segura (strangler fig, AWS Transform), integrando o sistema antigo com o novo (task 1.3.3).

## Índice

- **Planejamento:** [Estratégias de migração](#estratégias-de-migração) · [Descoberta e planejamento](#descoberta-e-planejamento)
- **Execução:** [Rehost com o AWS Transform MGN](#rehost-com-o-aws-transform-mgn) · [Migração de bancos de dados](#migração-de-bancos-de-dados) · [Migração de dados em volume](#migração-de-dados-em-volume)
- **Modernização:** [Replatform e refactor](#replatform-e-refactor) · [AWS Transform e legado](#aws-transform-e-modernização-de-legado)
- **Ver também:** [AWS DataSync](storage.md#aws-datasync) · [AWS Transfer Family](storage.md#aws-transfer-family) · [Amazon MQ](service-communication.md#amazon-mq) · [Padrões de integração](service-communication.md#padrões-de-integração) · [AWS Direct Connect](vpc.md#aws-direct-connect) · [AWS Control Tower](identity-and-federation.md#aws-control-tower) · [Amazon Aurora](databases.md#amazon-aurora) · [Disaster Recovery](disaster-recovery.md)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Estratégias de migração

### Contexto: por que migrar e por onde começar

Uma empresa raramente migra "um servidor". Ela migra um **portfólio**: centenas de aplicações, bancos e arquivos, com donos, dependências e prazos diferentes. Os motivos mais comuns são:

- **fim do contrato** do data center ou do hardware (o prazo é fixo e curto);
- **custo**: trocar compra de hardware (CapEx) por pagamento pelo uso (OpEx);
- **agilidade e escala**: lançar mais rápido, escalar sob demanda;
- **licenças e suporte**: sistema operacional ou banco fora de suporte;
- **aquisições e fusões**: juntar ambientes diferentes.

A AWS organiza a jornada em **três fases**, usadas também pelo **MAP** (*Migration Acceleration Program*, o programa com metodologia, parceiros e créditos para grandes migrações):

1. **Assess** (avaliar): inventário de alto nível, **TCO** (custo total de propriedade) e **business case**. Responde "vale a pena e quanto vamos economizar?".
2. **Mobilize** (mobilizar): descoberta detalhada, mapa de dependências, escolha da estratégia por aplicação, **landing zone** pronta, plano de **ondas** e uma migração **piloto**.
3. **Migrate & Modernize**: migrar onda a onda, fazer o **cutover** (a troca definitiva para o ambiente novo) e otimizar depois.

![Diagrama Migration - Fases assess, mobilize e migrate & modernize com os serviços de cada uma](./img/migration/migration-02.png)

[↑ Índice](#índice)

### Os 7 Rs

Cada aplicação do portfólio recebe **uma** estratégia. A AWS chama o conjunto de **7 Rs**:

| Estratégia | O que é | Exemplo | Quando escolher |
|---|---|---|---|
| **Retire** | **Desligar** a aplicação | Sistema duplicado após uma fusão, relatório que ninguém abre | Na descoberta, é comum achar 10% a 20% do portfólio sem uso |
| **Retain** | **Manter** onde está (por enquanto) | Sistema que será substituído em 1 ano, mainframe sem plano, requisito de latência com a fábrica | Migração não traz benefício agora ou há bloqueio (licença, compliance, dependência) |
| **Rehost** | **Lift-and-shift**: mover o servidor como está para EC2 | VM Windows com IIS vira uma instância EC2 igual | **Prazo curto** e escala grande. Otimizar depois, já na nuvem |
| **Relocate** | Mover a **plataforma de virtualização** inteira, sem converter as VMs | VMware on-premises → **Amazon EVS** (VMware Cloud Foundation na AWS), com o **HCX** | Muitas VMs VMware, time que quer manter as ferramentas VMware, prazo agressivo |
| **Repurchase** | Trocar por outro produto, geralmente **SaaS** (*drop and shop*) | CRM próprio → Salesforce; e-mail on-premises → serviço gerenciado | Existe um produto de mercado que resolve, e a customização não é diferencial |
| **Replatform** | **Lift-tinker-and-shift**: mover com **pequenas otimizações**, sem mudar o código principal | Banco em VM → **RDS/Aurora**; app Java → **Elastic Beanstalk** ou container no **ECS** | Ganhar gerenciamento (backup, patch, Multi-AZ) com pouco esforço |
| **Refactor** (re-architect) | **Reescrever** ou redesenhar como cloud-native | Monolito → microsserviços com Lambda, ECS, DynamoDB, filas e eventos | Necessidade de escala, agilidade ou novas funcionalidades que a arquitetura atual não suporta |

![Diagrama Migration - Os 7 Rs em ordem de esforço e benefício](./img/migration/migration-01.png)

**Como pensar a escolha:**

- **Esforço × benefício:** da esquerda para a direita, cresce o esforço e cresce o ganho de nuvem (custo operacional, escala, agilidade).
- **Migrar primeiro, modernizar depois:** com prazo curto (data center fechando), a resposta costuma ser **rehost** em escala e modernização **depois**, já na AWS. Rehost também reduz custo: instâncias são dimensionadas pelo **uso real**, não pelo hardware antigo.
- **Licenças:** mover Windows/SQL Server/Oracle exige olhar **BYOL** (*bring your own license*), **Dedicated Hosts** (licenças por socket ou core) e o **License Manager**. Replatform para Aurora/PostgreSQL elimina a licença do banco comercial.
- **Os Rs "originais":** a lista começou com 5 Rs (Gartner) e virou 6 Rs com *retire*. A AWS acrescentou o **relocate**, chegando a 7.

[↑ Índice](#índice)

### Dicas para a prova

- "Data center **fecha em poucos meses**, centenas de servidores" → **rehost** com o **AWS Transform MGN**. Modernizar depois.
- "Aplicação **sem uso** encontrada na descoberta" → **retire**.
- "Aplicação será **substituída** em breve ou tem **bloqueio** de compliance/latência" → **retain**.
- "Centenas de **VMs VMware**, manter as **ferramentas VMware**, prazo agressivo" → **relocate** para o **Amazon EVS** (ou VMware Cloud on AWS em questões antigas).
- "Substituir o sistema próprio por **SaaS**" → **repurchase**.
- "Reduzir o **esforço operacional** do banco (backup, patch, alta disponibilidade) **sem mudar** a aplicação" → **replatform** para **RDS/Aurora**.
- "Escalar partes da aplicação **de forma independente**, entregar funcionalidades mais rápido" → **refactor** para microsserviços (incremental, com **strangler fig**).
- "Eliminar o custo de **licença** de Oracle/SQL Server" → replatform/refactor para **Aurora PostgreSQL** (com **SCT/DMS**; para SQL Server, **Babelfish** reduz mudanças no código).

[↑ Índice](#índice)

## Descoberta e planejamento

### Contexto: conhecer o que existe antes de mover

O inventário "oficial" de uma empresa quase nunca está certo. Há servidores que ninguém lembra, aplicações que dependem de um banco "de outro time" e jobs que rodam uma vez por mês. Migrar sem descobrir isso causa os problemas clássicos:

- a aplicação sobe na AWS, mas **chama um servidor que ficou on-premises**, com latência alta (ou para de funcionar);
- a instância é dimensionada pelo **hardware antigo**, não pelo **uso real**, e o custo explode;
- duas aplicações que **conversam muito** são migradas em ondas diferentes, e o tráfego híbrido fica caro e lento.

A descoberta responde três perguntas: **o que existe** (servidores, specs, sistema operacional, software), **quanto é usado** (CPU, memória, disco, rede) e **quem fala com quem** (dependências de rede).

[↑ Índice](#índice)

### Descoberta e mapa de dependências

**Avaliação de custo (fase assess):**

- **Migration Evaluator** (antigo TSO Logic):
  - gera o **business case** e a projeção de **TCO** na AWS, com recomendações de instâncias e de licenciamento (incluindo cenários de BYOL);
  - coleta dados com o **Migration Evaluator Collector** (agentless, lê o vCenter, Hyper-V, WMI e SSH) ou importa planilhas e exportações de outras ferramentas (RVTools, CMDB);
  - entrega um relatório executivo (*Quick Insights*) em poucas semanas;
  - é **gratuito** e pensado para o **começo** da jornada, quando ainda se decide se e quanto migrar.

**Descoberta detalhada (fase mobilize):**

- **AWS Transform (descoberta e avaliação):**
  - o caminho **atual** da AWS: um agente de IA coleta dados com o **AWS Transform discovery tool** (coletor agentless para VMware, Hyper-V e bancos de dados) ou importa dados de ferramentas de terceiros e até documentos não estruturados;
  - gera inventário, **mapa de dependências**, recomendações de instância e de estratégia, business case e o **plano de ondas**.
- **AWS Application Discovery Service (ADS)** (clássico das questões):
  - **Agentless Collector**: um appliance (OVA) no **vCenter** coleta inventário e uso das VMs **sem instalar nada** nelas. Não vê processos internos;
  - **Discovery Agent**: instalado em **cada servidor** (físico ou virtual, Windows ou Linux), coleta specs, uso, **processos** e **conexões de rede**, a base do **mapa de dependências**;
  - os dados ficam no **Migration Hub** e podem ser **exportados** para análise no **Athena** e no **QuickSight**.
- **AWS Migration Hub** (clássico das questões): o painel central para **acompanhar** o progresso das migrações (por servidor e por aplicação) feitas com várias ferramentas, além do **Strategy Recommendations** (sugestão de R por aplicação).

> **Obs:** o **Migration Hub**, o **Application Discovery Service** e o **Refactor Spaces** **não aceitam novos clientes desde 7 de novembro de 2025**, e o Migration Hub e o ADS **se aposentam em 31 de março de 2027**. A recomendação é o **AWS Transform**, que absorveu Strategy Recommendations, recomendações de EC2, Journeys e Orchestrator. O **DMS Fleet Advisor** (inventário de bancos) chegou ao fim do suporte em **maio de 2026**. Em questões, "ADS + Migration Hub" ainda aparece como a resposta clássica para descoberta e acompanhamento.

**Quando usar agente ou agentless (padrão ADS):**

| Necessidade | Escolha |
|---|---|
| Inventário rápido de um ambiente **VMware**, sem tocar nas VMs | **Agentless** (coletor no vCenter) |
| **Dependências** entre servidores (quem conecta em quem, em qual porta) | **Agente** em cada servidor |
| Servidores **físicos** ou fora do VMware (Hyper-V, outra nuvem) | **Agente** (ou o discovery tool do AWS Transform para Hyper-V) |
| Analisar os dados coletados com SQL | Exportar para o **S3** e consultar com **Athena** |

[↑ Índice](#índice)

### Avaliação do portfólio e ondas de migração

- **Avaliação do portfólio:** cada aplicação recebe um **R**, uma **complexidade** e uma **prioridade** (valor de negócio × facilidade de migrar). Critérios típicos: dependências, criticidade, janela de manutenção permitida, licenças, requisitos de compliance e de latência.
- **Ondas** (*waves*): grupos de aplicações migrados **juntos**:
  - aplicações com **muitas dependências** entre si vão na **mesma onda** (evita tráfego híbrido e latência);
  - as **primeiras ondas** são pequenas e de **baixo risco**: servem para testar o processo, treinar o time e criar a "**fábrica de migração**" (*migration factory*), um processo repetível com automação;
  - a cadência aumenta a cada onda (ex: 10, depois 50, depois 200 servidores por onda);
  - o **Cloud Migration Factory on AWS** (uma solução da AWS) automatiza tarefas repetitivas em escala com o MGN (pré-requisitos, instalação do agente, cutover).
- **Landing zone antes da primeira onda:**
  - a migração precisa de um ambiente **multi-conta** pronto: contas, rede (VPCs, Transit Gateway, conectividade híbrida com **Direct Connect** ou **VPN**), identidade, logs e guardrails;
  - o padrão é o **AWS Control Tower** (ver [identity-and-federation.md](identity-and-federation.md#aws-control-tower)). O AWS Transform também pode gerar a landing zone e a rede da VPC a partir da descoberta.
- **Rastreamento de custo e do MAP:** tags de migração (`map-migrated`) aplicadas aos recursos migrados para medir o consumo e receber os créditos do MAP.

[↑ Índice](#índice)

### Dicas para a prova

- "Business case e **TCO** da migração, comparar com o custo on-premises" → **Migration Evaluator**.
- "Descobrir servidores **VMware** sem instalar nada nas VMs" → **coletor agentless** (ADS Agentless Collector ou discovery tool do AWS Transform).
- "Mapear **dependências** de rede e **processos** entre servidores" → **ADS Discovery Agent** em cada servidor (ou AWS Transform).
- "Analisar os dados de descoberta com **SQL**" → exportação do ADS para o **S3** + **Athena**.
- "Acompanhar o **progresso** da migração de várias ferramentas em um só lugar" → **Migration Hub** (clássico) ou **AWS Transform** (atual).
- "Aplicações que **conversam muito**" → na **mesma onda**.
- "Preparar contas, rede e guardrails **antes** da migração" → **landing zone** com **Control Tower**.
- "Migrar milhares de servidores com processo repetível e automatizado" → **migration factory** (Cloud Migration Factory + MGN) ou **AWS Transform**.

[↑ Índice](#índice)

## Rehost com o AWS Transform MGN

### Contexto: lift-and-shift com parada mínima

O jeito mais simples de levar um servidor para a nuvem seria: desligar, copiar o disco inteiro, subir na AWS. O problema é o **tempo parado**: copiar 2 TB por uma VPN pode levar dias, e a aplicação ficaria fora do ar todo esse tempo.

A solução é a **replicação contínua em nível de bloco**:

- um agente lê **cada bloco** do disco do servidor de origem e envia para a AWS;
- depois da **cópia inicial**, ele envia só os blocos que **mudam**, continuamente;
- o servidor de origem **continua em produção** o tempo todo;
- no **cutover**, a diferença entre origem e destino é de **segundos**, e a parada se resume a desligar a origem, subir a cópia e trocar o DNS: **minutos**.

O **AWS Transform MGN** (até 2026, **AWS Application Migration Service**, ou só **MGN**) é o serviço que faz isso. É a ferramenta **recomendada** para **rehost**.

[↑ Índice](#índice)

### Como funciona a replicação

- **Origem:** servidores **Windows ou Linux** (físicos, VMware, Hyper-V, outra nuvem, ou EC2 em outra Region/conta). Não importa o hypervisor: a cópia é do **disco**, por dentro do sistema operacional.
- **AWS Replication Agent:** instalado em cada servidor de origem.
  - Envia os blocos por **TCP 1500** para os replication servers.
  - Fala com o endpoint do MGN por **TCP 443** (controle).
- **Staging area subnet** (na conta de destino):
  - **replication servers**: instâncias EC2 **leves** gerenciadas pelo serviço, que recebem os dados (um replication server atende vários servidores de origem);
  - **volumes EBS de staging**, baratos, um por disco de origem;
  - **snapshots EBS** periódicos, que permitem lançar o servidor em um **ponto no tempo** recente.
- **Replication settings template:** define a subnet de staging, o tipo dos replication servers, o tipo de volume, a **criptografia** com KMS e o uso de **IP privado** (para replicar por **Direct Connect** ou **VPN**, sem internet).
- **Criptografia:** os dados são criptografados **em trânsito** (TLS) e **em repouso** (EBS com KMS).
- **Agentless (vCenter):** existe uma opção de replicação **sem agente** para VMware, mas ela **entra em sunset** (acesso encerrado em **15 de dezembro de 2027**). A opção padrão é o **agente**.

![Diagrama AWS Transform MGN - Replicação contínua por blocos, staging area e instâncias de teste e cutover](./img/aws-transform-mgn/aws-transform-mgn-01.png)

[↑ Índice](#índice)

### Testes e cutover

- **Launch template:** cada servidor tem um **EC2 launch template** (gerado automaticamente) com a subnet operacional, o security group, o tipo de instância e as tags. O **right-sizing** pode escolher o tipo de instância a partir do **hardware** da origem.
- **Conversão:** ao lançar, o MGN **converte** o disco para rodar no EC2 (drivers, bootloader, configuração de rede) e cria a instância na **subnet operacional**. Os volumes de staging não são alterados.
- **Ciclo de vida de cada servidor:**
  1. **Not ready** → replicação inicial em andamento;
  2. **Ready for testing** → lançar uma **instância de teste**. A replicação **continua**;
  3. teste OK → **Ready for cutover**;
  4. **cutover**: parar a aplicação na origem, esperar o último bloco, lançar a **instância de cutover**, apontar o DNS;
  5. **Finalize cutover** → a replicação **para** e os recursos de staging são removidos. O servidor pode ser **arquivado**.
- **Post-launch actions:** documentos do **Systems Manager** executados automaticamente nas instâncias lançadas (instalar o SSM Agent e o CloudWatch Agent, remover software do hypervisor antigo, rodar scripts próprios).
- **Aplicações e ondas:** servidores podem ser agrupados em **applications** e **waves** para lançar e acompanhar em lote. Com **multi-conta**, uma conta central gerencia a migração para várias contas de destino.
- **Custo:** o serviço é **gratuito por 90 dias** (2.160 horas) por servidor. Paga-se os recursos (replication servers, EBS, snapshots, transferência).

> **Obs:** o **MGN** usa a **mesma tecnologia** do **AWS Elastic Disaster Recovery** (antigo CloudEndure). A diferença é o propósito: o MGN replica para **migrar** (cutover e fim), o DRS replica **continuamente** para **recuperar** em caso de desastre (ver [Disaster Recovery](disaster-recovery.md#aws-elastic-disaster-recovery)). O antigo **Server Migration Service (SMS)** e o **CloudEndure Migration** foram **descontinuados** e substituídos pelo MGN.

**Outras opções de rehost:**

| Opção | Quando usar |
|---|---|
| **AWS Transform MGN** | Padrão para rehost: replicação contínua, parada de minutos, qualquer origem |
| **AWS Transform (agente de migração)** | Migração de **VMware** e outras em escala: o agente faz descoberta, ondas, rede e usa o MGN para replicar |
| **VM Import/Export** | Importar uma **imagem de VM** (OVA, VMDK, VHD) como **AMI**. Cópia **única**, sem replicação contínua. Útil para poucas VMs, imagens "golden" ou exportar instâncias de volta |
| **Amazon EVS + HCX** | **Relocate**: levar as VMs VMware para o VMware Cloud Foundation na AWS, sem converter |

[↑ Índice](#índice)

### Dicas para a prova

- "Migrar **centenas de servidores** (físicos, VMware, Hyper-V, outra nuvem) com **downtime mínimo**" → **AWS Transform MGN** (Application Migration Service).
- "Testar a aplicação na AWS **sem interromper** a replicação nem a produção" → **instância de teste** do MGN.
- "Replicação **não pode passar pela internet**" → MGN com **IP privado** sobre **Direct Connect/VPN** (e VPC endpoints).
- "Replicação parada" → liberar **TCP 1500** (origem → replication servers) e **TCP 443** (origem e replication servers → endpoints do MGN, S3, EC2). Sem inspeção SSL no caminho.
- "Instalar agentes e configurar automaticamente as instâncias migradas" → **post-launch actions** (SSM).
- "Importar uma **imagem de VM** como AMI, uma única vez" → **VM Import/Export**.
- "Mesma replicação, mas para **DR**" → **Elastic Disaster Recovery**, não MGN.
- Respostas com **SMS** ou **CloudEndure Migration** são **desatualizadas**.

[↑ Índice](#índice)

## Migração de bancos de dados

### Contexto: migrar dados que não podem parar

Um banco de produção recebe escritas o tempo todo. Um **dump e restore** (exportar, copiar, importar) exige **parar as escritas** durante todo o processo: com 5 TB, isso pode significar horas ou dias fora do ar.

A técnica padrão para evitar isso tem duas etapas:

- **Full load:** copia **todos** os dados existentes, com o banco de origem em produção.
- **CDC** (*Change Data Capture*): enquanto e depois que o full load roda, as **mudanças** (inserts, updates, deletes) são **lidas do log de transações** da origem (redo log do Oracle, binlog do MySQL, WAL do PostgreSQL) e **aplicadas** no destino.

Quando o destino está "em dia" (*lag* perto de zero), basta uma parada curta para apontar a aplicação para o banco novo.

Há dois tipos de migração:

- **Homogênea:** mesmo motor (MySQL → RDS MySQL, PostgreSQL → Aurora PostgreSQL). O schema é compatível; basta mover os dados.
- **Heterogênea:** motores diferentes (Oracle → Aurora PostgreSQL, SQL Server → MySQL). Além dos dados, é preciso **converter o schema** e o **código** do banco (stored procedures, funções, triggers, tipos de dados).

[↑ Índice](#índice)

### AWS DMS: full load e CDC

O **AWS Database Migration Service (DMS)** migra **dados** entre bancos (e outros armazenamentos), com a origem em produção:

- **Componentes:**
  - **replication instance**: uma instância EC2 gerenciada que executa as tarefas. Pode ser **Multi-AZ** para alta disponibilidade. Precisa de acesso de rede à origem e ao destino;
  - **DMS Serverless**: o serviço provisiona e **escala** a capacidade automaticamente, sem escolher instância;
  - **endpoints**: as conexões de **origem** e de **destino** (credenciais, de preferência no **Secrets Manager**, e TLS);
  - **replication task**: o que migrar (tabelas, com regras de seleção e **transformação**, como renomear schema ou coluna) e o tipo de tarefa.
- **Tipos de tarefa:**
  - **full load** (cópia única);
  - **full load + CDC** (o padrão para migrar com parada mínima);
  - **CDC only** (só as mudanças, depois de uma carga feita por ferramenta nativa).
- **Pré-requisitos do CDC na origem:** o log precisa ter detalhe suficiente, por exemplo, **supplemental logging** e ARCHIVELOG no Oracle, **binlog** em formato `ROW` no MySQL, **logical replication** no PostgreSQL, MS-CDC no SQL Server. Também é preciso **reter** os logs por tempo suficiente.
- **Origens e destinos:**
  - origens: Oracle, SQL Server, MySQL, MariaDB, PostgreSQL, Db2, SAP ASE, MongoDB, S3 e outros, on-premises, em EC2 ou no RDS;
  - destinos: RDS, Aurora, **Redshift**, **DynamoDB**, **S3** (data lake, em CSV ou Parquet), DocumentDB, Neptune, OpenSearch, **Kinesis Data Streams** e **Kafka/MSK** (streaming de mudanças).
- **Validação de dados:** compara **linha a linha** origem e destino e reporta divergências.
- **Premigration assessment:** verifica antes de rodar problemas como tipos não suportados, LOBs e tabelas sem chave primária.
- **LOBs** (*large objects*, colunas grandes como BLOB e CLOB): **limited LOB mode** (mais rápido, trunca acima de um tamanho) ou **full LOB mode** (completo, mais lento).
- **O que o DMS não faz bem sozinho:** ele cria as tabelas com o **mínimo** (sem índices secundários, constraints completas, stored procedures, views). O schema completo vem do **SCT/DMS Schema Conversion** ou da ferramenta nativa.
- **DMS homogeneous data migrations:** para MySQL, PostgreSQL e MongoDB, o DMS pode usar as **ferramentas nativas** do motor, de forma serverless, com melhor fidelidade.

![Diagrama DMS - SCT para o schema, DMS para full load e CDC, validação e cutover](./img/aws-dms/aws-dms-01.png)

[↑ Índice](#índice)

### AWS SCT e migrações heterogêneas

- **AWS SCT** (*Schema Conversion Tool*):
  - aplicação **desktop** (Windows/Linux) que converte o **schema** e o **código** do banco (PL/SQL, T-SQL) para o motor de destino;
  - gera o **assessment report**: quanto é convertido **automaticamente** e o que exige **trabalho manual** (*action items*), base para estimar o esforço;
  - também converte **data warehouses** (Teradata, Netezza, Oracle, Vertica, Greenplum, BigQuery, Snowflake) para o **Redshift**, com **data extraction agents** que extraem os dados em paralelo;
  - converte **SQL embutido** no código da aplicação (ex: Java, C#).
- **DMS Schema Conversion:** a versão **gerenciada** do SCT, dentro do console do DMS, sem instalar nada. Inclui conversão **assistida por IA generativa** para o código que a regra automática não converte.
- **Fluxo típico** (Oracle → Aurora PostgreSQL):
  1. **SCT/DMS Schema Conversion** gera o assessment, converte o schema e aplica no destino;
  2. **DMS** faz o full load;
  3. **DMS CDC** mantém o destino atualizado;
  4. a aplicação é ajustada e testada contra o banco novo;
  5. **cutover** com o lag perto de zero; índices secundários e constraints são criados antes do CDC ou no fim do full load.
- **Babelfish for Aurora PostgreSQL:** o Aurora PostgreSQL passa a **entender T-SQL** e o protocolo do SQL Server (TDS). A aplicação SQL Server muda **pouco ou nada** de código. Ótimo para sair da licença do SQL Server com pouco esforço.

**Ferramentas nativas e caminhos sem o DMS:**

| Cenário | Caminho recomendado |
|---|---|
| **RDS MySQL/PostgreSQL → Aurora** | Criar uma **Aurora read replica** do RDS e **promover** (parada mínima) ou restaurar um **snapshot** |
| **MySQL on-premises grande → Aurora MySQL** | Backup físico com **Percona XtraBackup** → **S3** → restaurar o cluster Aurora a partir do S3, depois replicação por **binlog** (ou DMS CDC) até o cutover |
| **MySQL/PostgreSQL pequeno** | `mysqldump` / `pg_dump` e `pg_restore` (com parada) |
| **SQL Server → RDS SQL Server** | Backup nativo **`.bak`** no S3 → restore nativo no RDS |
| **Oracle → RDS Oracle** | **Data Pump** com integração com o S3 (ou DMS para CDC) |
| **Banco com requisito de acesso ao SO** | **RDS Custom** (Oracle, SQL Server) ou EC2 |
| **MongoDB → DocumentDB** | DMS (full load + CDC) ou `mongodump`/`mongorestore` |
| **Dezenas de TB com pouca banda** | Carga inicial **offline** (dispositivo físico) para o S3 + **DMS** a partir do S3 e **CDC** pela rede |

[↑ Índice](#índice)

### Dicas para a prova

- "Migrar o banco com **downtime mínimo**" → **DMS full load + CDC**, cutover quando o lag zerar.
- "Oracle/SQL Server → **Aurora PostgreSQL**" (heterogênea) → **SCT** ou **DMS Schema Conversion** para o schema + **DMS** para os dados.
- "Estimar o **esforço** de conversão do banco" → **assessment report** do SCT/DMS Schema Conversion.
- "Data warehouse **Teradata/Netezza/Oracle → Redshift**" → **SCT** com **data extraction agents** (+ DMS).
- "Sair do SQL Server **sem reescrever** o T-SQL da aplicação" → **Babelfish for Aurora PostgreSQL**.
- "RDS MySQL → Aurora MySQL com parada mínima" → **Aurora read replica** e promoção.
- "MySQL on-premises de vários TB → Aurora" → **Percona XtraBackup** + S3 (mais rápido que dump lógico).
- "Garantir que os dados migrados **estão iguais**" → **validação** do DMS.
- "Replicar mudanças do banco **continuamente** para o **S3**/**Kinesis**/**Kafka**" → **DMS CDC** (ex: alimentar um data lake).
- "DMS não migrou índices nem procedures" → é esperado: o schema completo vem do **SCT**.
- "CDC não captura mudanças do Oracle/MySQL" → habilitar **supplemental logging** / **binlog ROW** e retenção dos logs.
- "Não sobrecarregar a origem nem depender de uma instância" → **DMS Serverless**, e **Multi-AZ** na replication instance para alta disponibilidade.

[↑ Índice](#índice)

## Migração de dados em volume

### Contexto: quando a rede não dá conta

Para arquivos e objetos (NAS, file servers, arquivos de mídia, backups, data lakes), a pergunta central é: **a rede consegue levar tudo no prazo?**

A conta é simples. Um link de **1 Gbps** usado a 100% transfere cerca de **10 TB por dia** na teoria. Na prática, com uso de 70% a 80% e o link compartilhado com a produção, algo como **7 a 8 TB por dia**:

| Volume | 100 Mbps | 1 Gbps | 10 Gbps |
|---|---|---|---|
| 10 TB | ~10 dias | ~1 dia | ~2,5 horas |
| 100 TB | ~100 dias | ~10 dias | ~1 dia |
| 1 PB | anos | ~100 dias | ~10 dias |

(Valores aproximados com o link inteiro; para estimar, `TB × 8.000 ÷ Gbps = segundos`.)

Se o prazo cabe, a transferência é **online**. Se não cabe, ou se o link não pode ser usado inteiro, a resposta é **offline** (levar os dados fisicamente) ou **aumentar o link** (Direct Connect de maior capacidade, que leva semanas para ser provisionado).

[↑ Índice](#índice)

### Online × offline

Os detalhes de cada serviço estão em [storage.md](storage.md#aws-datasync). Resumo para a migração:

| Opção | Tipo | Quando usar |
|---|---|---|
| **AWS DataSync** | Online | Copiar NFS, SMB, HDFS, outros clouds e objetos para **S3, EFS e FSx**, com **agente**, verificação de integridade, preservação de metadados e **agendamento incremental** até o cutover. Ver [AWS DataSync](storage.md#aws-datasync) |
| **AWS Transfer Family** | Online | Parceiros e sistemas que enviam arquivos por **SFTP/FTPS/FTP/AS2**, sem mudar o processo. Ver [AWS Transfer Family](storage.md#aws-transfer-family) |
| **S3 Transfer Acceleration** / multipart upload | Online | Uploads diretos para o S3 de locais distantes ou arquivos grandes |
| **AWS Storage Gateway** | Híbrido | Manter acesso on-premises com **cache local** enquanto os dados vão para o S3 (migração gradual, backups em fita virtual) |
| **Direct Connect** | Rede | Banda dedicada e previsível para migrações **longas** e para o ambiente híbrido que fica depois. Ver [AWS Direct Connect](vpc.md#aws-direct-connect) |
| **AWS Snowball Edge** | Offline | A AWS envia um **dispositivo** (dezenas a centenas de TB), o cliente copia os dados localmente e devolve; a AWS carrega no **S3**. Vários dispositivos em paralelo para PB |
| **AWS Data Transfer Terminal** | Offline | O cliente leva os **próprios discos** a uma instalação física da AWS e faz upload em conexão de altíssima velocidade, em **horas** |

**Padrões combinados:**

- **Carga inicial offline + incremental online:** Snowball (ou Data Transfer Terminal) leva o grosso; o **DataSync** sincroniza as mudanças até o cutover.
- **Bancos enormes:** carga inicial offline para o S3 + **DMS** (carga a partir do S3 e **CDC** pela rede).
- **Migração longa com Direct Connect:** DataSync com **VPC endpoint** (PrivateLink) sobre DX, com **limite de banda** em horário comercial.

> **Obs:** o **AWS Snowball Edge não está mais disponível para novos clientes**: a AWS não oferece mais dispositivos da família Snow para novos pedidos (o **Snowcone** e o **Snowmobile** já tinham sido descontinuados). As alternativas indicadas são o **DataSync** (online), o **Data Transfer Terminal** (físico) e soluções de parceiros. Na prova, "**pouca banda, dezenas a centenas de TB, prazo curto**" ainda aparece com **Snowball** como resposta.

[↑ Índice](#índice)

### Dicas para a prova

- "Calcular se a rede basta" → `TB × 8.000 ÷ Gbps` segundos. Se passa do prazo → **offline**.
- "Migrar NAS/file server para S3, EFS ou FSx **online**, com integridade e agendamento" → **DataSync**.
- "**Dezenas/centenas de TB**, link lento, prazo de semanas" → **Snowball Edge** (clássico) ou **Data Transfer Terminal**.
- "Dados **já estão em discos**, precisam subir em **horas**" → **Data Transfer Terminal**.
- "Carga inicial grande + mudanças até o cutover" → **offline + DataSync incremental**.
- "Manter o acesso on-premises durante e depois da migração" → **Storage Gateway**.
- "Migração **não pode usar a internet**" → **Direct Connect** (ou VPN) + **VPC endpoints**.
- "A migração não pode **saturar o link** em horário comercial" → **limite de banda** e agendamento no DataSync (ou **limite de banda** nas replication settings do MGN).

[↑ Índice](#índice)

## Replatform e refactor

### Contexto: migrar e modernizar

Rehost leva a aplicação para a AWS, mas ela continua com os mesmos problemas: servidor para cuidar, patch de sistema operacional, escala manual, banco sem alta disponibilidade. **Modernizar** é mudar a aplicação para aproveitar os serviços gerenciados:

- **Replatform:** troca **partes da plataforma** (banco, runtime, servidor de aplicação) por serviços gerenciados, **sem mudar a arquitetura** nem o código principal.
- **Refactor:** muda a **arquitetura** (monolito → microsserviços, síncrono → eventos, servidores → serverless). Tem o maior benefício e o maior risco.

O risco do refactor é a **reescrita "big bang"**: parar tudo para reescrever o sistema inteiro, que leva anos, atrasa e às vezes nunca termina. A prova favorece abordagens **incrementais**, que entregam valor aos poucos e permitem voltar atrás.

[↑ Índice](#índice)

### Replatform para serviços gerenciados

| De | Para | Ganho |
|---|---|---|
| Banco em VM/EC2 | **RDS** ou **Aurora** (Multi-AZ, backups, patches automáticos) | Operação e alta disponibilidade gerenciadas |
| Oracle/SQL Server | **Aurora PostgreSQL/MySQL** (com SCT/DMS ou Babelfish) | Fim da licença comercial |
| App web em servidor (Java, .NET, Node, PHP) | **Elastic Beanstalk** | Deploy, Auto Scaling e balanceamento gerenciados, sem mudar o código |
| App web em container ou código-fonte | **App Runner** ou **ECS com Fargate** | Sem servidores para gerenciar |
| App Java/.NET em VM | **Container** com **App2Container** → ECS/EKS | Empacotamento padronizado, densidade, CI/CD |
| Fila própria (ActiveMQ, RabbitMQ) | **Amazon MQ** (mesmo protocolo) | Broker gerenciado sem mudar o código. Ver [Amazon MQ](service-communication.md#amazon-mq) |
| Kafka próprio | **Amazon MSK** | Cluster gerenciado, mesma API |
| File server Windows / NAS | **FSx for Windows** / **FSx for NetApp ONTAP** / **EFS** | Storage gerenciado com o mesmo protocolo |
| Cron em servidor | **EventBridge Scheduler** + Lambda/ECS | Sem servidor ocioso |
| Windows Server com licença | **Linux** (.NET moderno) | Fim da licença do Windows |

- **App2Container (A2C):** ferramenta de linha de comando que analisa aplicações **Java e .NET** rodando em servidores, gera a **imagem de container**, a task definition (ECS) ou os manifests (EKS) e o pipeline de CI/CD.
- **Elastic Beanstalk vs. App Runner vs. ECS:** Beanstalk para apps tradicionais com pouco trabalho; App Runner para web/API em container com o mínimo de configuração; ECS/Fargate para mais controle (rede, sidecars, vários serviços).

[↑ Índice](#índice)

### Refactor incremental: strangler fig

O **strangler fig** (figueira estranguladora, uma planta que cresce em volta de uma árvore até substituí-la) é o padrão para modernizar um monolito **aos poucos**:

1. Coloca-se uma **fachada** na frente do monolito: um **API Gateway**, um **ALB** com regras por caminho, ou o CloudFront. No início, **100%** das rotas vão para o monolito.
2. Uma funcionalidade (ex: `/pedidos`) é reescrita como **microsserviço** (Lambda, ECS).
3. A fachada passa a enviar **só essa rota** para o serviço novo. Os clientes não percebem.
4. Repete-se, funcionalidade por funcionalidade, até o monolito não receber mais tráfego e ser **desligado**.

**Vantagens:** entrega contínua, risco pequeno por etapa e **rollback simples**: basta voltar a rota para o monolito. É possível usar **canary** (enviar 10% do tráfego da rota para o serviço novo) com pesos no ALB ou no API Gateway.

![Diagrama Strangler fig - Fachada roteando por caminho entre o monolito e os novos microsserviços](./img/migration/migration-03.png)

**Padrões que acompanham o strangler fig:**

- **Anti-corruption layer (ACL):** uma camada que **traduz** o modelo de dados e as chamadas do legado para o modelo do serviço novo (e vice-versa). Impede que os conceitos e as limitações do sistema antigo "contaminem" o novo.
- **Decomposição por capacidade de negócio / domínio:** cada microsserviço corresponde a um **domínio** (pedidos, catálogo, pagamentos), com **seu próprio banco** (*database per service*).
- **Dados durante a transição:** o serviço novo e o monolito precisam de dados consistentes. Opções:
  - **CDC** do banco do monolito (DMS, Debezium) publicando mudanças em **Kinesis/MSK/EventBridge** para o serviço novo;
  - **eventos de domínio** publicados pelo serviço novo e consumidos pelo legado;
  - **sincronização** temporária, até o legado deixar de escrever naquele dado.
- **Integração assíncrona:** filas (**SQS**), tópicos (**SNS**) e barramento de eventos (**EventBridge**) desacoplam o legado dos serviços novos. Ver [Padrões de integração](service-communication.md#padrões-de-integração).
- **Leave and layer:** em vez de extrair código do monolito, deixa-o como está e adiciona **funcionalidades novas** como serviços que **reagem a eventos** dele.
- **Branch by abstraction:** dentro do código, cria-se uma abstração com duas implementações (antiga e nova), alternadas por **feature flag** (ex: **AppConfig**).

> **Obs:** o **AWS Migration Hub Refactor Spaces**, que montava automaticamente a infraestrutura do strangler fig (API Gateway, NLB, Transit Gateway, roteamento entre contas), **não aceita novos clientes desde novembro de 2025**. O padrão continua o mesmo, montado com **API Gateway/ALB** e IaC. Em questões antigas, "Refactor Spaces" é a resposta para "infraestrutura de strangler fig multi-conta".

[↑ Índice](#índice)

### Dicas para a prova

- "Reduzir a operação do banco sem mudar a aplicação" → **replatform** para **RDS/Aurora**.
- "Aplicação Java/.NET em servidor → containers com o **menor esforço**" → **App2Container** → ECS/EKS (Fargate).
- "Aplicação web tradicional, deploy e escala gerenciados **sem mudar o código**" → **Elastic Beanstalk**.
- "Broker **ActiveMQ/RabbitMQ** on-premises → AWS sem mudar o código" → **Amazon MQ**. Se puder reescrever, **SQS/SNS**.
- "Modernizar o monolito **gradualmente**, **sem big bang** e com **rollback** fácil" → **strangler fig** com **API Gateway/ALB** roteando por caminho.
- "O serviço novo não deve herdar o modelo de dados do legado" → **anti-corruption layer**.
- "Manter os dados do serviço novo sincronizados com o banco do monolito" → **CDC** (DMS) → eventos (Kinesis/MSK/EventBridge).
- "Adicionar funcionalidades novas **sem mexer** no legado" → **leave and layer** com eventos.

[↑ Índice](#índice)

## AWS Transform e modernização de legado

### Contexto: o legado que ninguém quer tocar

Muitas empresas têm sistemas **críticos** escritos há décadas:

- **mainframe** com **COBOL**, JCL, CICS e Db2, com milhões de linhas e poucos especialistas restantes;
- aplicações **.NET Framework** presas ao **Windows** (licença) e sem evolução;
- milhares de VMs **VMware** com o custo de licença subindo;
- código **Java** em versões antigas, com bibliotecas sem suporte.

Modernizar isso à mão é **lento, caro e arriscado**: as **regras de negócio** estão escondidas no código, a documentação não existe e qualquer erro afeta o núcleo do negócio. É aí que entra a automação com **IA generativa**.

[↑ Índice](#índice)

### O que é o AWS Transform

O **AWS Transform** (lançado em 2025) é o serviço de migração e modernização com **agentes de IA**. Os agentes executam o trabalho repetitivo (analisar código, mapear dependências, converter, gerar planos e código) em um **workspace colaborativo**, e as pessoas **revisam e aprovam** cada etapa (*human in the loop*).

![Diagrama AWS Transform - Agentes para migrações, Windows/.NET, mainframe e código](./img/aws-transform/aws-transform-01.png)

| Capacidade | O que faz |
|---|---|
| **Migrações (VMware e outras)** | Descoberta (discovery tool ou dados de terceiros), **mapa de dependências**, **plano de ondas**, geração da **rede da VPC** (hub-and-spoke ou isolada) e da landing zone, **rehost** com o **Transform MGN** ou **containerização** |
| **Windows / .NET** | **.NET Framework → .NET multiplataforma**, que roda em **Linux** (fim da licença do Windows) e em containers. **SQL Server → Aurora PostgreSQL** com conversão do schema, das stored procedures e do **código .NET** que acessa o banco |
| **Mainframe** | Analisa **COBOL, JCL, CICS, Db2, VSAM**, extrai as **regras de negócio** e gera documentação, decompõe em domínios, planeja ondas e **refatora** para **Java** (com agente de build gerando a aplicação a partir dos requisitos) |
| **Custom / código** | Transformações em escala definidas em linguagem natural: **upgrades de Java**, SDKs e frameworks, **x86 → Graviton**, documentação de código (CLI, com execução em AWS Batch/Fargate) |

**Mainframe: caminhos de modernização:**

- **Refactor automatizado** (COBOL → **Java**, rodando em ECS, EKS ou EC2 com banco relacional como **Aurora**): o caminho do AWS Transform.
- **Replatform**: manter o COBOL e rodar em um **runtime compatível** na AWS (soluções de parceiros, como Rocket Software/Micro Focus), com mudança mínima no código.
- **Reimagine:** usar a documentação e as regras extraídas para **redesenhar** a aplicação como microsserviços.
- **Integração durante a transição:** o mainframe e os serviços novos convivem por meses ou anos. O padrão é **desacoplar** com mensageria: **Amazon MQ** (protocolos padrão como JMS, AMQP, MQTT), filas IBM MQ via bridge, **CDC** do Db2 com DMS para alimentar serviços e data lakes, e **transferência de arquivos** (Transfer Family) para processos em lote.

> **Obs:** o **AWS Mainframe Modernization**, o serviço com runtimes de refactor (o antigo Blu Age, hoje **AWS Transform for mainframe Runtime**) e de replatform (Rocket Software), **fechou para novos clientes**: a experiência gerenciada primeiro e a self-managed em **30 de junho de 2026**. O caminho atual é o **AWS Transform for mainframe**. Em questões, "AWS Mainframe Modernization" ainda aparece como resposta para "modernizar aplicações COBOL".

[↑ Índice](#índice)

### Dicas para a prova

- "Migrar **milhares de VMs VMware** com descoberta, ondas e rede automatizadas" → **AWS Transform** (agente de migração + Transform MGN).
- "Manter o VMware e as ferramentas atuais, mudando só o lugar" → **Amazon EVS** (relocate).
- "Aplicação **.NET Framework** → **Linux** para eliminar a licença do Windows" → **AWS Transform for .NET**.
- "SQL Server + aplicação .NET → **Aurora PostgreSQL**, convertendo também o código" → **AWS Transform** (Windows full-stack), ou SCT/DMS + Babelfish.
- "Modernizar **COBOL** do mainframe, extrair **regras de negócio**, converter para Java" → **AWS Transform for mainframe** (clássico: AWS Mainframe Modernization).
- "Mainframe e serviços novos precisam **conversar** durante a transição" → mensageria (**Amazon MQ**, filas), **CDC** com DMS, eventos.
- "Upgrade de **Java** em centenas de repositórios" → **AWS Transform** (transformações custom).
- Respostas com **Migration Hub**, **ADS** e **Refactor Spaces** são as **clássicas**; para novos projetos, o substituto é o **AWS Transform**.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Por necessidade

| Necessidade | Serviço |
|---|---|
| Escolher a estratégia de cada aplicação | [Os 7 Rs](#os-7-rs) |
| Business case e TCO | [Migration Evaluator](#descoberta-e-mapa-de-dependências) |
| Inventário, uso e dependências dos servidores | [ADS / AWS Transform](#descoberta-e-mapa-de-dependências) |
| Agrupar aplicações e preparar o ambiente | [Ondas e landing zone](#avaliação-do-portfólio-e-ondas-de-migração) |
| Rehost de servidores com parada mínima | [AWS Transform MGN](#como-funciona-a-replicação) |
| Importar uma imagem de VM como AMI | [VM Import/Export](#testes-e-cutover) |
| Migrar dados de bancos com a origem em produção | [AWS DMS](#aws-dms-full-load-e-cdc) |
| Converter schema e código entre motores | [SCT / DMS Schema Conversion](#aws-sct-e-migrações-heterogêneas) |
| Arquivos e objetos pela rede | [DataSync](#online--offline) |
| Muitos TB sem banda suficiente | [Snowball Edge / Data Transfer Terminal](#online--offline) |
| Banco e runtime gerenciados sem mudar o código | [Replatform](#replatform-para-serviços-gerenciados) |
| Monolito → microsserviços aos poucos | [Strangler fig](#refactor-incremental-strangler-fig) |
| VMware, .NET, mainframe e código legado em escala | [AWS Transform](#o-que-é-o-aws-transform) |

[↑ Índice](#índice)

### Por cenário

| Pergunta do cenário | Solução |
|---|---|
| Data center fecha em meses, centenas de servidores | [Rehost com MGN](#rehost-com-o-aws-transform-mgn) |
| Aplicação sem uso / será substituída | [Retire / retain](#os-7-rs) |
| Muitas VMs VMware, manter ferramentas VMware | [Relocate para EVS](#os-7-rs) |
| Descobrir VMware sem instalar nada / mapear dependências | [Agentless × agente](#descoberta-e-mapa-de-dependências) |
| Aplicações que conversam muito | [Mesma onda](#avaliação-do-portfólio-e-ondas-de-migração) |
| Testar na AWS sem parar a replicação | [Instância de teste](#testes-e-cutover) |
| Replicação parada, portas, sem internet | [Replicação do MGN](#como-funciona-a-replicação) |
| Banco com downtime mínimo | [DMS full load + CDC](#aws-dms-full-load-e-cdc) |
| Oracle/SQL Server → Aurora PostgreSQL | [SCT + DMS / Babelfish](#aws-sct-e-migrações-heterogêneas) |
| RDS MySQL → Aurora, MySQL grande → Aurora | [Ferramentas nativas](#aws-sct-e-migrações-heterogêneas) |
| A rede leva tudo no prazo? | [Cálculo de transferência](#contexto-quando-a-rede-não-dá-conta) |
| Carga inicial offline + mudanças até o cutover | [Padrões combinados](#online--offline) |
| ActiveMQ/RabbitMQ sem mudar o código | [Amazon MQ](#replatform-para-serviços-gerenciados) |
| Monolito gradual com rollback, ACL | [Strangler fig](#refactor-incremental-strangler-fig) |
| .NET Framework → Linux, COBOL → Java | [AWS Transform](#o-que-é-o-aws-transform) |
| Mainframe convivendo com serviços novos | [Integração com o legado](#o-que-é-o-aws-transform) |

[↑ Índice](#índice)
