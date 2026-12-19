---
titulo: Disaster Recovery
certificacao: AWS Certified Solutions Architect - Professional (SAP-C03)
servicos:
  - AWS Elastic Disaster Recovery
  - AWS Backup
  - Amazon Data Lifecycle Manager
  - AWS Resilience Hub
  - Amazon Application Recovery Controller
  - AWS Fault Injection Service
  - Amazon Route 53
  - AWS Global Accelerator
criado-em: 2026-12-01
atualizado-em: 2026-12-18
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c03, disaster-recovery, resilience, business-continuity, rto, rpo, backup, drs, resilience-hub, arc, region-switch, fis, chaos-engineering, ransomware, multi-region, pilot-light, warm-standby]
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
> **Por que cai na prova:** DR é um dos temas mais "de arquiteto" da SAP-C03: quase sempre o enunciado traz um **RTO**, um **RPO** e um **orçamento**, e a resposta certa é a estratégia **mais barata que ainda atende aos números**. A prova cobra:
>
> - traduzir RTO/RPO na **estratégia** e nos **serviços** certos (task 4.2);
> - desenhar **failover multi-Region** que funcione mesmo com a Region primária fora do ar (task 4.3);
> - garantir que os **backups sobrevivam** a exclusão acidental, conta comprometida e ransomware;
> - **provar** que a recuperação funciona: testes, auditoria, chaos engineering;
> - fazer tudo isso com **custo otimizado**, principalmente na retenção de backups (task 3.4.4).

## Índice

- **Fundamentos:** [Fundamentos de DR](#fundamentos-de-dr) · [Estratégias de DR](#estratégias-de-dr)
- **Serviços:** [AWS Elastic Disaster Recovery](#aws-elastic-disaster-recovery) · [AWS Backup](#aws-backup) · [Failover multi-Region](#failover-multi-region)
- **Proteção e testes:** [Proteção contra ransomware](#proteção-contra-ransomware) · [AWS Resilience Hub](#aws-resilience-hub) · [AWS Fault Injection Service](#aws-fault-injection-service)
- **Containers:** [DR com containers](#dr-com-containers)
- **Ver também:** [Amazon Route 53](compute-and-load-balancing.md#amazon-route-53) · [AWS Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator) · [Amazon Aurora](databases.md#amazon-aurora) · [Amazon DynamoDB](databases.md#amazon-dynamodb) · [Amazon S3](storage.md#amazon-simple-storage-service-s3) · [AWS Backup em storage.md](storage.md#aws-backup) · [CloudFormation StackSets](iac-and-cicd.md#cloudformation-stacksets) · [Migration](migration.md)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Fundamentos de DR

### Contexto: o que é um desastre

Um **desastre** é qualquer evento que impede a carga de trabalho de cumprir o seu objetivo de negócio por um tempo inaceitável. Não é só incêndio ou enchente no data center. Na nuvem, os desastres se dividem em três grandes grupos:

- **Desastres naturais e de infraestrutura:** queda de energia, enchente, terremoto, falha de rede. Na AWS, afetam normalmente **uma AZ** e, muito raramente, **uma Region inteira**.
- **Falhas técnicas:** um deploy defeituoso, um certificado expirado, uma dependência que caiu, uma quota estourada. São de longe os mais frequentes.
- **Ações humanas:** alguém apaga a tabela de produção, roda um script na conta errada, ou um atacante **criptografa os dados** (ransomware) e apaga os backups.

O ponto importante para a prova: **cada tipo de desastre exige uma proteção diferente**.

- Uma réplica síncrona em outra AZ protege contra a queda da AZ, mas **replica na hora** um `DELETE` errado ou dados corrompidos.
- Uma cópia em outra Region protege contra a perda da Region, mas não contra um atacante com acesso de administrador à conta, que apaga as duas cópias.
- Só **backups com histórico** (point-in-time), **imutáveis** e em **outra conta** protegem contra erro humano e ransomware.

**Disaster Recovery (DR)** é o conjunto de estratégias, serviços e procedimentos para **voltar a operar** depois de um desastre. Faz parte de algo maior, a **continuidade de negócio** (*business continuity*), que inclui também pessoas, processos e comunicação.

[↑ Índice](#índice)

### RTO e RPO

Toda conversa sobre DR começa por dois números, definidos **pelo negócio** (e não pela TI), normalmente a partir de uma análise de impacto (*business impact analysis*):

- **RPO** (*Recovery Point Objective*): quanto de **dados** o negócio aceita **perder**, medido em tempo. RPO de 1 hora significa que, depois do desastre, voltar com os dados de até 1 hora atrás é aceitável. Ele define a **frequência de backup ou o tipo de replicação**.
- **RTO** (*Recovery Time Objective*): quanto **tempo** o negócio aceita ficar **fora do ar**, do início do desastre até a aplicação voltar a atender. Ele define **quanta infraestrutura precisa estar pronta** de antemão.

![Diagrama Disaster Recovery - Linha do tempo de RPO e RTO](./img/disaster-recovery/disaster-recovery-01.png)

**Como ler os números:**

- **RPO baixo** (segundos) exige **replicação contínua** (assíncrona entre Regions, ou síncrona para RPO zero). RPO de horas aceita **backups periódicos**.
- **RTO baixo** (minutos) exige infraestrutura **já rodando** ou que sobe **automaticamente**, com failover automatizado. RTO de horas aceita **recriar** o ambiente a partir de IaC e backups.
- **Quanto menores os dois, maior o custo.** O papel do arquiteto é achar o ponto em que o custo do DR é menor que o custo da indisponibilidade.

> **Obs:** a **detecção** e a **decisão** de acionar o DR fazem parte do RTO. Um failover técnico de 2 minutos não adianta se o time demora 40 minutos para perceber o problema e aprovar a troca. Alarmes, runbooks e automação reduzem esse tempo.

[↑ Índice](#índice)

### Alta disponibilidade × DR

Os dois conceitos se complementam, mas protegem contra coisas diferentes:

| | Alta disponibilidade (HA) | Disaster Recovery (DR) |
|---|---|---|
| **Protege contra** | Falhas **frequentes e localizadas**: uma instância, um host, uma AZ | Eventos **raros e amplos**: uma Region, a conta, corrupção de dados, ransomware |
| **Escopo típico na AWS** | **Multi-AZ** dentro de uma Region | **Outra Region** e/ou **outra conta** |
| **Como funciona** | Redundância **ativa** e failover **automático** em segundos | Plano de recuperação: replicação, backups, failover (automático ou manual) |
| **Métrica principal** | Disponibilidade (ex: 99,99%) | RTO e RPO |
| **Exemplos** | ALB + ASG em 3 AZs, RDS Multi-AZ, DynamoDB | Aurora Global Database, cópia de backups cross-Region, Elastic Disaster Recovery |

- **HA não substitui backup.** RDS Multi-AZ replica de forma **síncrona**: um `DROP TABLE` acontece nas duas cópias ao mesmo tempo. A recuperação vem do **PITR** ou do snapshot.
- **Replicação também não substitui backup**, pelo mesmo motivo: replicação protege contra **perda de infraestrutura**; backups com histórico protegem contra **perda lógica** de dados.

> **Paralelo com o Lambda:** o Lambda já é **multi-AZ** por padrão: você ganha HA de graça. Mas ele é um serviço **regional**. Se a Region inteira tiver problemas, a função não "pula" sozinha para outra Region: você precisa ter a função implantada na segunda Region (via IaC), os dados replicados (ex: DynamoDB global tables) e um mecanismo para mover o tráfego (Route 53, ARC). Isso é DR.

[↑ Índice](#índice)

### Conceitos que aparecem nas questões

- **Control plane × data plane:**
  - o **control plane** é a parte do serviço que **cria, altera e apaga** recursos (APIs como `CreateInstance`, `ChangeResourceRecordSets`, `UpdateAutoScalingGroup`);
  - o **data plane** é a parte que **entrega o serviço** no dia a dia (a instância rodando, o DNS respondendo, o health check avaliando);
  - o data plane é projetado para ser **mais disponível** que o control plane. Por isso, um bom plano de DR **depende do data plane** durante o failover: por exemplo, health checks do Route 53 e routing controls do ARC (data plane), em vez de editar registros DNS pela API, cujo control plane fica em **us-east-1**.
- **Estabilidade estática** (*static stability*): o sistema continua funcionando durante uma falha **sem precisar fazer mudanças**. Exemplo: rodar com capacidade suficiente em 3 AZs para que a perda de uma não exija lançar instâncias novas, justamente no momento em que todo mundo tenta lançar instâncias.
- **Capacidade e quotas na Region de DR:** a Region de recuperação precisa das **mesmas service quotas** e de **capacidade disponível** para os tipos de instância. Para garantir capacidade, use **On-Demand Capacity Reservations** (ver [cost-optimization.md](cost-optimization.md)), com a troca entre custo e risco.
- **Dependências:** o DR vale o que vale a **dependência mais fraca**. Segredos (Secrets Manager), chaves KMS, imagens de container (ECR), AMIs, certificados, parâmetros, provedores de identidade: tudo precisa existir na Region de DR.
- **Failback:** voltar para a Region original depois do incidente. Precisa ser **planejado** tanto quanto o failover: os dados gravados na Region de DR precisam ser replicados de volta.
- **Infraestrutura como código:** é o que torna o DR **reproduzível**. Um ambiente criado à mão no console não é recriado em 30 minutos durante uma crise. Com CloudFormation/CDK/Terraform (e StackSets para várias Regions), a Region de DR é idêntica à principal.
- **Testes:** um plano de DR **não testado** é só uma hipótese. A prova valoriza **testes regulares** (restore testing, drills do DRS, Region switch, FIS).

[↑ Índice](#índice)

### Mapa dos serviços

| Pergunta | Serviço |
|---|---|
| Backups centralizados, com política, cópia entre Regions/contas e auditoria | **AWS Backup** |
| Só snapshots de EBS e AMIs, de forma simples e gratuita | **Amazon Data Lifecycle Manager** |
| DR de **servidores** (on-premises, outra nuvem ou EC2) com RPO de segundos | **AWS Elastic Disaster Recovery** |
| Banco relacional com DR entre Regions | **Aurora Global Database**, réplicas cross-Region do RDS |
| NoSQL ativo-ativo em várias Regions | **DynamoDB global tables** |
| Objetos replicados para outra Region ou conta | **S3 Replication** (CRR) |
| Mover o tráfego entre Regions | **Route 53** (health checks), **Global Accelerator** |
| Failover controlado, à prova de falso positivo, e prontidão da Region de DR | **Application Recovery Controller** (routing controls, readiness checks) |
| Orquestrar **todo o failover** entre Regions (banco, compute, DNS) | **ARC Region switch** |
| Tirar uma **AZ** com problema da rotação | **ARC zonal shift / zonal autoshift** |
| Backups imutáveis contra ransomware | **Backup Vault Lock**, **logically air-gapped vault**, **S3 Object Lock**, **EBS snapshot lock** |
| A aplicação atende ao RTO/RPO prometido? | **AWS Resilience Hub** |
| Injetar falhas para testar a resiliência | **AWS Fault Injection Service** |

[↑ Índice](#índice)

## Estratégias de DR

A AWS descreve quatro estratégias, em ordem crescente de custo e decrescente de RTO/RPO. A diferença entre elas é **quanto da Region de DR já está pronto** antes do desastre.

### Backup and restore

**Ideia:** nada roda na Region de DR. Só existem **cópias dos dados** (backups e snapshots) e a **definição da infraestrutura** (IaC). No desastre, tudo é recriado.

- **Dados:** backups copiados para outra Region (e, idealmente, outra conta): snapshots de EBS e RDS, AWS Backup com regra de cópia, S3 com replicação ou versionamento.
- **Infraestrutura:** templates CloudFormation/CDK/Terraform e **AMIs** já copiadas para a Region de DR.
- **Recuperação:** executar o IaC, **restaurar** os backups, apontar o DNS.
- **RPO:** o intervalo entre backups (horas, ou minutos com backups contínuos/PITR).
- **RTO:** **horas**: restaurar bancos grandes e subir toda a infraestrutura leva tempo.
- **Custo:** o **menor**: só armazenamento dos backups.

> **Obs:** backup and restore também é a estratégia que protege contra **corrupção e exclusão de dados**, mesmo quando outra estratégia é usada para a perda da Region. Toda arquitetura de DR deveria ter backups com histórico.

[↑ Índice](#índice)

### Pilot light

**Ideia:** como a chama piloto de um aquecedor: o **núcleo** fica aceso e o resto é ligado na hora do desastre. Os **dados** são replicados **continuamente**, mas os **servidores de aplicação** ficam **desligados** (ou nem existem).

- **Sempre ativo:** os dados: réplica cross-Region do RDS, Aurora Global Database, DynamoDB global tables, S3 CRR.
- **Pronto, mas desligado:** ASG com capacidade **zero**, instâncias paradas, AMIs, load balancers e IaC prontos.
- **Recuperação:** **promover** o banco, **ligar** e escalar a aplicação, mudar o tráfego.
- **RPO:** segundos a minutos (o lag da replicação).
- **RTO:** **dezenas de minutos**: a aplicação precisa subir e escalar.
- **Custo:** baixo: paga-se a réplica do banco e pouco mais.

> **Obs:** como os servidores **não estão rodando**, a Region de DR não consegue atender nenhuma requisição antes de "ligar" a aplicação. É essa a diferença para o warm standby.

[↑ Índice](#índice)

### Warm standby

**Ideia:** uma cópia **completa e funcional** do ambiente roda na Region de DR, mas em **escala reduzida** (ex: 2 instâncias em vez de 20, banco menor).

- **Sempre ativo:** dados replicados **e** a aplicação rodando, capaz de atender requisições na hora (com menos capacidade).
- **Recuperação:** mudar o tráfego e **escalar** (Auto Scaling, aumentar a instância do banco).
- **RPO:** segundos (o lag da replicação).
- **RTO:** **minutos**.
- **Custo:** médio: há uma cópia mínima rodando 24×7.
- **Bônus:** como a aplicação está sempre rodando, é possível **testar** a Region de DR continuamente (ex: com tráfego sintético ou uma pequena fração do tráfego real).

> **Obs:** a diferença para o pilot light cai muito na prova: no **pilot light** a aplicação está **desligada** e precisa ser **ligada**; no **warm standby** ela está **ligada** e só precisa **escalar**.

[↑ Índice](#índice)

### Multi-site active-active

**Ideia:** duas ou mais Regions rodam a aplicação em **escala completa** e **atendem tráfego ao mesmo tempo**. Se uma cai, as outras absorvem o tráfego.

- **Tráfego:** Route 53 (latency, weighted, geolocation) ou Global Accelerator, com health checks.
- **Dados:** precisam aceitar escrita em várias Regions, ou ter uma estratégia clara de escrita:
  - **DynamoDB global tables** (multi-active; MRSC para RPO zero);
  - **Aurora Global Database** com **write forwarding** (escritas encaminhadas à primária) ou particionamento das escritas por Region;
  - S3 com **replicação bidirecional** e **Multi-Region Access Points**.
- **RPO:** **perto de zero** (depende da replicação).
- **RTO:** **perto de zero**: não há "failover", só a retirada da Region doente.
- **Custo:** o **maior**: dobro (ou mais) da infraestrutura, além de mais complexidade (conflitos de escrita, consistência).

> **Obs:** existe uma variação chamada **hot standby** (ativo-passivo em escala completa): a Region de DR está em escala total, mas **não recebe tráfego** até o failover. O RTO é parecido com o do active-active, sem a complexidade de escrita em várias Regions.

[↑ Índice](#índice)

### Comparação: RTO, RPO e custo

| Estratégia | O que roda na Region de DR | RPO típico | RTO típico | Custo |
|---|---|---|---|---|
| **Backup and restore** | Nada (só backups e IaC) | Horas | Horas (até 24 h) | $ |
| **Pilot light** | Dados replicados; aplicação **desligada** | Segundos a minutos | Dezenas de minutos | $$ |
| **Warm standby** | Dados + aplicação **reduzida, ligada** | Segundos | Minutos | $$$ |
| **Multi-site active-active** | Tudo, em escala **completa**, com tráfego | Perto de zero | Perto de zero | $$$$ |

![Diagrama Disaster Recovery - As quatro estratégias e o que roda na Region de DR](./img/disaster-recovery/disaster-recovery-02.png)

**Como escolher na prova:**

1. Encontre o **RTO** e o **RPO** no enunciado.
2. Elimine as estratégias que **não atendem** aos números.
3. Entre as que atendem, escolha a **mais barata** (as perguntas costumam dizer "most cost-effective").

| Requisito do enunciado | Estratégia |
|---|---|
| RTO de 24 h, RPO de horas, menor custo | Backup and restore |
| RTO de ~1 h, RPO de minutos, custo baixo | Pilot light |
| RTO de minutos, RPO de segundos | Warm standby |
| "Zero downtime", usuários globais, RTO/RPO perto de zero | Multi-site active-active |

[↑ Índice](#índice)

### Dicas para a prova

- "Menor custo, RTO de **horas** aceitável" → **backup and restore** (backups copiados para outra Region + IaC).
- "Banco **replicado**, servidores de aplicação **desligados** até o desastre" → **pilot light**.
- "Ambiente **reduzido**, mas **funcional**, rodando na outra Region" → **warm standby**.
- "**Sem indisponibilidade**, tráfego em **duas Regions**" → **multi-site active-active**.
- "Proteger contra **exclusão acidental** ou **corrupção** de dados" → **backups com histórico** (PITR, AWS Backup), não replicação.
- "Garantir que haverá **instâncias disponíveis** na Region de DR" → **On-Demand Capacity Reservations** (com custo) e **quotas** iguais às da produção.
- "O failover não pode depender da Region que falhou" → operações de **data plane** (health checks, routing controls do ARC, Region switch executado a partir da Region de destino).
- "Recriar a infraestrutura igual na Region de DR" → **IaC** (CloudFormation/StackSets, CDK, Terraform) e **AMIs copiadas**.

[↑ Índice](#índice)

## AWS Elastic Disaster Recovery

### Contexto: DR de servidores sem segundo data center

Uma empresa com centenas de servidores on-premises (Windows e Linux, aplicações legadas, bancos instalados no servidor) tradicionalmente faz DR com um **segundo data center**: hardware duplicado, parado, esperando o desastre, com custo alto e testes raros.

O **AWS Elastic Disaster Recovery** (**AWS DRS**, sucessor do CloudEndure Disaster Recovery) troca esse segundo data center pela AWS: os servidores são **replicados continuamente** para uma área de baixo custo na AWS e só viram instâncias EC2 completas **quando são necessários** (desastre ou teste).

- **Fontes:** servidores **físicos**, **VMware**, **Hyper-V**, **outras nuvens** (Azure, Google Cloud) e também **instâncias EC2** (DR entre Regions ou AZs).
- **Destino:** uma Region da AWS.
- **Granularidade:** **servidor inteiro** (sistema operacional, aplicações, bancos instalados, configurações), em nível de **bloco**, independente da aplicação.

[↑ Índice](#índice)

### Como funciona

1. **Agente:** o **AWS Replication Agent** é instalado em cada servidor de origem. Ele lê os discos e envia as alterações **continuamente**, em nível de bloco, criptografadas em trânsito.
2. **Staging area:** uma subnet na conta de destino onde ficam:
   - **replication servers**: instâncias EC2 **pequenas** que recebem os dados;
   - **volumes EBS de baixo custo** com a cópia dos discos;
   - **snapshots** periódicos que formam os **pontos no tempo** (*point-in-time*) para recuperação.
   O custo fica baixo porque **não há uma instância EC2 do tamanho de produção** rodando para cada servidor.
3. **Rede de replicação:** pela internet ou por **Direct Connect / VPN** (com IP privado).
4. **Launch settings:** para cada servidor, define-se como será a instância de recuperação (tipo de instância, subnet, security groups, IP), com **launch templates** do EC2. O **right-sizing** pode ser automático.
5. **Recovery:** no desastre, o DRS lança as **recovery instances** a partir do ponto mais recente (ou de um ponto anterior, útil contra **ransomware**), convertendo os discos para rodar nativamente no EC2. Leva **minutos**.
6. **Drills:** testes de recuperação **sem interromper** a replicação nem a produção. As instâncias de teste podem ser descartadas depois.
7. **Failback:** depois do incidente, o DRS **replica de volta**:
   - para **on-premises**, usando o **Failback Client** no servidor de destino;
   - para a **Region original**, no caso de EC2, com **replicação reversa**.

**Números para guardar:**

- **RPO:** **segundos** (replicação contínua).
- **RTO:** **minutos**.
- **Pontos no tempo:** retenção configurável (o padrão é **7 dias**).
- **Cobrança:** por **servidor de origem** replicado por hora, mais os recursos da staging area e, durante drills ou recuperação, as instâncias lançadas.

![Diagrama Elastic Disaster Recovery - Replicação, staging area, recovery e failback](./img/aws-elastic-disaster-recovery/aws-elastic-disaster-recovery-01.png)

> **Obs:** o DRS e o **AWS Transform MGN** (Application Migration Service) usam a **mesma tecnologia** de replicação. A diferença é o objetivo: o MGN faz uma **migração** com cutover e encerra a origem; o DRS mantém a replicação **para sempre**, esperando um desastre. Ver [Rehost com o AWS Transform MGN](migration.md#rehost-com-o-aws-transform-mgn).

[↑ Índice](#índice)

### Dicas para a prova

- "DR de **centenas de servidores on-premises** para a AWS, RPO de **segundos** e RTO de **minutos**, com **baixo custo**" → **AWS Elastic Disaster Recovery**.
- "Eliminar o **segundo data center** de DR" → **DRS**.
- "DR de **instâncias EC2** para outra Region com replicação contínua" → **DRS** (alternativa a snapshots periódicos com AWS Backup, que dão RPO de horas).
- "**Testar o DR** sem afetar a produção" → **drills** do DRS.
- "Recuperar a partir de um momento **anterior ao ataque**" → **point-in-time** do DRS.
- "**Migrar** de vez os servidores" → **MGN**, não DRS.
- "DR de banco **gerenciado** (RDS, Aurora, DynamoDB)" → recursos do próprio banco (réplicas, global database/tables) e AWS Backup, não DRS: o DRS replica **servidores**.

[↑ Índice](#índice)

## AWS Backup

### Contexto: backup centralizado

Os componentes do AWS Backup (backup plan, resource assignment, vault, recovery point) e as políticas de organização estão em [AWS Backup em storage.md](storage.md#aws-backup). Aqui fica o **olhar de DR**: como usar o AWS Backup para cumprir um **RPO** e um **RTO**, sobreviver à perda de uma Region ou conta e manter o custo da retenção sob controle.

Na prática, o AWS Backup é a base da estratégia **backup and restore** e a "rede de segurança" de todas as outras estratégias contra exclusão e corrupção de dados.

[↑ Índice](#índice)

### Backup plans, vaults e cópias

- **Frequência = RPO:** um plano diário dá RPO de até 24 h; um plano a cada hora, RPO de 1 h. Para RPO de **minutos**, use **continuous backup**:
  - disponível para **RDS**, **Aurora**, **S3** e SAP HANA em EC2;
  - permite **PITR** (restaurar para qualquer momento) por até **35 dias**;
  - pode ser combinado com snapshots periódicos para retenção longa.
- **Regras de cópia (copy actions):** cada regra do plano pode copiar o recovery point para:
  - um vault em **outra Region** (proteção contra perda da Region);
  - um vault em **outra conta** da organização (proteção contra conta comprometida);
  - ou os dois.
- **Criptografia e KMS:**
  - os recovery points ficam criptografados com a chave do **vault**;
  - para copiar entre contas, a chave precisa permitir o uso pela conta de destino, e alguns recursos (ex: RDS, EBS) exigem **chave gerenciada pelo cliente** (a chave padrão da AWS não pode ser compartilhada);
  - chaves KMS são **regionais**: a cópia é recriptografada com uma chave da Region de destino. Ver [Multi-Region Keys](security.md#multi-region-keys).
- **Restauração = RTO:** restaurar **sempre cria um recurso novo** (novo volume, nova instância de banco, nova tabela). O tempo depende do tamanho dos dados e do tipo de recurso. Para medir e comprovar o RTO, use **restore testing** (testes de restauração agendados, com o tempo de cada um registrado).
- **Recursos com suporte:** EC2, EBS, RDS, Aurora, DynamoDB, EFS, FSx, S3, DocumentDB, Neptune, Redshift, Storage Gateway, VMware, SAP HANA em EC2, **EKS** (estado do cluster e volumes persistentes) e outros.

[↑ Índice](#índice)

### Backup policies na organização e cópia cross-account

O desenho de referência para uma organização:

1. Uma conta dedicada de **backup** (ou de recuperação), em uma **OU separada**, com acesso extremamente restrito.
2. **Admin delegado** do AWS Backup nessa conta (ou na de segurança), sem usar a conta de gerenciamento.
3. **Backup policies** do Organizations anexadas às OUs de produção: todas as contas recebem o mesmo plano, que os administradores locais **não conseguem alterar**.
4. Recursos protegidos por **tags** (ex: `backup=critico`): recurso novo com a tag entra no plano automaticamente.
5. **Regra de cópia** para o vault da conta de backup, em **outra Region**.
6. **Vault Lock** em modo **compliance** no vault de destino (ou um **logically air-gapped vault**).
7. **SCPs** impedindo que qualquer pessoa desabilite o AWS Backup ou apague recovery points nas contas de produção.
8. **Backup Audit Manager** gerando relatórios de conformidade (ex: "todo recurso crítico tem cópia em outra Region").

![Diagrama AWS Backup - políticas da organização, cópia cross-account e vault lock](./img/aws-backup/aws-backup-01.png)

[↑ Índice](#índice)

### Retenção com custo otimizado

Retenção longa de backups (anos, por compliance) pode custar mais que a própria produção. As alavancas:

- **Cold storage do AWS Backup:** o plano pode **mover** os recovery points para o armazenamento frio depois de um tempo (ex: 30 dias), com custo bem menor.
  - Disponível para os recursos que suportam (ex: **EFS**, **DynamoDB** com recursos avançados, **EBS**, Timestream, VMware).
  - O recovery point precisa ficar **no mínimo 90 dias** em cold storage: a retenção total deve ser de pelo menos *(dias até a transição + 90)*.
  - A restauração é **mais lenta**.
- **Amazon Data Lifecycle Manager (DLM):**
  - automatiza snapshots de **EBS** e **AMIs baseadas em EBS** por tags, com retenção, **cópia entre Regions** e **compartilhamento entre contas**;
  - é **gratuito** (paga-se só os snapshots);
  - pode mover snapshots para o **EBS Snapshots Archive** (até ~75% mais barato, mínimo de **90 dias**, restauração de **24 a 72 horas**);
  - é a resposta quando o requisito é **só EBS** e simples. Para vários serviços, política central, Vault Lock e auditoria, a resposta é o **AWS Backup**.
- **S3:** **lifecycle** para **Glacier Flexible Retrieval** ou **Deep Archive** em dados de backup raramente lidos.
- **Retenção certa por camada:** backups diários com retenção curta (ex: 35 dias), mensais com retenção longa (ex: 7 anos em cold storage). Um backup plan aceita **várias regras** com frequências e retenções diferentes.
- **Snapshots incrementais:** EBS e RDS já são incrementais, mas cada **cópia entre Regions** cria uma cadeia nova no destino. Copiar só o que o DR exige (ex: só os backups diários, não os de hora em hora).

[↑ Índice](#índice)

### Dicas para a prova

- "RPO de **minutos** para RDS/Aurora/S3 com backup centralizado" → **continuous backup** (PITR) do AWS Backup.
- "Backups em **outra Region** e **outra conta** automaticamente" → **regras de cópia** do backup plan.
- "Política de backup **obrigatória** em todas as contas" → **backup policies** do Organizations + admin delegado.
- "Copiar snapshot criptografado do RDS para outra conta" → **chave KMS gerenciada pelo cliente** compartilhada com a conta de destino.
- "Reter backups por **7 anos** com o menor custo" → regra mensal com **cold storage** (respeitando os 90 dias mínimos) ou lifecycle para **Glacier Deep Archive**.
- "Só snapshots de **EBS**, gratuito e simples" → **Data Lifecycle Manager** (+ EBS Snapshots Archive para retenção longa).
- "**Comprovar** que os backups restauram dentro do RTO" → **restore testing**.
- "Backup de clusters **EKS**" → **AWS Backup** (estado do cluster + volumes persistentes).

[↑ Índice](#índice)

## Failover multi-Region

### Contexto: trocar de Region sem depender da Region que falhou

Ter os dados e a aplicação em uma segunda Region é só metade do DR. A outra metade é **mover os usuários** para lá, de forma rápida e confiável, e isso tem armadilhas:

- se o mecanismo de failover **roda na Region que falhou** (uma Lambda que altera o DNS, um script em uma instância), ele falha junto;
- se depende de **APIs de control plane** (criar recursos, alterar registros DNS), pode não funcionar justamente durante um evento grande;
- um **failover automático** baseado em health check pode disparar por um **falso positivo** e causar o incidente que deveria evitar;
- um **failover manual** sem automação vira uma lista de 40 passos executados sob pressão.

As soluções da AWS seguem os mesmos princípios: **health checks distribuídos**, operações de **data plane**, **automação testada** e a decisão de failover **sob controle** do operador quando o risco de falso positivo é alto.

[↑ Índice](#índice)

### Route 53 health checks e Global Accelerator

Os detalhes estão em [Health checks e failover](compute-and-load-balancing.md#health-checks-e-failover) e em [AWS Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator). O resumo para DR:

**Route 53:**

- **Failover routing:** registro **primário** e **secundário**, cada um com health check. Se o primário fica não saudável, o Route 53 responde com o secundário. É a base do **ativo-passivo** (pilot light, warm standby).
- **Latency / weighted / geolocation** com health checks: a base do **ativo-ativo**.
- **Health check calculado** (vários checks combinados) e **baseado em alarme do CloudWatch** (para recursos privados ou métricas de negócio).
- As consultas DNS e a avaliação dos health checks são **data plane**: continuam funcionando durante um evento regional. **Editar registros** pela API é **control plane** (us-east-1) e deve ser evitado no failover.
- **TTL:** o tempo de failover inclui o TTL dos registros, porque clientes e resolvers guardam a resposta antiga em cache. TTLs baixos (ex: 60 s) aceleram a troca. Registros **alias** para recursos da AWS usam o TTL do próprio serviço.

**Global Accelerator:**

- dois **IPs anycast estáticos** que entram pela rede da AWS no edge mais próximo do usuário;
- health checks nos endpoints de cada Region e **failover em segundos**, **sem depender de TTL** de DNS;
- **traffic dials** (percentual de tráfego por Region) e **endpoint weights**: úteis para failover gradual, testes e blue/green entre Regions;
- é a resposta quando o enunciado pede **failover mais rápido que o DNS**, **IPs fixos** (clientes com allowlist de firewall) ou tráfego **não HTTP** (TCP/UDP).

[↑ Índice](#índice)

### Amazon Application Recovery Controller

O **Amazon Application Recovery Controller** (**ARC**, antes chamado Route 53 ARC) reúne os recursos para **controlar** o failover, entre AZs e entre Regions. A introdução está em [Route 53 Application Recovery Controller (ARC)](compute-and-load-balancing.md#route-53-application-recovery-controller-arc).

**Routing controls:**

- "interruptores" **on/off** associados a health checks do Route 53. Mudar o estado de um routing control muda as respostas DNS (o registro da Region desligada passa a ser considerado não saudável);
- ficam em um **cluster** com endpoints em **5 Regions**: a mudança de estado é uma operação de **data plane**, altamente disponível, que funciona mesmo com uma Region fora do ar;
- **safety rules** evitam erros, como **desligar todas as Regions** ao mesmo tempo (*assertion rules*) ou exigir que um interruptor "mestre" esteja ligado antes de mudar os outros (*gating rules*);
- são a resposta para **failover manual, rápido e confiável**, em que o **humano decide** (evitando falso positivo) e a execução é simples e segura.

**Readiness checks:**

- verificam **continuamente** se a Region de DR está **pronta**: mesmas **quotas**, mesma **capacidade** (tamanho do ASG, capacidade do DynamoDB), mesmas **configurações** (versões, tipos de instância) que a Region principal;
- detectam o **drift** que surge com o tempo (alguém aumentou o ASG em produção e esqueceu o DR).

**Zonal shift e zonal autoshift:**

- **zonal shift**: tira **uma AZ** com problemas da rotação (ALB, NLB, Auto Scaling groups, EKS) por um tempo definido, com um comando;
- **zonal autoshift**: a **própria AWS** faz o shift quando detecta um problema na AZ que pode afetar os clientes, e executa **practice runs** periódicos para provar que a aplicação aguenta a perda de uma AZ;
- é resiliência **dentro da Region** (HA), mas aparece nas questões junto com DR.

**Region switch:**

- orquestra **toda a recuperação** de uma aplicação entre Regions em um **plano**:
  - **workflows** com **execution blocks** executados em sequência ou em paralelo;
  - exemplos de blocos: **escalar** Auto Scaling groups, serviços **ECS** e pods **EKS** na Region de destino, fazer **switchover ou failover** do **Aurora Global Database**, mudar **routing controls** do ARC, atualizar health checks do Route 53, invocar uma **Lambda**, pedir **aprovação manual**, executar **planos filhos** (para várias aplicações em ordem);
- suporta abordagens **ativo-passivo** e **ativo-ativo**;
- execução **graceful** (planejada, ex: teste ou manutenção, sem perda de dados) ou **ungraceful** (desastre real: só os passos necessários, aceitando perda de dados);
- o plano é **executado a partir da Region que está sendo ativada**, sem depender da Region com problemas;
- **avalia o plano** periodicamente (ex: recursos que deixaram de existir) e gera **relatórios** de execução para compliance;
- substitui os **runbooks e scripts caseiros** de failover.

![Diagrama Application Recovery Controller - Routing controls, readiness checks e Region switch](./img/aws-application-recovery-controller/aws-application-recovery-controller-01.png)

> **Obs:** o Region switch **não garante capacidade**: o bloco de escalar o ASG pede as instâncias, mas elas podem não estar disponíveis. Para aplicações críticas, combine com **Capacity Reservations** na Region de DR.

[↑ Índice](#índice)

### Replicação de dados entre Regions

O RPO de uma estratégia de DR é definido pela **replicação dos dados**. Cada serviço tem o seu mecanismo:

| Serviço | Mecanismo | RPO típico | Recuperação |
|---|---|---|---|
| **Aurora** | [Global Database](databases.md#aurora-global-database) (replicação no storage) | ~1 s | Switchover (RPO 0) ou failover, RTO normalmente < 1 min |
| **RDS** | [Read replica](databases.md#read-replicas) cross-Region; replicação de **automated backups** para outra Region | Segundos a minutos (réplica); minutos (backups) | Promover a réplica; ou restaurar com PITR na outra Region |
| **DynamoDB** | [Global tables](databases.md#global-tables) | Segundos (MREC); **zero** (MRSC) | Ativo-ativo: só mover o tráfego |
| **S3** | [Cross-Region Replication](storage.md#replicação-crr-e-srr), com **RTC** opcional | Segundos a minutos; RTC: 99,99% em **15 min** (com SLA) | Multi-Region Access Points com failover controls |
| **EFS** | [Replicação do EFS](storage.md#replicação-e-backup-do-efs) | ~15 min para a maioria dos sistemas | Promover o destino a leitura e escrita |
| **ElastiCache** | [Global Datastore](caching.md#global-datastore) | < 1 s | Promover o cluster secundário |
| **DocumentDB** | Global clusters | < 1 s | Promover o cluster secundário |
| **EBS / EC2** | Cópia de snapshots e AMIs (AWS Backup, DLM) ou **DRS** | Horas (snapshots); segundos (DRS) | Restaurar volumes/instâncias ou lançar recovery instances |
| **ECR** | Replicação cross-Region e cross-account | Minutos | Imagens já disponíveis no destino |
| **Secrets Manager** | [Replicação de secrets](security.md#replicação-multi-region) | Sincronizado | Promover a réplica a secret independente |
| **KMS** | [Multi-Region keys](security.md#multi-region-keys) | n/a | Mesma chave lógica nas duas Regions: descriptografa os dados replicados sem recriptografar |

**Pontos de atenção:**

- **Replicação assíncrona** sempre tem algum lag: o RPO é "perto de zero", não zero. **RPO zero** entre Regions exige escrita confirmada em mais de uma Region (ex: **DynamoDB MRSC**) ou o **switchover** planejado do Aurora.
- **Aurora Global Database:** em PostgreSQL, é possível definir um **RPO máximo**: se a replicação atrasar além dele, a primária **bloqueia escritas**.
- **S3:** a replicação **não é retroativa** (use **S3 Batch Replication** para os objetos existentes) e as exclusões de versões **não são replicadas** (o que protege contra exclusão maliciosa na origem).
- **Dependências esquecidas:** AMIs, imagens de container, parâmetros, segredos, chaves e certificados (o **ACM** é regional: o certificado precisa ser emitido na Region de DR).

[↑ Índice](#índice)

### Dicas para a prova

- "Failover **automático** ativo-passivo entre Regions via DNS" → Route 53 **failover routing** + **health checks**.
- "Failover **mais rápido que o DNS**, IPs fixos, TCP/UDP" → **Global Accelerator**.
- "Failover **manual**, confiável, sem risco de **falso positivo** e sem depender da Region afetada" → **ARC routing controls** (com safety rules).
- "Garantir que a Region de DR tem as **mesmas quotas e capacidade**" → **ARC readiness checks**.
- "Orquestrar o failover de **banco, compute e DNS** em ordem, com aprovação e relatórios" → **ARC Region switch**.
- "Tirar uma **AZ** com problema da rotação" → **zonal shift** (ou **zonal autoshift** automático).
- "Banco relacional com **RPO de ~1 s** e **RTO < 1 min** entre Regions" → **Aurora Global Database**.
- "Escrita em **várias Regions**, ativo-ativo" → **DynamoDB global tables** (MRSC para RPO zero).
- "Replicar objetos com **SLA de tempo** de replicação" → S3 CRR com **Replication Time Control**.
- "Descriptografar na Region de DR os dados replicados sem recriptografar" → **KMS multi-Region keys**.

[↑ Índice](#índice)

## Proteção contra ransomware

### Contexto: o backup também é alvo

Um ataque de **ransomware** moderno não para em criptografar os dados de produção. O atacante, com credenciais de administrador roubadas, primeiro **apaga os backups** e as réplicas, encurta retenções e desabilita o serviço de backup, e só depois criptografa a produção. Sem backup, a vítima fica sem alternativa a pagar o resgate.

Por isso, a pergunta de DR contra ransomware não é "tenho backup?", e sim:

- os backups **podem ser apagados** por alguém com acesso total à conta de produção?
- existe uma cópia em uma **conta separada**, com **credenciais separadas**?
- consigo **restaurar** de um ponto **anterior à infecção**, mesmo que ela tenha começado semanas antes?

As respostas vêm de três mecanismos: **imutabilidade** (WORM), **isolamento** de contas e **histórico** suficiente.

[↑ Índice](#índice)

### S3 Object Lock, EBS snapshot lock e Backup Vault Lock

Os três seguem o modelo **WORM** (*write once, read many*): depois de gravado, o dado **não pode ser apagado nem alterado** até o fim da retenção.

| | S3 Object Lock | EBS snapshot lock | Backup Vault Lock |
|---|---|---|---|
| **Protege** | Versões de objetos no S3 | Snapshots de EBS | Todos os recovery points de um vault do AWS Backup |
| **Pré-requisito** | **Versionamento** habilitado | — | — |
| **Modo governance** | Usuários com permissão especial (`s3:BypassGovernanceRetention`) podem remover | Usuários com permissão IAM podem remover ou alterar | Usuários com permissão IAM podem remover o lock |
| **Modo compliance** | **Ninguém** apaga, nem o root, até o fim da retenção | **Ninguém** apaga até o fim; há um *cooling-off period* opcional para corrigir erros | Após a **carência** (mínimo de **72 h**), o lock fica **imutável**, nem o root nem a AWS removem |
| **Extra** | **Legal hold** (bloqueio sem prazo, até ser removido) | Pode ser aplicado a snapshots existentes | Define retenção mínima e máxima para os recovery points |

Detalhes em [S3 Object Lock (WORM)](security.md#s3-object-lock-worm), [Snapshots do EBS](storage.md#snapshots) e [AWS Backup em storage.md](storage.md#aws-backup).

- **Governance** serve para testar e para proteger contra **erros**; **compliance** é para **regulação** (SEC 17a-4, FINRA) e para **ransomware**, porque nem um administrador comprometido consegue desfazer.
- **Cuidado com o compliance:** um erro de configuração (ex: retenção de 100 anos) **não pode ser desfeito**, e o custo de armazenamento continua. Por isso existem a carência do Vault Lock e o cooling-off do snapshot lock.

[↑ Índice](#índice)

### Logically air-gapped vault e isolamento de contas

**Isolamento de contas:**

- os backups críticos são **copiados** para uma **conta de backup** dedicada, em uma OU com SCPs restritivas, sem acesso das identidades de produção;
- o atacante que compromete a conta de produção **não tem credenciais** na conta de backup;
- **SCPs** nas contas de produção impedem ações como `backup:DeleteRecoveryPoint`, `backup:DeleteBackupVault`, alterar backup plans e desabilitar o AWS Backup, exceto para uma role de break-glass.

**Logically air-gapped vault:**

- um tipo especial de vault do AWS Backup, **travado em modo compliance** por padrão;
- criptografado com chave da AWS ou com **chave KMS do cliente**;
- pode ser **compartilhado** via **AWS RAM** com uma conta de recuperação, ou acessado por **Multi-party approval** (aprovação de um grupo de pessoas de confiança) quando o acesso à conta original foi perdido;
- a conta que recebe o compartilhamento **restaura diretamente** a partir do vault, **sem copiar** os dados antes, o que reduz o RTO;
- é a resposta para "recuperar mesmo que a **conta inteira** seja perdida ou comprometida".

**Outras peças do quebra-cabeça:**

- **Histórico:** retenção longa o suficiente para voltar a um ponto **antes da infecção** (ataques costumam ficar latentes por semanas).
- **Detecção:** **GuardDuty** (incluindo Malware Protection para EBS, S3 e AWS Backup), alertas de exclusão em massa via CloudTrail/EventBridge.
- **Restore em ambiente limpo:** restaurar em uma conta ou VPC **isolada**, verificar que o backup está limpo, e só depois promover.
- **MFA Delete** no S3 e **deletion protection** em bancos (RDS, Aurora, DynamoDB) contra exclusões acidentais.

![Diagrama proteção contra ransomware - imutabilidade, conta de backup isolada e logically air-gapped vault](./img/disaster-recovery/disaster-recovery-03.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Backups que **nem o root** consegue apagar" → **Vault Lock** (compliance), **S3 Object Lock** (compliance) ou **EBS snapshot lock** (compliance).
- "Testar o bloqueio antes de torná-lo permanente" → modo **governance** (ou a carência do Vault Lock).
- "Proteger backups contra **administradores comprometidos** na conta de produção" → cópia para **conta de backup isolada** + Vault Lock + **SCPs**.
- "Restaurar mesmo com a **conta inteira perdida**, rapidamente, sem copiar antes" → **logically air-gapped vault** compartilhado via **RAM** (ou Multi-party approval).
- "Retenção regulatória de registros financeiros em formato **WORM**" → **S3 Object Lock** em modo **compliance**.
- "Bloquear um objeto por **prazo indeterminado** (processo judicial)" → **legal hold**.
- "Detectar **malware** nos backups antes de restaurar" → **GuardDuty Malware Protection** para AWS Backup.

[↑ Índice](#índice)

## AWS Resilience Hub

### Contexto: a aplicação atende ao RTO/RPO prometido?

O negócio definiu que a aplicação de pagamentos precisa de RTO de 15 minutos e RPO de 1 minuto. A arquitetura foi desenhada assim há dois anos. Desde então:

- alguém trocou o Aurora por uma instância RDS Single-AZ "temporariamente";
- um bucket novo foi criado sem replicação;
- o ASG passou a usar uma única AZ.

Ninguém sabe se o RTO/RPO ainda é atingível. O **AWS Resilience Hub** responde a essa pergunta: ele **avalia** a arquitetura real contra as **metas** de resiliência, **recomenda** correções e **acompanha** a evolução.

[↑ Índice](#índice)

### Avaliação e recomendações

**Como funciona:**

1. **Definir a aplicação:** a partir de **stacks CloudFormation**, **estado do Terraform**, **AppRegistry**, **Resource Groups** ou clusters **EKS**. O Resilience Hub descobre os recursos que a compõem.
2. **Resiliency policy:** define as metas de **RTO e RPO** para quatro tipos de falha:
   - **aplicação** (ex: bug, processo travado);
   - **infraestrutura** (ex: instância ou volume com falha);
   - **AZ** (perda de uma zona);
   - **Region** (perda da Region).
   Há **modelos prontos** por criticidade (missão crítica, crítica, importante, não crítica).
3. **Assessment:** analisa a configuração de cada recurso (Multi-AZ, backups, replicação, Auto Scaling) e **estima o RTO/RPO** que a arquitetura consegue atingir, comparando com a política. O resultado é um **resiliency score** e a lista de violações.
4. **Recomendações:**
   - **de resiliência**: mudanças de arquitetura (ex: habilitar Multi-AZ, adicionar réplica cross-Region, configurar backups), com o trade-off de custo de cada opção;
   - **operacionais**: **alarmes** do CloudWatch, **SOPs** (procedimentos operacionais padrão, como documentos do **Systems Manager Automation**) e **experimentos do FIS** para testar a resiliência. São exportados como **templates CloudFormation** para implantar.
5. **Acompanhamento:** avaliações agendadas, **detecção de drift** (a aplicação se afastou da política) e integração com **CI/CD** (pela API, um pipeline pode falhar se o score cair).

[↑ Índice](#índice)

### Dicas para a prova

- "Verificar se a aplicação **atende ao RTO/RPO** definido e obter recomendações" → **AWS Resilience Hub**.
- "Detectar quando mudanças na aplicação **comprometem a resiliência**" → avaliações agendadas e **drift** do Resilience Hub (ou no **pipeline de CI/CD**).
- "Gerar **alarmes**, **runbooks** e **testes de falha** para a aplicação" → recomendações **operacionais** do Resilience Hub (CloudWatch, SSM, FIS).
- "Resilience Hub × ARC": o **Resilience Hub avalia** a arquitetura; o **ARC executa e controla** o failover.

[↑ Índice](#índice)

## AWS Fault Injection Service

### Contexto: chaos engineering

Um plano de DR que nunca foi executado é uma **hipótese**. A única forma de saber se a aplicação sobrevive à perda de uma AZ, a um banco lento ou a uma dependência fora do ar é **causar a falha de propósito**, de forma controlada, e observar.

Essa prática se chama **chaos engineering**:

1. Definir o **estado estável** (*steady state*): métricas que mostram que o sistema está saudável (ex: p99 < 300 ms, taxa de erro < 0,1%, pedidos por minuto).
2. Formular uma **hipótese**: "se uma AZ cair, o estado estável se mantém".
3. **Injetar a falha** em um escopo limitado (o *blast radius*), primeiro em pré-produção, depois em produção.
4. **Observar** e comparar com o estado estável.
5. **Corrigir** o que falhou e repetir.

O **AWS Fault Injection Service** (**FIS**, antes Fault Injection Simulator) é o serviço gerenciado para isso.

[↑ Índice](#índice)

### Experiment templates e stop conditions

**Componentes de um experiment template:**

- **Actions:** as falhas injetadas. Exemplos:
  - **EC2:** parar, reiniciar ou terminar instâncias; esgotar CPU, memória ou disco e matar processos (via documentos do **Systems Manager**);
  - **ECS / EKS:** parar tasks, apagar pods, estressar containers, terminar nodes;
  - **RDS / Aurora:** forçar **failover** e reiniciar instâncias;
  - **Rede:** **interromper a conectividade** de subnets, adicionar latência e perda de pacotes;
  - **APIs da AWS:** injetar **throttling** e **erros** nas chamadas que a aplicação faz (ex: EC2, DynamoDB);
  - **Lambda:** adicionar **latência** às invocações ou fazer a função **retornar erros**, sem alterar o código;
  - **ARC:** iniciar um **zonal shift**;
  - **DynamoDB global tables:** pausar a replicação.
- **Targets:** em quais recursos a falha é aplicada, selecionados por **ID, tags ou filtros**, com quantidade ou **percentual** (ex: 30% das instâncias com `env=prod`). Limitar os alvos é como se controla o **blast radius**.
- **Stop conditions:** **alarmes do CloudWatch** que **interrompem o experimento** automaticamente se o estado estável for violado além do aceitável. É a rede de segurança para testar em produção.
- **IAM role:** a role que o FIS assume para executar as ações. O que a role não permite, o experimento não faz.
- **Experiências multi-conta:** um único experimento pode atingir recursos em **várias contas**.

**Cenários prontos (Scenario Library):**

- **AZ Availability: Power Interruption:** simula a **perda de energia de uma AZ** inteira (instâncias param, volumes ficam indisponíveis, failover de bancos, etc.);
- **Cross-Region: Connectivity:** simula a **perda de conectividade** entre a Region primária e a secundária, para testar a estratégia multi-Region.

**Outros recursos:**

- **Safety lever:** um "botão de emergência" que **para todos os experimentos** em andamento na conta e impede novos.
- **Relatórios** de experimento com métricas e o resultado de cada ação, úteis como **evidência** para auditoria.
- Integração com o **Resilience Hub** (que recomenda experimentos) e com **CI/CD** (experimentos como etapa do pipeline).

![Diagrama Fault Injection Service - Ciclo de chaos engineering e experiment template](./img/aws-fault-injection-service/aws-fault-injection-service-01.png)

> **Paralelo com o Lambda:** as ações de Lambda do FIS permitem testar o que acontece quando uma função **downstream** fica lenta ou retorna erro: os **retries**, as **DLQs**, os **timeouts** e os **circuit breakers** do resto da arquitetura funcionam como esperado? É o mesmo raciocínio do chaos engineering, aplicado ao mundo serverless.

[↑ Índice](#índice)

### Dicas para a prova

- "Testar a resiliência injetando falhas de forma **controlada**, inclusive em **produção**" → **AWS FIS**.
- "Interromper o experimento automaticamente se os clientes forem afetados" → **stop conditions** com alarmes do CloudWatch.
- "Limitar o impacto do experimento" → **targets** por tags/percentual (blast radius) e permissões da **IAM role**.
- "Simular a **perda de uma AZ** inteira" → cenário **AZ Availability: Power Interruption**.
- "Testar a perda de **conectividade entre Regions**" → cenário **Cross-Region: Connectivity**.
- "Testar o comportamento sob **throttling** de APIs da AWS" → ações de **API throttle/error** do FIS.
- "Validar que a aplicação funciona após um **failover do banco**" → ação de failover do RDS/Aurora no FIS.

[↑ Índice](#índice)

## DR com containers

### Estratégias multi-cluster com EKS e ECS

Containers simplificam parte do DR: a aplicação é uma **imagem** imutável e a definição de como rodá-la (task definition, manifestos) é **código**. O desafio está no **estado**: dados persistentes, configuração do cluster e a capacidade de subir rápido na outra Region.

**O que precisa existir na Region de DR:**

- **Imagens:** **ECR replication** cross-Region (e cross-account). Sem isso, as tasks e pods não sobem se a Region primária estiver fora.
- **Definição dos clusters e serviços:** IaC (CloudFormation, CDK, Terraform) para o cluster, e **GitOps** (Argo CD, Flux) para os manifestos do Kubernetes: o repositório Git é a fonte da verdade, e o cluster de DR converge para o mesmo estado automaticamente.
- **Dados:** fora dos containers, em serviços com replicação própria (Aurora Global Database, DynamoDB global tables, S3 CRR, EFS replication). Volumes **EBS** de pods precisam de snapshots copiados.
- **Segredos e configuração:** Secrets Manager replicado, Parameter Store recriado via IaC.

**Estratégias:**

| Estratégia | ECS | EKS |
|---|---|---|
| **Backup and restore** | Recriar cluster e serviços via IaC | Recriar o cluster via IaC + restaurar o estado com **AWS Backup** (estado do cluster, namespaces e volumes persistentes) ou **Velero** |
| **Pilot light** | Cluster e serviços criados com **desired count = 0**; escalar no desastre | Cluster criado, deployments com **0 réplicas** (ou nodes mínimos com Karpenter); escalar no desastre |
| **Warm standby** | Serviços rodando com poucas tasks | Cluster rodando com poucas réplicas, sincronizado por GitOps |
| **Active-active** | Serviços em escala completa nas duas Regions, Route 53 / Global Accelerator na frente | Clusters em escala completa nas duas Regions, sincronizados por GitOps |

- **Fargate** ajuda no pilot light e no warm standby: não há nodes para manter rodando na Region de DR, só tasks quando necessário.
- **ARC Region switch** tem execution blocks para **escalar serviços ECS** e **pods EKS** na Region ativada.
- **Dentro da Region:** distribuir tasks e pods em **várias AZs** (spread no ECS, topology spread constraints no EKS) e usar **zonal shift** para tirar uma AZ com problemas.
- **Clusters são descartáveis:** prefira tratar o cluster EKS como **substituível** (recriado por IaC + GitOps) em vez de fazer backup "do cluster" como se fosse um servidor. O AWS Backup/Velero cobre o que não está no Git (recursos criados em runtime, volumes persistentes).

[↑ Índice](#índice)

### Dicas para a prova

- "Pods/tasks não sobem na Region de DR porque a imagem não está lá" → **ECR cross-Region replication**.
- "Recriar o estado do cluster Kubernetes na outra Region de forma consistente" → **GitOps** (Argo CD/Flux) + IaC.
- "Backup do cluster **EKS** (namespaces, recursos e volumes persistentes)" → **AWS Backup** para EKS (ou Velero).
- "DR de containers com **menor custo** e RTO de dezenas de minutos" → **pilot light** com serviços em zero e **Fargate**.
- "Containers stateless; o RPO depende de onde ficam os dados" → replicar os **dados** (Aurora Global, DynamoDB global tables, S3 CRR), não os containers.

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Por necessidade

| Necessidade | Serviço |
|---|---|
| Escolher a estratégia pelo RTO/RPO e custo | [Comparação das estratégias](#comparação-rto-rpo-e-custo) |
| DR de servidores on-premises, outras nuvens ou EC2, RPO de segundos | [AWS Elastic Disaster Recovery](#aws-elastic-disaster-recovery) |
| Backups centralizados com política, cópia entre Regions e contas | [AWS Backup](#aws-backup) |
| Reter backups por anos com o menor custo | [Retenção com custo otimizado](#retenção-com-custo-otimizado) |
| Mover o tráfego entre Regions (DNS ou anycast) | [Route 53 e Global Accelerator](#route-53-health-checks-e-global-accelerator) |
| Failover controlado, prontidão da Region de DR, orquestração | [Application Recovery Controller](#amazon-application-recovery-controller) |
| RPO de cada serviço de dados entre Regions | [Replicação de dados entre Regions](#replicação-de-dados-entre-regions) |
| Backups imutáveis e isolados contra ransomware | [Proteção contra ransomware](#proteção-contra-ransomware) |
| Avaliar se a aplicação atende ao RTO/RPO | [AWS Resilience Hub](#aws-resilience-hub) |
| Injetar falhas e provar a resiliência | [AWS Fault Injection Service](#aws-fault-injection-service) |
| DR de ECS e EKS | [DR com containers](#dr-com-containers) |

[↑ Índice](#índice)

### Por cenário

| Pergunta do cenário | Solução |
|---|---|
| RTO de horas, menor custo | [Backup and restore](#backup-and-restore) |
| Banco replicado, aplicação desligada | [Pilot light](#pilot-light) |
| Cópia reduzida e funcional rodando | [Warm standby](#warm-standby) |
| Zero downtime, duas Regions atendendo | [Multi-site active-active](#multi-site-active-active) |
| Exclusão acidental, corrupção, `DROP TABLE` | [Backup and restore](#backup-and-restore) (PITR), não replicação |
| Eliminar o segundo data center de DR | [Elastic Disaster Recovery](#como-funciona) |
| Testar o DR sem afetar a produção (servidores) | [Drills do DRS](#como-funciona) |
| RPO de minutos para RDS/Aurora/S3 centralizado | [Continuous backup](#backup-plans-vaults-e-cópias) |
| Política de backup obrigatória em todas as contas | [Backup policies](#backup-policies-na-organização-e-cópia-cross-account) |
| Só snapshots de EBS, simples e gratuito | [Data Lifecycle Manager](#retenção-com-custo-otimizado) |
| Failover sem falso positivo, decisão humana | [ARC routing controls](#amazon-application-recovery-controller) |
| Quotas e capacidade iguais na Region de DR | [ARC readiness checks](#amazon-application-recovery-controller) |
| Orquestrar banco + compute + DNS no failover | [ARC Region switch](#amazon-application-recovery-controller) |
| Failover mais rápido que o TTL do DNS, IPs fixos | [Global Accelerator](#route-53-health-checks-e-global-accelerator) |
| RPO ~1 s e RTO < 1 min para banco relacional | [Aurora Global Database](#replicação-de-dados-entre-regions) |
| Backups que nem o root apaga | [Vault Lock e Object Lock](#s3-object-lock-ebs-snapshot-lock-e-backup-vault-lock) |
| Recuperar com a conta inteira perdida | [Logically air-gapped vault](#logically-air-gapped-vault-e-isolamento-de-contas) |
| A arquitetura ainda atende ao RTO/RPO? | [Resilience Hub](#avaliação-e-recomendações) |
| Simular perda de AZ ou de conectividade entre Regions | [FIS](#experiment-templates-e-stop-conditions) |
| Imagens de container indisponíveis na Region de DR | [ECR replication](#estratégias-multi-cluster-com-eks-e-ecs) |

[↑ Índice](#índice)
