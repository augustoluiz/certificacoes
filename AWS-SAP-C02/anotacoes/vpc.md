---
titulo: VPC
certificacao: AWS Certified Solutions Architect - Professional (SAP-C02)
servicos:
  - Amazon VPC
  - AWS Transit Gateway
  - AWS PrivateLink
  - Amazon VPC Lattice
  - AWS Site-to-Site VPN
  - AWS Client VPN
  - AWS Direct Connect
  - AWS Cloud WAN
  - Amazon VPC IP Address Manager (IPAM)
  - VPC Reachability Analyzer
  - VPC Network Access Analyzer
  - VPC Traffic Mirroring
criado-em: 2026-11-25
atualizado-em: 2026-11-25
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c02, vpc, networking, hybrid-networking, vpc-peering, transit-gateway, vpc-endpoints, privatelink, vpc-lattice, vpn, direct-connect, cloud-wan, ipam, flow-logs, network-inspection, troubleshooting, data-transfer-cost]
---

# VPC

> **Escopo:** <!-- TODO: fundamentos da VPC (CIDR, subnets, IGW, NAT, IPv6, security groups e NACLs), conectividade entre VPCs (VPC peering, Transit Gateway, Cloud WAN), acesso privado a serviços (VPC endpoints, PrivateLink), comunicação entre serviços (VPC Lattice), conectividade híbrida (Site-to-Site VPN, Client VPN, Direct Connect), observabilidade e troubleshooting (VPC Flow Logs, Reachability Analyzer, Network Access Analyzer, Traffic Mirroring), inspeção e egress centralizados e custos de transferência de dados. -->
>
> **Por que cai na prova:** <!-- TODO -->

## Índice

- **Fundamentos:** [Amazon VPC](#amazon-vpc)
- **Conectividade entre VPCs:** [VPC Peering](#vpc-peering) · [AWS Transit Gateway](#aws-transit-gateway) · [AWS Cloud WAN](#aws-cloud-wan)
- **Acesso privado a serviços:** [VPC Endpoints e AWS PrivateLink](#vpc-endpoints-e-aws-privatelink) · [Amazon VPC Lattice](#amazon-vpc-lattice)
- **Conectividade híbrida:** [AWS Site-to-Site VPN](#aws-site-to-site-vpn) · [AWS Client VPN](#aws-client-vpn) · [AWS Direct Connect](#aws-direct-connect)
- **Observabilidade e troubleshooting:** [VPC Flow Logs](#vpc-flow-logs) · [Diagnóstico de rede](#diagnóstico-de-rede-reachability-analyzer-network-access-analyzer-e-traffic-mirroring)
- **Arquitetura:** [Inspeção e egress centralizados](#inspeção-e-egress-centralizados) · [Custos de transferência de dados](#custos-de-transferência-de-dados)
- **Ver também:** [AWS Network Firewall](security.md#aws-network-firewall) · [Route 53 Resolver DNS Firewall](security.md#route-53-resolver-dns-firewall) · [Amazon Route 53](compute-and-load-balancing.md#amazon-route-53) · [Elastic Load Balancing](compute-and-load-balancing.md#elastic-load-balancing-elb) · [AWS Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator) · [DNS híbrido com Route 53 Resolver](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) · [VPC Sharing](identity-and-federation.md#vpc-sharing)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** <!-- TODO: link do NotebookLM -->

## Amazon VPC

### Contexto: o que é uma rede e como os dados viajam

Em uma arquitetura serverless, a rede é quase invisível: a função Lambda chama um endpoint HTTPS (DynamoDB, S3, uma API de terceiros) e a AWS cuida do caminho. Tudo muda quando entram em cena **EC2, RDS, ElastiCache, containers** ou uma Lambda que precisa acessar um banco privado. Agora alguém precisa decidir **quem pode falar com quem**, **por qual caminho** e **com qual permissão**. A VPC é o lugar onde essas decisões ficam. Antes de entrar nela, vale montar o vocabulário básico de redes.

Uma boa analogia é o **correio**:

- **Rede:** um conjunto de computadores que trocam dados. A internet é uma "rede de redes": milhões de redes ligadas entre si.
- **Pacote:** os dados não viajam inteiros. Eles são quebrados em **pacotes**, e cada pacote leva um cabeçalho com o **endereço de origem** e o **endereço de destino**, como um envelope com remetente e destinatário.
- **Endereço IP:** o "endereço postal" de cada interface de rede (ex: `10.0.1.15`). É por ele que os pacotes encontram o destino.
- **Porta:** o número que indica **qual programa** dentro da máquina recebe o pacote, como o número do apartamento em um prédio. Algumas portas que aparecem o tempo todo:

  | Porta | Uso |
  |---|---|
  | 22 | SSH (acesso remoto a Linux) |
  | 80 / 443 | HTTP / HTTPS |
  | 3389 | RDP (acesso remoto a Windows) |
  | 3306 / 5432 | MySQL / PostgreSQL |
  | 53 | DNS |

- **Protocolo:** as regras da conversa.
  - **TCP** abre uma **conexão** antes de enviar dados e garante que tudo chegue, na ordem certa. É usado por HTTP, SSH e bancos de dados.
  - **UDP** manda os pacotes sem conexão e sem garantia de entrega. É mais leve e rápido, e é usado por DNS, streaming de vídeo, VoIP e jogos.
  - **ICMP** é usado para diagnóstico, como o `ping`.
- **Portas efêmeras:** quando um cliente abre uma conexão TCP com um servidor, o **destino** usa uma porta conhecida (ex: 443), e a **origem** usa uma porta aleatória e temporária, escolhida pelo sistema operacional (ex: 49152). A resposta do servidor volta **para essa porta efêmera**. Esse detalhe é decisivo para entender as NACLs mais adiante.
- **Camadas (modelo OSI):** o modelo **OSI** (*Open Systems Interconnection*) divide a comunicação em **7 camadas**. Cada camada resolve um problema e se apoia na de baixo: a camada 1 leva bits pelo cabo, a 2 entrega na rede local, a 3 encontra o caminho entre redes pelo **IP**, a 4 entrega ao **programa** certo pela **porta**, e as camadas 5 a 7 cuidam da conversa da aplicação (na prática, a aplicação faz o papel das três).
  - **Encapsulamento:** ao enviar, os dados **descem** as camadas, e cada uma **acrescenta seu cabeçalho**, como envelopes dentro de envelopes. Ao receber, o caminho é o inverso.
  - **Por que importa na AWS:** cada serviço de rede "abre os envelopes" só até a sua camada. Uma NACL só enxerga IPs; um security group também enxerga portas; um ALB enxerga a URL e os headers. É por isso que a AWS descreve serviços como "**de camada 4**" ou "**de camada 7**".
  - O **modelo TCP/IP**, usado na internet, agrupa as mesmas funções em 4 camadas. Os números do OSI continuam sendo o vocabulário padrão.

  ![Diagrama VPC - Modelo OSI e o que cada serviço da AWS enxerga](./img/amazon-vpc/amazon-vpc-01.png)

  Três camadas aparecem muito na prova:

  | Camada | O que enxerga | Exemplos na AWS |
  |---|---|---|
  | **3 (rede)** | Endereços IP e rotas | Route tables, NACLs, Gateway Load Balancer |
  | **4 (transporte)** | Protocolo (TCP/UDP) e portas | Security groups, Network Load Balancer |
  | **7 (aplicação)** | Conteúdo HTTP: URL, headers, cookies | Application Load Balancer, WAF, CloudFront |

[↑ Índice](#índice)

### Contexto: endereços IP e notação CIDR

- **IPv4:** um endereço de **32 bits**, escrito em 4 números de 0 a 255 separados por ponto (cada número é um **octeto**, ou seja, 8 bits). São só ~4,3 bilhões de endereços no mundo, e eles **já se esgotaram**. Daí vêm o NAT, os IPs privados e o IPv6.
- **IP privado vs. público:**
  - **Privados** (definidos na **RFC 1918**): `10.0.0.0/8`, `172.16.0.0/12` e `192.168.0.0/16`. Qualquer empresa pode usá-los dentro da sua rede, e eles **não são roteados na internet**. A sua casa e a do vizinho provavelmente usam os mesmos `192.168.0.x`.
  - **Públicos:** todo o resto. São **únicos no mundo** e roteáveis na internet, atribuídos por provedores (e pela AWS).
- **CIDR** (*Classless Inter-Domain Routing*) é a notação para descrever **um bloco de endereços**: `endereço-base/prefixo`. O **prefixo** diz quantos bits do início do endereço são **fixos**. Os bits restantes ficam **livres** e formam os endereços do bloco.
  - Quantidade de endereços = **2<sup>(32 − prefixo)</sup>**. Um `/24` tem 2<sup>8</sup> = 256 endereços; um `/16` tem 2<sup>16</sup> = 65.536.
  - **Prefixo maior = bloco menor.** Cada bit a mais no prefixo divide o bloco pela metade.
  - **`/32`** é um único IP (muito usado em regras de firewall: "libere só `203.0.113.10/32`").
  - **`0.0.0.0/0`** tem prefixo zero: nenhum bit fixo, ou seja, **todos os endereços**. Lê-se "qualquer lugar" ou "a internet".
- **Sub-redes (subnets):** um bloco pode ser dividido em blocos menores. É assim que uma VPC `10.0.0.0/16` é fatiada em subnets `10.0.1.0/24`, `10.0.2.0/24` etc.
- **Sobreposição (*overlap*):** dois blocos se sobrepõem quando têm endereços em comum (ex: `10.0.0.0/16` e `10.0.5.0/24`). Redes sobrepostas **não podem ser conectadas por roteamento**: o roteador não saberia para qual das duas mandar um pacote para `10.0.5.7`. Por isso o **planejamento de endereços** é uma decisão de arquitetura (ver [VPC IPAM](#planejamento-de-endereços-vpc-ipam) e [CIDRs sobrepostos](#cidrs-sobrepostos)).

![Diagrama VPC - Endereço IPv4 e CIDR](./img/amazon-vpc/amazon-vpc-02.png)

> **Obs:** a prova raramente pede contas de sub-rede, mas espera que você reconheça tamanhos (um `/28` é minúsculo, um `/16` é o maior bloco de uma VPC) e perceba quando um cenário de "faltam IPs" ou "redes com o mesmo CIDR" é o verdadeiro problema.

[↑ Índice](#índice)

### Contexto: roteamento, gateways e NAT

- **Roteador e tabela de rotas:** o **roteador** lê o endereço de destino de cada pacote e decide para onde encaminhá-lo, consultando uma **tabela de rotas** (*route table*): uma lista de regras "**destino → próximo salto**" (*target*).
- **Rota mais específica vence (*longest prefix match*):** quando mais de uma rota serve para um destino, o roteador escolhe a de **maior prefixo**. Com as rotas `10.0.0.0/16 → local` e `0.0.0.0/0 → internet`, um pacote para `10.0.3.7` vai para `local` (`/16` é mais específico que `/0`). Qualquer outro destino cai na rota `/0`.
- **Rota padrão (*default route*):** a rota `0.0.0.0/0`, que significa "todo o resto". É ela que manda o tráfego para a internet.
- **Gateway:** o ponto de passagem entre uma rede e outra, como a portaria de um condomínio. Na AWS, cada tipo de "saída" da VPC é um gateway: Internet Gateway, NAT Gateway, Virtual Private Gateway (VPN), Transit Gateway.
- **NAT (*Network Address Translation*):** a técnica de **reescrever o endereço de origem** dos pacotes. Ela permite que várias máquinas com IP **privado** acessem a internet usando **um IP público** compartilhado. O roteador da sua casa faz isso. O NAT guarda uma **tabela de tradução** (qual conexão interna abriu qual porta) para devolver cada resposta à máquina certa. Como consequência, **quem está fora não consegue iniciar** uma conexão para dentro: não há tradução registrada para ela.
- **DNS:** a "lista telefônica" da rede, que traduz nomes (`api.exemplo.com`) em endereços IP.
- **Firewall stateful vs. stateless:**
  - um firewall **stateful** **lembra das conexões** que permitiu e libera a resposta automaticamente;
  - um firewall **stateless** avalia cada pacote isoladamente, sem memória. Por isso precisa de regras explícitas para a **ida** e para a **volta**.

[↑ Índice](#índice)

### O que é a VPC: VPC, subnets e route tables

A **Amazon VPC** (*Virtual Private Cloud*) é uma **rede privada, isolada logicamente**, que você cria dentro de uma Region. Ela faz o papel da rede de um data center: você escolhe a faixa de IPs, divide a rede em subnets, define as rotas e decide o que entra e o que sai.

- **Escopo regional:** uma VPC pertence a **uma Region** e se estende por **todas as AZs** dela.
- **Bloco CIDR da VPC:**
  - IPv4 com prefixo entre **`/16`** (65.536 IPs) e **`/28`** (16 IPs). O recomendado é usar faixas **RFC 1918**. A AWS também aceita `100.64.0.0/10` e até faixas públicas, que não são recomendadas;
  - o CIDR primário **não pode ser alterado**, mas é possível **adicionar CIDRs secundários** (5 por padrão, ajustável até 50) quando o espaço acaba;
  - **IPv6** é opcional (ver [IPv6](#ipv6-e-egress-only-internet-gateway)).
- **Subnet:** uma fatia do CIDR da VPC que fica em **uma única AZ**. Todo recurso com interface de rede (EC2, RDS, ElastiCache, a ENI de uma Lambda na VPC) é criado **dentro de uma subnet**. Alta disponibilidade, portanto, significa **subnets em várias AZs**.
- **5 IPs reservados por subnet:** o endereço da rede (`.0`), o **router da VPC** (`.1`), o **DNS** (`.2`), um reservado para uso futuro (`.3`) e o último endereço (broadcast). Uma `/24` tem 251 IPs utilizáveis, e a menor subnet possível (`/28`) tem só 11.
- **Router da VPC (implícito):** não aparece como recurso, mas todo pacote que sai de uma subnet passa por ele. Ele decide o caminho consultando a **route table** associada à subnet.
- **Route table:**
  - cada subnet está associada a **exatamente uma** route table. Se nenhuma for escolhida, vale a **main route table** da VPC. Uma route table pode servir várias subnets;
  - toda route table tem a rota **`local`** (o CIDR da VPC), que **não pode ser removida**. Por isso, **todas as subnets de uma VPC se alcançam por padrão**. Quem filtra esse tráfego são os [security groups e as NACLs](#segurança-security-groups-e-nacls);
  - os destinos (*targets*) possíveis incluem Internet Gateway, NAT Gateway, VPC peering, Transit Gateway, Virtual Private Gateway, gateway endpoints, Gateway Load Balancer endpoints e ENIs (ex: um firewall virtual).
- **Subnet pública vs. privada:** não é uma configuração da subnet, e sim uma consequência da **route table**.
  - **Pública:** tem a rota `0.0.0.0/0 → Internet Gateway`. Recursos com IP público ficam acessíveis pela internet (se os firewalls permitirem).
  - **Privada:** não tem rota para o Internet Gateway. Pode ter `0.0.0.0/0 → NAT Gateway` para **sair** para a internet sem ser alcançável.

O desenho clássico, que aparece em quase todas as questões, tem **subnets públicas** (load balancers, NAT Gateways) e **subnets privadas** (aplicação, bancos) em **pelo menos duas AZs**:

![Diagrama VPC - Visão geral com subnets públicas e privadas em duas AZs](./img/amazon-vpc/amazon-vpc-03.png)

- **Default VPC:** toda conta tem uma VPC padrão em cada Region, com CIDR `172.31.0.0/16`, uma **subnet pública `/20` por AZ**, um Internet Gateway e IP público automático para as instâncias. Ela serve para testes rápidos. Em produção, o padrão é criar VPCs próprias, com subnets privadas para tudo que não precisa estar exposto.
- **Cotas úteis:** 5 VPCs por Region e 200 subnets por VPC (ambas ajustáveis).
- **Lambda na VPC:** quando uma função é ligada a uma VPC, a AWS cria **ENIs** (interfaces de rede, ver [ENI](#eni-elastic-ip-e-byoip)) nas subnets escolhidas, e a função passa a seguir **as mesmas regras de rede** de uma EC2:
  - alcança recursos privados (RDS, ElastiCache) de acordo com os security groups;
  - para acessar a **internet** ou APIs públicas da AWS, precisa de **NAT Gateway** (em subnet privada) ou de **VPC endpoints**. Uma Lambda em subnet pública **não recebe IP público** e fica sem internet.

[↑ Índice](#índice)

### Acesso à internet: Internet Gateway, NAT Gateway e NAT instance

Para falar com a internet, um recurso precisa de duas coisas: um **endereço público** e um **caminho** (uma rota) até a internet. O Internet Gateway resolve as duas para quem tem IP público. O NAT Gateway resolve para quem **não deve** ter IP público, mas precisa **sair** para a internet.

**Internet Gateway (IGW)**

- Conecta a VPC à internet. É **um por VPC**, totalmente gerenciado, redundante e escalável, **sem limite de banda** e sem custo por hora (paga-se a transferência de dados e os IPs públicos).
- Faz uma **tradução 1:1** entre o IP público e o IP privado de cada instância. O sistema operacional da instância só enxerga o **IP privado**; o IP público existe apenas no IGW.
- Para uma instância ser acessível pela internet, ela precisa de **tudo** isto:
  - estar em uma subnet com a rota **`0.0.0.0/0 → IGW`**;
  - ter um **IP público** (atribuído automaticamente no lançamento) ou um **Elastic IP**;
  - ter **security group** e **NACL** permitindo o tráfego.
- **Custo dos IPv4 públicos:** desde 2024 a AWS cobra **todo IPv4 público** (inclusive Elastic IPs em uso), cerca de US$ 0,005 por hora por IP. É mais um motivo para deixar as instâncias em subnets privadas, atrás de um load balancer, e para adotar IPv6.

**NAT Gateway**

Uma instância em subnet privada às vezes precisa **iniciar** conexões com a internet: baixar atualizações, chamar uma API de parceiro ou acessar serviços da AWS pelos endpoints públicos. O NAT Gateway permite essa **saída** sem que a instância se torne **alcançável** de fora.

- **Gerenciado** pela AWS. Fica em uma **subnet pública**, com um **Elastic IP**, e a route table das subnets privadas aponta `0.0.0.0/0 → NAT Gateway`.
- **Zonal:** é redundante **dentro de uma AZ**. Para alta disponibilidade, crie **um NAT Gateway por AZ** e faça cada subnet privada usar o NAT da **própria AZ**. Isso também evita a cobrança de tráfego entre AZs.
- Escala sozinho de **5 Gbps até 100 Gbps** e suporta TCP, UDP e ICMP.
- **Não tem security group.** O controle fica nas NACLs da subnet e nos security groups das instâncias.
- **Custo:** por **hora** e por **GB processado**. Em arquiteturas com muito tráfego para S3 ou DynamoDB, o NAT costuma ser o maior custo de rede, e a solução é um **gateway endpoint** (gratuito), que tira esse tráfego do NAT.

Veja o que acontece com um pacote que sai de uma instância privada:

![Diagrama VPC - Tradução de endereços no NAT Gateway](./img/amazon-vpc/amazon-vpc-04.png)

- **Private NAT Gateway:** um NAT Gateway **sem Elastic IP**, usado para tráfego **privado** entre VPCs ou com on-premises (via Transit Gateway ou VPN), quando as redes têm **CIDRs sobrepostos**. Ver [CIDRs sobrepostos](#cidrs-sobrepostos).

> **Obs:** a AWS passou a oferecer também um modo de disponibilidade **regional** para o NAT Gateway, que se expande sozinho para as AZs com workloads. Nas questões, o desenho cobrado continua sendo o **zonal**: um NAT Gateway por AZ.

**NAT instance**

Antes do NAT Gateway, o NAT era feito por uma **instância EC2** comum, configurada para isso. A AMI da AWS para NAT instance chegou ao fim do suporte em 2020, e hoje ela aparece na prova como opção **legada** ou de **custo mínimo**.

- Fica em uma subnet pública, com Elastic IP, e exige **desabilitar o *source/destination check*** da instância. Normalmente uma EC2 só aceita pacotes destinados a ela; um NAT precisa encaminhar pacotes de outras máquinas.
- Alta disponibilidade e escala ficam por **sua conta** (scripts de failover, Auto Scaling Group), e a banda depende do tipo de instância.
- Por ser uma EC2, **aceita security group** e pode fazer outras funções (*port forwarding*, bastion).

| | NAT Gateway | NAT instance |
|---|---|---|
| Gerenciamento | AWS (patches, falhas) | Você |
| Disponibilidade | Redundante na AZ | Depende de scripts ou ASG |
| Banda | 5 a 100 Gbps, automático | Limitada pelo tipo de instância |
| Security group | Não | Sim |
| Custo | Hora + GB processado | Preço da EC2 (pode ser menor com tráfego baixo) |
| Port forwarding, bastion | Não | Sim |

[↑ Índice](#índice)

### IPv6 e Egress-Only Internet Gateway

O **IPv6** resolve a escassez do IPv4: são endereços de **128 bits** (3,4 × 10<sup>38</sup> endereços), escritos em hexadecimal, em grupos separados por `:` (ex: `2600:1f18:abcd:1200::10`, em que `::` abrevia uma sequência de zeros). Com tanto espaço, não há motivo para endereços privados: **todo IPv6 da AWS é público e único no mundo**. Por isso, **não existe NAT para IPv6**, e "subnet privada" em IPv6 é feita de outro jeito.

- **Dual-stack:** a VPC sempre tem IPv4, e o IPv6 é **adicional**. A VPC recebe um bloco **`/56`** (da Amazon, de um pool do IPAM ou trazido via BYOIP), e cada subnet recebe um **`/64`**. As instâncias ficam com um IPv4 privado e um IPv6.
- **Subnets IPv6-only:** também são possíveis. Para que esses recursos alcancem destinos que só têm IPv4, usa-se **DNS64** (no Resolver) com **NAT64** (no NAT Gateway).
- **Internet Gateway:** atende IPv4 e IPv6. Em uma subnet pública dual-stack, a route table tem `0.0.0.0/0 → IGW` e `::/0 → IGW`.
- **Egress-Only Internet Gateway:** o equivalente ao NAT para IPv6. Ele permite que a instância **inicie** conexões IPv6 com a internet e receba as respostas, mas **bloqueia conexões iniciadas de fora**. É stateful, gerenciado e sem custo por hora. A subnet privada usa `::/0 → egress-only IGW`.

![Diagrama VPC - IPv6 dual-stack com Egress-only Internet Gateway](./img/amazon-vpc/amazon-vpc-05.png)

> **Obs:** um cenário clássico: "não é possível lançar instâncias em uma subnet dual-stack". O problema é falta de **IPv4** livre na subnet (o IPv6 de uma `/64` nunca acaba). A solução é adicionar um **CIDR IPv4** à VPC e criar uma nova subnet.

[↑ Índice](#índice)

### Segurança: security groups e NACLs

Um **firewall** é um filtro que decide quais pacotes passam, com base em regras sobre **origem, destino, protocolo e porta**. A VPC tem dois firewalls, em níveis diferentes:

- o **security group (SG)**, ligado a cada **interface de rede** (a "porta do apartamento");
- a **Network ACL (NACL)**, na **fronteira da subnet** (a "portaria do prédio").

O tráfego que entra em uma subnet passa primeiro pela NACL e depois pelo security group do recurso. A diferença mais importante entre os dois é que o SG é **stateful** e a NACL é **stateless**:

![Diagrama VPC - Security group (stateful) e NACL (stateless)](./img/amazon-vpc/amazon-vpc-06.png)

**Security groups**

- Associados à **ENI** de cada recurso: EC2, RDS, ElastiCache, Lambda na VPC, load balancers, interface endpoints. Uma ENI aceita até 5 SGs por padrão (ajustável até 16).
- Só têm regras **allow**. Tudo o que não for permitido é negado, e por isso **não dá para "bloquear um IP" com security group**.
- **Stateful:** se a entrada foi permitida, a resposta sai, sem regra de saída (e vice-versa).
- **Padrão:** nenhuma entrada permitida e **toda saída permitida**.
- Todas as regras são avaliadas juntas (não há ordem), e as mudanças valem imediatamente.
- A origem de uma regra pode ser:
  - um **CIDR** (`203.0.113.0/24`, `0.0.0.0/0`);
  - **outro security group**: "aceite tráfego na porta 5432 de quem tem o SG da aplicação". É o padrão em **camadas** (SG do ALB → SG da aplicação → SG do banco), que continua válido quando as instâncias mudam de IP. Funciona também com VPCs conectadas por **peering** e por **Transit Gateway** (na mesma Region);
  - uma **prefix list**: um conjunto nomeado de CIDRs. Há as **gerenciadas pela AWS**, como a do CloudFront (`com.amazonaws.global.cloudfront.origin-facing`), usada para aceitar tráfego **só do CloudFront** em um ALB.

**Network ACLs**

- Associadas à **subnet**. Cada subnet tem **exatamente uma** NACL (a *default* da VPC, se nenhuma for escolhida), e uma NACL pode servir várias subnets.
- Têm regras **allow e deny**, **numeradas**, avaliadas da menor para a maior. A **primeira que casar decide**, e a regra final `*` nega tudo.
- **Stateless:** a resposta é avaliada como um pacote novo. Para um servidor web, além de permitir a **entrada** na porta 443, é preciso permitir a **saída** para as **portas efêmeras** (`1024-65535`) dos clientes. O mesmo vale ao contrário: para a instância acessar a internet, a NACL precisa permitir a **entrada** das respostas nas portas efêmeras.
- A **NACL default** permite tudo. Uma **NACL nova** (custom) **nega tudo** até você adicionar regras.
- **Uso típico:** **bloquear** IPs ou faixas específicas (o SG não consegue) e criar uma barreira por subnet, como camada extra de defesa.

| | Security group | NACL |
|---|---|---|
| Nível | Interface de rede (ENI) | Subnet |
| Regras | Só **allow** | **Allow e deny** |
| Estado | **Stateful** (resposta automática) | **Stateless** (regra para a volta) |
| Avaliação | Todas as regras juntas | Em ordem numérica; a primeira que casa decide |
| Referência a outro SG | Sim | Não (só CIDRs) |
| Padrão | Entrada negada, saída liberada | Default: tudo liberado; custom: tudo negado |

[↑ Índice](#índice)

### Acesso administrativo: bastion host e alternativas

Instâncias em subnets privadas não têm IP público. Então como o time de operações faz SSH ou RDP nelas? A resposta tradicional é o **bastion host**, mas a AWS recomenda alternativas que **não abrem nenhuma porta** para a internet:

![Diagrama VPC - Bastion host, Session Manager e EC2 Instance Connect Endpoint](./img/amazon-vpc/amazon-vpc-07.png)

- **Bastion host (*jump box*):** uma EC2 em subnet pública, com SG que aceita a porta 22 **só do IP corporativo**. As instâncias privadas aceitam a porta 22 **só do SG do bastion**. Funciona, mas mantém uma porta exposta, exige gerenciar chaves SSH e é mais uma instância para manter e proteger.
- **Session Manager (Systems Manager):** o **SSM Agent** na instância abre uma conexão **de saída** (HTTPS 443) com o Systems Manager, por NAT Gateway ou por interface endpoints (`ssm`, `ssmmessages`, `ec2messages`). O administrador abre a sessão pelo console ou pela CLI, com permissão **IAM**.
  - nenhuma porta de entrada, nenhum IP público e nenhuma chave SSH;
  - as sessões podem ser **registradas** em S3 e CloudWatch Logs, e as chamadas ficam no CloudTrail;
  - também faz *port forwarding* (ex: acessar um RDS privado a partir do notebook).
- **EC2 Instance Connect Endpoint (EIC Endpoint):** um endpoint criado na subnet privada que permite **SSH ou RDP** para instâncias sem IP público, por um túnel autorizado por **IAM**, sem bastion. O SG da instância aceita a porta 22 só do SG do endpoint.

[↑ Índice](#índice)

### DNS na VPC

Toda VPC tem um servidor DNS fornecido pela AWS: o **Route 53 Resolver** (também chamado de **AmazonProvidedDNS**). Ele responde no endereço **base da VPC + 2** (ex: `10.0.0.2`) e em `169.254.169.253`, e as instâncias o recebem automaticamente.

![Diagrama VPC - Resolução de nomes na VPC](./img/amazon-vpc/amazon-vpc-08.png)

- **O que ele resolve:**
  - **private hosted zones** do Route 53 associadas à VPC (nomes internos, como `db.interno.exemplo`);
  - nomes de recursos da AWS (endpoints de RDS, load balancers, VPC endpoints com *private DNS*);
  - **nomes públicos** da internet, por resolução recursiva;
  - com **Resolver rules** e **outbound endpoints**, encaminha domínios específicos (ex: `corp.local`) para o DNS on-premises. Ver [DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido).
- **Atributos da VPC:**
  - **`enableDnsSupport`** (ligado por padrão): habilita o Resolver na VPC;
  - **`enableDnsHostnames`** (desligado por padrão em VPCs criadas por você; ligado na default VPC): cria nomes DNS para as instâncias;
  - **private hosted zones** e o **private DNS** dos interface endpoints exigem **os dois ligados**. Esse é um motivo frequente de "o nome não resolve".
- **Nomes das instâncias:** cada instância recebe um nome privado (ex: `ip-10-0-2-15.ec2.internal`) e, com IP público e `enableDnsHostnames`, um nome público. Consultado **de dentro da VPC**, o nome público resolve para o **IP privado**, o que mantém o tráfego interno.
- **DHCP option set:** define o **nome de domínio** e os **servidores DNS** entregues às instâncias. O padrão é o AmazonProvidedDNS; é possível apontar para servidores próprios (ex: o DNS de um Active Directory).

[↑ Índice](#índice)

### ENI, Elastic IP e BYOIP

- **ENI (*Elastic Network Interface*):** a placa de rede virtual. Cada ENI tem:
  - um **IP privado primário**, IPs privados secundários opcionais e, para cada IP privado, um IP público ou Elastic IP;
  - endereços IPv6, um **MAC address** e os **security groups**.
  - Ela fica presa a **uma subnet**, e portanto a **uma AZ**.
  - Pode ser criada separadamente e **movida para outra instância** da mesma AZ. Isso permite um **failover** que preserva IP e MAC, útil para softwares com licença atrelada ao MAC. Uma instância com várias ENIs fica em várias subnets (ex: uma rede só de gerenciamento).
  - Muitos serviços criam ENIs nas suas subnets (Lambda na VPC, tasks ECS no modo `awsvpc`, RDS, interface endpoints). É por isso que eles **consomem IPs** da subnet e obedecem a security groups.
- **Elastic IP (EIP):** um **IPv4 público estático** que pertence à sua conta, em uma Region, até você liberá-lo.
  - Pode ser **remapeado** para outra instância em segundos, uma forma simples (e legada) de failover;
  - a cota é de 5 por Region (ajustável), e o EIP é cobrado o tempo todo, em uso ou não;
  - em arquiteturas modernas, prefira não expor instâncias: use um **load balancer** e DNS. Quando o cliente exige **IP fixo** para *allowlist*, use **NLB com um Elastic IP por AZ** ou **Global Accelerator** (dois IPs anycast estáticos).
- **BYOIP (*Bring Your Own IP*):** trazer para a AWS um bloco de **IPs públicos que a empresa já possui**.
  - Os blocos são IPv4 de no mínimo `/24` ou IPv6 `/48` para anúncio na internet. A posse é comprovada por um registro **ROA** no registro regional de internet;
  - o caso de uso é **migrar sem trocar IPs**: manter a **reputação** dos endereços (ex: servidores de e-mail) e as **allowlists** de clientes e parceiros;
  - os IPs podem ser usados como Elastic IPs, em NLBs e no Global Accelerator.

[↑ Índice](#índice)

### VPC Block Public Access

Em uma empresa com dezenas de contas, basta alguém anexar um Internet Gateway e abrir um security group para expor um recurso. O **VPC Block Public Access (BPA)** é uma trava **acima** das route tables, dos SGs e das NACLs:

- bloqueia, por **conta e Region**, o tráfego da internet que passa pelo **Internet Gateway** e pelo **Egress-Only IGW**;
- tem dois modos:
  - **bidirecional:** bloqueia entrada e saída;
  - **somente entrada (*ingress-only*):** bloqueia conexões vindas da internet, mas permite a **saída** por NAT Gateway e Egress-Only IGW;
- admite **exclusões** por VPC ou subnet (ex: a subnet de uma egress VPC centralizada ou de um load balancer público aprovado);
- não afeta tráfego privado (peering, Transit Gateway, VPN, Direct Connect, endpoints);
- pode ser imposto a toda a organização com as **declarative policies** do AWS Organizations.

> **Obs:** antes do BPA, a resposta para "impedir que contas criem acesso à internet" era uma **SCP** negando ações como `ec2:AttachInternetGateway` e `ec2:CreateInternetGateway`. As duas abordagens aparecem nas questões: a SCP impede a **criação**, e o BPA bloqueia o **tráfego** mesmo que o IGW exista.

[↑ Índice](#índice)

### Planejamento de endereços: VPC IPAM

Com poucas VPCs, uma planilha de IPs resolve. Com dezenas de contas criando VPCs, cedo ou tarde dois times escolhem o mesmo `10.0.0.0/16`, e o problema só aparece quando alguém tenta conectar as duas redes. O **Amazon VPC IP Address Manager (IPAM)** centraliza o planejamento, a alocação e o monitoramento dos endereços:

![Diagrama VPC - Hierarquia de pools do VPC IPAM](./img/amazon-vpc/amazon-vpc-09.png)

- **Pools hierárquicos:** um pool de nível superior (ex: `10.0.0.0/8`) é dividido em pools **regionais** e, dentro deles, por **ambiente** ou unidade de negócio.
- **Integração com o AWS Organizations:** o IPAM é administrado por uma conta de rede (**delegated administrator**), e os pools são **compartilhados via RAM** com OUs ou contas.
- **Regras de alocação:** tamanho mínimo, máximo e padrão do CIDR, tags obrigatórias e Region permitida. Ao criar a VPC, a conta pede um CIDR ao pool e recebe um bloco **livre**, o que **impede sobreposição** desde a origem.
- **Monitoramento:** detecta CIDRs **sobrepostos**, VPCs **fora de conformidade** (criadas sem usar o pool) e o uso de cada pool. Também guarda o **histórico** de quem usou cada IP, útil em investigações de segurança.
- Também gerencia **IPs públicos**: blocos BYOIP, blocos IPv4 contíguos da Amazon e a análise de uso dos IPv4 públicos (que são cobrados).

[↑ Índice](#índice)

### CIDRs sobrepostos

Fusões, aquisições e times que usaram o mesmo CIDR "padrão" criam redes **sobrepostas**. Elas não podem ser ligadas por roteamento comum: o **VPC peering** não aceita CIDRs sobrepostos, e um Transit Gateway não sabe para qual VPC mandar um pacote para `10.0.1.30` se as duas têm esse endereço. As saídas, da mais definitiva para a mais pontual:

- **Re-endereçar (*re-IP*):** migrar uma das redes para uma faixa nova. Resolve de vez, mas é caro e demorado.
- **Private NAT Gateway + CIDR secundário roteável:** cada VPC ganha um **CIDR secundário pequeno e único** (ex: `100.64.x.x`), e só ele é anunciado ao Transit Gateway. Do lado consumidor, um **Private NAT Gateway** troca a origem pelo seu IP roteável. Do lado provedor, um **ALB ou NLB interno** na subnet roteável recebe o tráfego e o entrega aos destinos. Para que o lado provedor também inicie conexões, o mesmo desenho precisa ser espelhado.
- **AWS PrivateLink:** o provedor expõe **um serviço** atrás de um NLB, e o consumidor o acessa por uma ENI com IP da **sua própria** VPC. A sobreposição não importa, mas o acesso é **unidirecional** e por serviço. Ver [VPC Endpoints e AWS PrivateLink](#vpc-endpoints-e-aws-privatelink).
- **Amazon VPC Lattice:** conecta **serviços** entre VPCs e contas na camada de aplicação, também sem se importar com sobreposição. Ver [Amazon VPC Lattice](#amazon-vpc-lattice).

![Diagrama VPC - CIDRs sobrepostos com Private NAT Gateway e Transit Gateway](./img/amazon-vpc/amazon-vpc-10.png)

[↑ Índice](#índice)

### Dicas para a prova

- "Instância **privada** precisa baixar atualizações da internet **sem ser acessível**" → **NAT Gateway** em subnet pública + rota `0.0.0.0/0 → NAT` na subnet privada.
- "NAT Gateway **altamente disponível**" → **um NAT Gateway por AZ**, cada subnet privada apontando para o NAT da sua AZ.
- "**Custo alto de NAT Gateway**" com tráfego para S3 ou DynamoDB → **gateway endpoint** (gratuito).
- "Subnet **pública**" = route table com `0.0.0.0/0 → Internet Gateway`. Uma instância nela **sem IP público** continua inacessível.
- "Instância com IP público não acessível" → verificar, nesta ordem: rota para o IGW, IP público/EIP, **security group**, **NACL** (inclusive a regra de **saída** para portas efêmeras).
- "**Bloquear um IP** ou uma faixa específica" → **NACL** com regra **deny** (security group só tem allow).
- "Permitir tráfego só do **ALB** / só da camada de aplicação" → security group referenciando **outro security group**.
- "ALB aceitar tráfego **só do CloudFront**" → **managed prefix list** do CloudFront no security group.
- "Respostas bloqueadas depois de criar uma NACL" → falta liberar as **portas efêmeras** (`1024-65535`), porque a NACL é **stateless**.
- "**IPv6** com saída para a internet, mas sem entrada" → **Egress-Only Internet Gateway** (NAT não existe para IPv6).
- "Não é possível lançar instâncias em subnet dual-stack" → falta **IPv4** livre: adicionar CIDR IPv4 e criar nova subnet.
- "Acesso administrativo a instâncias privadas **sem abrir portas**, sem bastion e com auditoria" → **Session Manager**. "SSH/RDP sem IP público e sem agente" → **EC2 Instance Connect Endpoint**.
- "Lambda na VPC **perdeu acesso à internet**" → colocar a função em subnets **privadas** com rota para um **NAT Gateway** (ou usar VPC endpoints para serviços AWS).
- "Private hosted zone ou private DNS do endpoint **não resolve**" → ligar **`enableDnsSupport`** e **`enableDnsHostnames`**.
- "Cliente exige **IP fixo** para allowlist" → **NLB com Elastic IP** ou **Global Accelerator**. "Manter os IPs públicos da empresa na migração" → **BYOIP**.
- "Failover preservando IP privado e MAC" → mover a **ENI** para uma instância reserva na mesma AZ.
- "Impedir, na organização inteira, que VPCs fiquem expostas à internet" → **VPC Block Public Access** (declarative policies) ou **SCP** negando a criação e o anexo de IGWs.
- "Evitar CIDRs **sobrepostos** entre dezenas de contas" → **VPC IPAM** com pools compartilhados via RAM.
- "Conectar redes com **CIDRs sobrepostos**" → **Private NAT Gateway** + CIDR secundário roteável + Transit Gateway; ou **PrivateLink** / **VPC Lattice** para expor serviços específicos.
- "VPC **sem espaço** de IPs" → adicionar **CIDR secundário** (o primário não muda).

[↑ Índice](#índice)

## VPC Peering

### Contexto: conectar redes isoladas

Uma VPC é, por definição, **isolada**: nada entra nem sai dela sem um caminho configurado. Isso é ótimo para segurança, mas na prática as empresas têm **muitas** VPCs. Há uma por ambiente (produção, homologação), uma por sistema ou time e, numa estrutura multi-conta com AWS Organizations, várias por conta. Cedo ou tarde, uma precisa falar com a outra: a aplicação de **Pedidos** consulta o banco de **Pagamentos**, ou uma VPC de **serviços compartilhados** (Active Directory, ferramentas de monitoramento) atende todas as demais.

Sem uma conexão privada, as opções são ruins:

- **Pela internet:** os dois lados precisam de IP público e Internet Gateway, os servidores ficam expostos e o tráfego atravessa a internet.
- **Por uma VPN entre as VPCs:** funciona, mas exige instâncias ou appliances de VPN para manter, com limite de banda e risco de virar ponto único de falha.

O que se quer é o mesmo efeito de **ligar um cabo entre duas redes privadas**: os servidores conversam pelos **IPs privados**, como se estivessem na mesma rede, sem passar pela internet. É exatamente isso que o VPC Peering faz.

![Diagrama VPC Peering - Comunicação pela internet vs. VPC Peering](./img/vpc-peering/vpc-peering-01.png)

[↑ Índice](#índice)

### O que é o VPC Peering

- **Conexão privada entre exatamente duas VPCs** (uma relação **1:1**). Depois de configurada, os recursos das duas VPCs se comunicam por **IP privado**, IPv4 e IPv6.
- **Entre contas e entre Regions:** funciona entre VPCs da mesma conta, de **contas diferentes** (inclusive de organizações diferentes) e de **Regions diferentes** (*inter-region peering*).
- **Não é um gateway nem uma VPN:** a AWS implementa o peering na própria infraestrutura de rede das VPCs. Por isso ele **não tem ponto único de falha** nem **gargalo de banda**: a banda é a mesma do tráfego dentro de uma VPC.
- **Fica na rede da AWS:** o tráfego nunca passa pela internet. No peering entre Regions, ele segue pelo backbone da AWS e é **criptografado**.
- **Exige CIDRs que não se sobreponham:** as duas VPCs não podem ter **nenhum** endereço em comum, contando também os CIDRs secundários.
- **Não é transitivo:** se A tem peering com B e B com C, A **não** fala com C passando por B. Ver [configurações inválidas](#configurações-inválidas-sobreposição-transitividade-e-edge-to-edge).
- **Um só peering entre o mesmo par de VPCs.** O limite padrão é de **50 peerings ativos por VPC**, ajustável até 125.

[↑ Índice](#índice)

### Como configurar: pedido, rotas, security groups e DNS

Criar o peering é só o primeiro passo. Para o tráfego realmente passar, as **duas** VPCs precisam ser ajustadas:

![Diagrama VPC Peering - Pedido, aceite, rotas e security groups entre duas contas](./img/vpc-peering/vpc-peering-02.png)

- **Pedido e aceite:**
  - a VPC que inicia é a **requester**, e a outra é a **accepter**;
  - o dono da VPC accepter precisa **aceitar** o pedido, mesmo quando as duas VPCs são da mesma conta. Um pedido não aceito **expira em 7 dias**;
  - qualquer um dos lados pode **excluir** o peering depois.
- **Rotas nos dois lados:** cada route table que deve usar o peering precisa de uma rota com o **CIDR da outra VPC** como destino e a peering connection (`pcx-…`) como target.
  - Isso permite **limitar** o alcance: se só a subnet da aplicação tiver a rota, só ela fala com a outra VPC.
  - A rota pode apontar para um bloco **menor** que a VPC inteira (ex: só a subnet do banco, `10.1.2.0/24`).
  - Peering criado sem rota é o erro clássico de "o peering está ativo, mas nada se comunica".
- **Security groups e NACLs:** continuam valendo. O banco na VPC B precisa permitir a entrada vinda da VPC A.
  - **Na mesma Region**, o SG pode referenciar o **security group** do outro lado, inclusive de outra conta (`111111111111/sg-0abc`);
  - **entre Regions**, essa referência não é suportada, e a regra precisa usar o **CIDR** da outra VPC.
- **DNS:**
  - por padrão, o nome DNS **público** de uma instância de B, consultado de A, resolve para o **IP público**, e o tráfego tentaria sair pela internet. A opção **DNS resolution** do peering faz esse nome resolver para o **IP privado**. Ela exige `enableDnsSupport` e `enableDnsHostnames` ligados nas duas VPCs;
  - para que A resolva os nomes de uma **private hosted zone** de B, a zona precisa ser **associada** também à VPC A (entre contas, com uma autorização de associação). Ver [DNS na VPC](#dns-na-vpc).

[↑ Índice](#índice)

### Configurações inválidas: sobreposição, transitividade e edge-to-edge

Três regras eliminam muitas alternativas nas questões:

![Diagrama VPC Peering - Configurações inválidas](./img/vpc-peering/vpc-peering-03.png)

- **① CIDRs sobrepostos:** o peering **não pode ser criado** se as VPCs tiverem qualquer endereço em comum. O roteador não saberia se `10.0.1.5` é um endereço local ou do outro lado. As saídas estão em [CIDRs sobrepostos](#cidrs-sobrepostos).
- **② Sem roteamento transitivo:** o peering liga **duas** VPCs e mais nada. Com A–B e B–C, o tráfego de A **não atravessa** B para chegar a C. Para A falar com C, é preciso um **peering direto** A–C ou um **Transit Gateway**.
- **③ Sem *edge-to-edge routing*:** A só alcança os **recursos** de B, nunca as "bordas" de B. A **não pode**:
  - sair para a internet pelo **Internet Gateway** ou pelo **NAT Gateway** de B;
  - chegar ao on-premises pela **VPN** ou pelo **Direct Connect** de B;
  - usar o **gateway endpoint** (S3 ou DynamoDB) de B.
  
  Já os **interface endpoints** de B **podem** ser usados por A, porque são ENIs com IP privado dentro de B. Um caso comum é centralizar endpoints em uma VPC compartilhada.

> **Obs:** a regra de edge-to-edge vale para o **roteamento**. Se A envia tráfego **explicitamente** para o IP privado de um **proxy** em B (ex: um proxy HTTP), o tráfego chega ao proxy normalmente, e é o proxy que acessa a internet. Esse é um contorno possível, mas na prova a resposta para "saída centralizada para a internet" costuma ser **Transit Gateway** com uma egress VPC.

[↑ Índice](#índice)

### Longest prefix match: rotas mais específicas

A restrição de sobreposição vale entre as **duas VPCs de cada peering**, não entre todas as VPCs envolvidas. Uma VPC A (`172.31.0.0/16`) pode ter peering com B **e** com C mesmo que **B e C usem o mesmo CIDR** (`10.0.0.0/16`), já que nenhuma das duas se sobrepõe a A. Surge então um problema de roteamento em A: para onde vai um pacote para `10.0.1.50`?

A resposta é a regra do **longest prefix match** (ver [Contexto: roteamento](#contexto-roteamento-gateways-e-nat)): quando várias rotas servem, vence a **mais específica**. Com uma rota `/16` para C e uma rota `/24` para uma subnet de B, a route table de A decide o destino sem ambiguidade:

![Diagrama VPC Peering - Longest prefix match com VPCs de CIDR repetido](./img/vpc-peering/vpc-peering-04.png)

- O preço é que a faixa coberta pela rota mais específica (`10.0.1.0/24`) fica **inalcançável** em C a partir de A.
- A alternativa é ter **route tables diferentes por subnet** em A: as subnets que falam com B têm rota só para B, e as que falam com C têm rota só para C.
- Na prova, esse cenário testa se você sabe que **a rota mais específica vence** e que o peering **só proíbe sobreposição entre as duas VPCs do par**.

[↑ Índice](#índice)

### Custo, desempenho e limites

- **Sem custo por hora:** a peering connection em si é gratuita. Paga-se apenas a **transferência de dados**:
  - **dentro da mesma AZ:** gratuita;
  - **entre AZs da mesma Region:** a mesma tarifa do tráfego entre AZs, cobrada nos dois sentidos;
  - **entre Regions:** a tarifa de transferência entre Regions.
- **Sem custo de processamento:** diferente do Transit Gateway e do PrivateLink, que cobram **por GB processado**. Por isso o peering é a opção **mais barata** para grandes volumes entre duas VPCs.
- **Desempenho:** sem gargalo e com a menor latência possível entre VPCs, porque não há nenhum salto extra no caminho.
  - Dentro da Region, aceita **jumbo frames** (pacotes de até 9.001 bytes, que reduzem a sobrecarga em transferências grandes);
  - entre Regions, o limite é de 1.500 bytes.
- **Gerenciamento:** cada peering é uma conexão separada, com rotas nos dois lados. Com muitas VPCs, o número de conexões cresce rápido (ver a seção seguinte).

[↑ Índice](#índice)

### VPC Peering vs. alternativas

O peering é simples e barato para **poucas** VPCs. Para conectar **todas com todas**, é preciso uma **malha completa** (*full mesh*), e o número de conexões cresce com o quadrado do número de VPCs: **n(n−1)/2**. Com 10 VPCs são 45 peerings, cada um com rotas e regras para manter. Daí a mudança para um modelo **hub-and-spoke** com o Transit Gateway:

![Diagrama VPC Peering - Malha completa de peerings vs. Transit Gateway](./img/vpc-peering/vpc-peering-05.png)

| | VPC Peering | Transit Gateway | PrivateLink | VPC Sharing |
|---|---|---|---|---|
| O que conecta | **Duas VPCs** inteiras | **Muitas VPCs**, VPN e Direct Connect | **Um serviço** (atrás de um NLB) | Várias **contas** na mesma VPC |
| Transitivo | Não | **Sim** | Não se aplica | Não se aplica |
| CIDRs sobrepostos | Não | Não (sem NAT) | **Sim** | Não se aplica |
| Direção | Bidirecional | Bidirecional | **Unidirecional** (consumidor → serviço) | Não se aplica (mesma rede) |
| Custo | Só transferência de dados (grátis na mesma AZ) | Por attachment-hora + por GB | Por endpoint-hora + por GB | Sem custo extra |
| Melhor para | Poucas VPCs, alto volume, menor custo e latência | Dezenas ou centenas de VPCs, rede híbrida, roteamento central | Expor um serviço a outras VPCs ou contas, SaaS | Time de rede central com contas separadas por aplicação |

- É comum **combinar**: Transit Gateway para a conectividade geral e um **peering direto** entre duas VPCs com muito tráfego (ex: aplicação e data lake), para economizar o custo por GB do Transit Gateway.
- Ver também: [AWS Transit Gateway](#aws-transit-gateway), [VPC Endpoints e AWS PrivateLink](#vpc-endpoints-e-aws-privatelink), [Amazon VPC Lattice](#amazon-vpc-lattice) e [VPC Sharing](identity-and-federation.md#vpc-sharing).

[↑ Índice](#índice)

### Dicas para a prova

- "Conectar **duas** VPCs (mesma conta, outra conta ou outra Region) por IP privado, com **menor custo**" → **VPC Peering**.
- "Peering **ativo**, mas as instâncias não se comunicam" → faltam **rotas** para o CIDR do outro lado (nas **duas** VPCs) ou regras de **security group/NACL**.
- "VPCs com o **mesmo CIDR**" → peering **não é possível**. Use PrivateLink, VPC Lattice, Private NAT Gateway ou re-endereçamento.
- "A tem peering com B, B com C, e A precisa falar com C" → peering **direto** A–C ou **Transit Gateway**. O peering **não é transitivo**.
- "VPC sem IGW precisa sair para a internet pelo NAT de outra VPC via peering" → **não funciona** (sem edge-to-edge). Use NAT próprio ou **egress VPC centralizada com Transit Gateway**.
- "Acessar o on-premises pela VPN ou Direct Connect de outra VPC via peering" → **não funciona**. Use **Transit Gateway** (ou Direct Connect Gateway).
- "Usar o **gateway endpoint** de S3 de outra VPC" → **não funciona**. Crie o gateway endpoint em cada VPC, ou use **interface endpoints**, que podem ser acessados pelo peering.
- "Security group referenciando o SG da VPC peered" → só na **mesma Region**. Entre Regions, use o **CIDR**.
- "Nome DNS da instância da outra VPC resolve para IP **público**" → habilitar **DNS resolution** no peering.
- "Dezenas de VPCs precisam se comunicar entre si e com o on-premises" → **Transit Gateway**, não malha de peerings.
- "Grande volume de dados entre **duas** VPCs que já estão no Transit Gateway e o custo de processamento está alto" → adicionar um **peering direto** entre elas.
- "VPC A com peering para B e C, que têm CIDRs iguais" → rotas **mais específicas** (longest prefix match) ou route tables diferentes por subnet.

[↑ Índice](#índice)

## AWS Transit Gateway

### Contexto: topologia hub-and-spoke

Na seção de [VPC Peering](#vpc-peering-vs-alternativas) vimos que conectar VPCs **par a par** funciona bem com poucas redes, mas cresce rápido demais: com *n* VPCs, uma malha completa precisa de **n(n−1)/2** conexões. A rede híbrida piora a conta, porque o peering não deixa uma VPC usar a VPN de outra (sem *edge-to-edge*). Então **cada VPC** precisaria da sua própria VPN ou conexão com o data center.

Redes grandes resolvem isso com uma **topologia hub-and-spoke** ("cubo e raios", como uma roda de bicicleta):

- **Hub (cubo):** um ponto central de roteamento, ao qual todas as redes se conectam.
- **Spokes (raios):** as redes da ponta (VPCs, data centers, filiais). Cada uma tem **uma única conexão**, com o hub.
- O hub faz **roteamento transitivo**: o tráfego de um spoke para outro passa por ele. Adicionar uma rede nova exige **uma** conexão, não uma para cada rede existente.

A analogia é a de uma companhia aérea: em vez de voos diretos entre todas as cidades, os voos passam por um **aeroporto central** (o hub), e de lá seguem para qualquer destino.

![Diagrama Transit Gateway - Conexões ponto a ponto vs. hub-and-spoke](./img/aws-transit-gateway/aws-transit-gateway-01.png)

O **AWS Transit Gateway** é esse hub, gerenciado pela AWS: um **roteador regional** ao qual se conectam VPCs, VPNs, Direct Connect e outros Transit Gateways.

[↑ Índice](#índice)

### O que é o Transit Gateway

- **Roteador virtual regional e gerenciado:** é altamente disponível e escala sozinho, sem instâncias ou appliances para manter.
- **Attachment:** cada conexão de uma rede com o Transit Gateway é um **attachment**. Os tipos são:

  | Attachment | O que conecta |
  |---|---|
  | **VPC** | Uma VPC da mesma Region (de qualquer conta, via RAM) |
  | **Site-to-Site VPN** | Um data center ou filial, por VPN IPsec pela internet |
  | **Direct Connect Gateway** | Um data center, pela conexão dedicada do Direct Connect (via *transit VIF*) |
  | **Peering** | Outro Transit Gateway, em outra Region ou na mesma |
  | **Connect** | Appliances de **SD-WAN** (software de rede de filiais), por túneis GRE com BGP |

- **Roteamento transitivo:** qualquer attachment pode falar com qualquer outro, se as **route tables** do Transit Gateway permitirem. É o oposto do peering.
- **Escala:** milhares de attachments por Transit Gateway e até **100 Gbps** por attachment de VPC.
- **Recursos adicionais:**
  - **referência a security groups** entre VPCs ligadas ao mesmo Transit Gateway (na mesma Region);
  - **suporte a DNS** (nomes públicos resolvem para IPs privados entre as VPCs);
  - **multicast** (um pacote entregue a vários destinos, usado por sistemas financeiros e de mídia).

![Diagrama Transit Gateway - Tipos de attachment](./img/aws-transit-gateway/aws-transit-gateway-02.png)

[↑ Índice](#índice)

### Attachments de VPC: como o tráfego entra e sai

Ao conectar uma VPC, o Transit Gateway cria uma **interface de rede (ENI)** em uma subnet **de cada AZ** escolhida. É por essas ENIs que o tráfego entra e sai da VPC.

![Diagrama Transit Gateway - Attachment de VPC e os dois níveis de roteamento](./img/aws-transit-gateway/aws-transit-gateway-03.png)

- **Uma subnet por AZ:** o Transit Gateway só alcança recursos nas AZs onde o attachment tem subnet. Esquecer uma AZ deixa os recursos dela sem conectividade.
- **Subnets dedicadas:** a prática recomendada é usar subnets pequenas (`/28`) **só para o attachment**, sem outros recursos. Assim, a route table e a NACL dessas subnets podem ser diferentes das subnets de aplicação (útil em arquiteturas de inspeção).
- **Dois níveis de roteamento:**
  - a **route table da subnet** (na VPC) precisa de uma rota para o Transit Gateway. É comum usar um bloco amplo, como `10.0.0.0/8 → tgw`, que cobre todas as outras VPCs da empresa;
  - a **route table do Transit Gateway** decide para **qual attachment** o tráfego segue.
  - Faltar qualquer um dos dois lados é o erro clássico de "o attachment está ativo, mas não há comunicação", o mesmo do peering.
- **Appliance mode:** quando o tráfego passa por um firewall ou outro appliance **stateful** em uma VPC de inspeção, o **appliance mode** faz a ida e a volta de cada conexão usarem a **mesma AZ** (e, portanto, o mesmo appliance). Sem ele, a resposta pode chegar a outro appliance, que a descarta por não conhecer a conexão. Ver [Inspeção e egress centralizados](#inspeção-e-egress-centralizados).

[↑ Índice](#índice)

### Route tables e segmentação

O Transit Gateway tem **route tables próprias**, separadas das route tables das VPCs. Elas permitem **segmentar** a rede: decidir quais redes podem falar com quais, mesmo estando todas ligadas ao mesmo hub. Dois conceitos fazem isso:

- **Associação:** cada attachment é associado a **exatamente uma** route table. É ela que decide para onde vai o tráfego que **chega** daquele attachment.
- **Propagação:** um attachment pode **propagar** (anunciar automaticamente) seus CIDRs em **uma ou mais** route tables. Para VPN e Direct Connect, as rotas aprendidas por **BGP** também são propagadas.
- **Rotas estáticas:** podem ser adicionadas manualmente (ex: `0.0.0.0/0 → attachment da egress VPC`).
- **Rotas *blackhole*:** descartam o tráfego para um destino. Servem para bloquear explicitamente um caminho.
- **Padrão:** o Transit Gateway vem com uma **route table default**, com associação e propagação automáticas. Resultado: **todos falam com todos**. Para segmentar, desligue esse comportamento e crie route tables por segmento.

Um exemplo clássico: produção e desenvolvimento **isolados entre si**, mas os dois com acesso aos **serviços compartilhados** (Active Directory, monitoramento, repositórios):

![Diagrama Transit Gateway - Segmentação com route tables](./img/aws-transit-gateway/aws-transit-gateway-04.png)

> **Obs:** a segmentação no Transit Gateway é de **roteamento**: se não há rota, não há caminho. Ela complementa (não substitui) security groups e NACLs, que continuam filtrando o tráfego dentro de cada VPC.

[↑ Índice](#índice)

### Compartilhamento via RAM e arquiteturas multi-conta

Em uma organização com dezenas de contas, o padrão é ter uma **conta de rede** (*network account*), administrada pelo time de rede, que é dona do Transit Gateway. As outras contas apenas **conectam** suas VPCs a ele:

![Diagrama Transit Gateway - Compartilhamento via RAM em uma organização](./img/aws-transit-gateway/aws-transit-gateway-05.png)

- O Transit Gateway é compartilhado pelo **AWS Resource Access Manager (RAM)** com a **organização inteira**, com **OUs** ou com contas específicas.
- Cada conta cria o **attachment** da sua VPC. A conta de rede **aceita** o attachment (ou habilita o *auto-accept*) e decide em quais route tables ele é associado e propagado.
- As contas participantes **não** alteram as route tables do Transit Gateway. O controle da conectividade fica **centralizado** no time de rede, e os times de aplicação mantêm autonomia sobre as suas VPCs.

**Egress centralizado:** um uso muito comum do Transit Gateway é concentrar a **saída para a internet** em uma única **egress VPC**, com os NAT Gateways. As VPCs de aplicação ficam sem Internet Gateway nem NAT:

![Diagrama Transit Gateway - Egress centralizado com NAT Gateway em uma egress VPC](./img/aws-transit-gateway/aws-transit-gateway-06.png)

- Economiza NAT Gateways (um por AZ na egress VPC, em vez de um por AZ em cada VPC) e centraliza o controle da saída (ex: um firewall na egress VPC).
- Custo extra: cada GB que passa pelo Transit Gateway é cobrado. Com volumes muito altos, o NAT por VPC pode sair mais barato.
- Se o objetivo for **impedir** que as VPCs saiam para a internet por conta própria, combine com [VPC Block Public Access](#vpc-block-public-access) ou com uma SCP que negue a criação de Internet Gateways.

> **Ver também:** [VPC Sharing](identity-and-federation.md#vpc-sharing), para comparar compartilhar subnets com conectar VPCs.

[↑ Índice](#índice)

### Integração com Direct Connect e VPN

O Transit Gateway é o ponto natural para conectar o **data center** à AWS: uma conexão híbrida chega ao hub e, de lá, alcança todas as VPCs (o que o peering não permite).

![Diagrama Transit Gateway - Direct Connect e VPN de backup no Transit Gateway](./img/aws-transit-gateway/aws-transit-gateway-07.png)

- **Direct Connect:** uma conexão **física dedicada** (fibra) entre o data center e um ponto de presença da AWS (*Direct Connect location*). Para chegar ao Transit Gateway:
  - cria-se uma **transit VIF** (*virtual interface*, uma "conexão lógica" dentro da conexão física) até um **Direct Connect Gateway**, que é um recurso **global**;
  - o Direct Connect Gateway é **associado** ao Transit Gateway, informando os ***allowed prefixes***: os CIDRs da AWS que serão anunciados ao data center;
  - um mesmo Direct Connect Gateway pode se associar a Transit Gateways de **várias Regions**. Os detalhes ficam na seção [AWS Direct Connect](#aws-direct-connect).
- **Site-to-Site VPN:** um **VPN attachment** liga o roteador do data center (*customer gateway*) ao Transit Gateway pela internet, com **2 túneis IPsec** por conexão (redundância) e roteamento estático ou dinâmico (**BGP**).
  - Cada túnel suporta cerca de **1,25 Gbps**. Com **ECMP** (*Equal-Cost Multi-Path*: dividir o tráfego entre vários caminhos de mesmo custo), o Transit Gateway soma a banda de **várias conexões VPN**. ECMP exige BGP e só funciona no Transit Gateway (não no Virtual Private Gateway de uma VPC);
  - o **Accelerated Site-to-Site VPN** (que usa a rede do Global Accelerator para reduzir a latência) também exige o Transit Gateway.
- **Padrão de resiliência:** **Direct Connect** como caminho principal e **VPN** como **backup** barato. Com BGP, o Transit Gateway prefere o Direct Connect e muda para a VPN automaticamente se ele cair.

[↑ Índice](#índice)

### Peering inter-region e intra-region

Um Transit Gateway é **regional**. Para conectar redes em Regions diferentes, dois Transit Gateways são ligados por um **peering attachment**:

![Diagrama Transit Gateway - Peering entre Transit Gateways de Regions diferentes](./img/aws-transit-gateway/aws-transit-gateway-08.png)

- O tráfego segue pelo **backbone da AWS**, criptografado, sem passar pela internet.
- **Rotas estáticas:** o peering **não propaga rotas**. Cada lado precisa de rotas estáticas para os CIDRs da outra Region apontando para o peering attachment. Por isso, **CIDRs bem planejados** (um bloco por Region, como `10.0.0.0/12` e `10.16.0.0/12`) simplificam muito: uma única rota resume a outra Region.
- **Intra-region:** também é possível fazer peering entre dois Transit Gateways **na mesma Region**, por exemplo quando times ou unidades de negócio diferentes têm Transit Gateways próprios.
- Para uma rede **global** com muitas Regions, roteamento **dinâmico** entre elas e políticas centralizadas, a evolução é o [AWS Cloud WAN](#aws-cloud-wan).

[↑ Índice](#índice)

### Custo, limites e monitoramento

- **Custo:**
  - **por attachment, por hora** (cada VPC, VPN ou peering conectado);
  - **por GB processado** (todo tráfego que passa pelo Transit Gateway).
  - Para volumes muito altos entre **duas** VPCs, um **peering direto** entre elas (sem custo de processamento) reduz a conta. Ver [VPC Peering vs. alternativas](#vpc-peering-vs-alternativas).
- **Desempenho:** até **100 Gbps** por attachment de VPC, Direct Connect ou peering, e ~1,25 Gbps por túnel VPN (por isso o ECMP). O Transit Gateway acrescenta um **salto** no caminho, com uma latência um pouco maior que a do peering.
- **Monitoramento:**
  - **Transit Gateway Flow Logs:** registram o tráfego que passa pelo Transit Gateway, como os VPC Flow Logs;
  - **AWS Network Manager:** visão global da rede (Transit Gateways, VPNs, Direct Connect e filiais), com topologia, eventos e métricas;
  - **Route Analyzer** (no Network Manager) e **Reachability Analyzer:** verificam se existe caminho entre dois pontos e onde ele quebra.

[↑ Índice](#índice)

### Dicas para a prova

- "**Dezenas ou centenas** de VPCs precisam se comunicar entre si e com o on-premises" → **Transit Gateway** (hub-and-spoke), não malha de peerings.
- "VPCs de várias **contas** conectadas, com controle central da rede" → Transit Gateway na **conta de rede**, compartilhado via **RAM** com a organização ou OUs.
- "Isolar **produção** de **desenvolvimento**, mas os dois acessam **serviços compartilhados**" → **route tables** separadas no Transit Gateway (associação e propagação por segmento).
- "Bloquear explicitamente um destino no Transit Gateway" → rota **blackhole**.
- "Attachment ativo, mas sem comunicação" → falta rota na **route table da subnet** (para o TGW) ou na **route table do TGW**, ou a VPC não tem subnet do attachment **na AZ** do recurso.
- "Firewall stateful em VPC de inspeção descarta as respostas" → habilitar **appliance mode** no attachment da VPC de inspeção.
- "Centralizar a saída para a internet de todas as VPCs" → **egress VPC** com NAT Gateways + Transit Gateway (rota `0.0.0.0/0` para o attachment da egress VPC e **blackhole** para isolar os spokes).
- "Conectar o data center a **todas** as VPCs com uma única conexão" → **Direct Connect** (transit VIF + Direct Connect Gateway) ou **VPN** no Transit Gateway.
- "VPN com **mais de 1,25 Gbps**" → várias conexões VPN no Transit Gateway com **ECMP** (exige BGP).
- "Direct Connect com **backup** de baixo custo" → **Site-to-Site VPN** no mesmo Transit Gateway, com BGP.
- "Conectar redes em **várias Regions**" → **peering entre Transit Gateways** (rotas estáticas). "Rede global com roteamento dinâmico e políticas centralizadas" → **Cloud WAN**.
- "Integrar appliances **SD-WAN** de filiais" → **Connect attachment** (GRE + BGP).
- "Custo de processamento do Transit Gateway alto entre **duas** VPCs com muito tráfego" → **VPC peering** direto entre elas.
- "Analisar o tráfego que passa pelo hub" → **Transit Gateway Flow Logs**; "visão global da rede" → **Network Manager**.

[↑ Índice](#índice)

## AWS Cloud WAN

### Contexto: redes globais com várias regiões

<!-- TODO: limites de gerenciar muitos Transit Gateways com peering -->

[↑ Índice](#índice)

### O que é o Cloud WAN

<!-- TODO: core network, core network policy, segmentos, edge locations, attachments -->

[↑ Índice](#índice)

### Cloud WAN vs. Transit Gateway

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## VPC Endpoints e AWS PrivateLink

### Contexto: acesso privado a serviços

Quase todo serviço da AWS (S3, DynamoDB, SQS, SNS, KMS, Secrets Manager, STS...) é acessado por um **endpoint público**: um nome como `sqs.us-east-1.amazonaws.com`, que resolve para **IPs públicos**. Quem usa Lambda fora de VPC nunca percebe isso, porque a função já tem acesso a esses endereços.

Uma instância em **subnet privada**, porém, não tem IP público nem rota para a internet. Para chamar o SQS, ela precisa de um **NAT Gateway** (e de um Internet Gateway na VPC). Isso traz três problemas:

- **Custo:** todo o tráfego com o serviço passa pelo NAT, que cobra **por GB processado**. Uma aplicação que lê e grava muito no S3 pode ter um NAT caríssimo.
- **Segurança e compliance:** a VPC precisa ter um caminho para a internet, o que muitos ambientes regulados (bancos, saúde) proíbem.
- **Controle:** do ponto de vista do serviço, a requisição vem de um IP público genérico. Fica difícil dizer "este bucket só aceita acesso **desta VPC**".

Um **VPC endpoint** resolve os três: ele cria um **caminho privado** entre a VPC e o serviço, sem internet, sem NAT e sem IP público. O tráfego continua dentro da rede da AWS.

![Diagrama VPC Endpoints - Acesso a serviços da AWS via NAT vs. via endpoints](./img/vpc-endpoints/vpc-endpoints-01.png)

Existem dois tipos de endpoint, com mecanismos bem diferentes, e a mesma tecnologia dos interface endpoints (o **AWS PrivateLink**) também permite expor **os seus próprios serviços** para outras VPCs.

[↑ Índice](#índice)

### Gateway endpoints vs. Interface endpoints

![Diagrama VPC Endpoints - Gateway endpoint vs. interface endpoint](./img/vpc-endpoints/vpc-endpoints-02.png)

**Gateway endpoint**

- Existe **só para S3 e DynamoDB**.
- Funciona como um **alvo na route table**: a AWS adiciona uma rota cujo destino é a **prefix list** do serviço (o conjunto de IPs públicos do S3 ou do DynamoDB naquela Region) e cujo alvo é o endpoint. Você escolhe quais route tables (e, portanto, quais subnets) usam o endpoint.
- A aplicação não muda nada: o nome continua resolvendo para os IPs públicos do serviço, mas a **rota** leva o tráfego pelo caminho privado.
- **Gratuito**, sem security group e sem limite de banda.
- **Limitações:**
  - só atende tráfego que **nasce na própria VPC**: não funciona a partir do on-premises (VPN/Direct Connect), de VPCs com peering ou pelo Transit Gateway;
  - só alcança o serviço **na mesma Region** (um bucket em outra Region não passa pelo endpoint).

**Interface endpoint**

- Cria uma **ENI** (interface de rede) com **IP privado** em uma subnet de cada AZ escolhida. A tecnologia por trás é o **AWS PrivateLink**.
- Atende **quase todos os serviços** da AWS (inclusive S3 e DynamoDB), serviços de parceiros do AWS Marketplace e serviços de outras contas.
- É protegido por um **security group**, que define quem pode usar o endpoint (normalmente, a porta 443 a partir do CIDR da VPC).
- **Private DNS** (ligado por padrão): o nome padrão do serviço (`sqs.us-east-1.amazonaws.com`) passa a resolver, **dentro da VPC**, para o IP privado da ENI. A aplicação e o SDK não mudam nada. Exige `enableDnsSupport` e `enableDnsHostnames` na VPC. Cada endpoint também ganha nomes próprios (ex: `vpce-0if2-abc.sqs.us-east-1.vpce.amazonaws.com`).
- Por ser um IP privado comum, é **alcançável de fora da VPC**: do on-premises (VPN/Direct Connect), de VPCs com peering e pelo Transit Gateway.
- **Cobrado** por hora, por AZ em que existe, e por GB processado.

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Serviços | **Só S3 e DynamoDB** | Quase todos (inclusive S3 e DynamoDB), Marketplace, seus serviços |
| Como funciona | Rota para a prefix list na **route table** | **ENI** com IP privado na subnet |
| DNS | Nada muda (IPs públicos do serviço) | Private DNS: o nome resolve para o **IP privado** |
| Security group | Não | **Sim** |
| Acesso do on-premises, peering, TGW | **Não** | **Sim** |
| Custo | **Gratuito** | Por hora por AZ + por GB |
| Endpoint policy | Sim | Sim |

> **Obs:** para o S3, os dois tipos podem **coexistir**: o gateway endpoint (gratuito) para o tráfego da própria VPC e o interface endpoint para o tráfego que vem do on-premises ou de outras VPCs. Na prova, "acessar o S3 de forma privada **a partir da VPC** com **menor custo**" é **gateway endpoint**; "a partir do **data center**" é **interface endpoint**.

[↑ Índice](#índice)

### VPC endpoint policies

Uma **endpoint policy** é uma política em JSON, no mesmo formato das políticas IAM, anexada ao **endpoint**. Ela define **o que pode passar por ele**: quais principals, quais ações e quais recursos. A política padrão permite tudo.

Ela é uma das **três camadas** avaliadas em uma chamada que passa por um endpoint:

![Diagrama VPC Endpoints - Política IAM, endpoint policy e bucket policy](./img/vpc-endpoints/vpc-endpoints-03.png)

- A endpoint policy **não concede** permissão: ela só **restringe**. A identidade ainda precisa de permissão na sua política IAM, e o recurso (ex: o bucket) também precisa permitir.
- **Do lado do recurso**, a bucket policy (ou outra resource policy) restringe **de onde** o acesso é aceito, com chaves de condição:
  - **`aws:SourceVpce`**: o ID do endpoint (ex: "só aceite requisições que vieram por `vpce-0gw1`");
  - **`aws:SourceVpc`**: o ID da VPC;
  - **`aws:VpcSourceIp`**: o IP privado de origem dentro da VPC.
- **`aws:SourceIp` não funciona** com endpoints: pelo endpoint, o serviço vê o **IP privado** da instância, e não um IP público. É uma pegadinha clássica: depois de criar um endpoint, uma bucket policy que liberava só o IP público da empresa passa a **negar** o acesso.
- **Perímetro de dados:** combinando endpoint policies com condições como **`aws:ResourceOrgID`** (o recurso pertence à minha organização) e **`aws:PrincipalOrgID`** (quem acessa pertence à minha organização), é possível impedir que alguém use o endpoint para **copiar dados para um bucket de fora** da empresa.

[↑ Índice](#índice)

### AWS PrivateLink (VPC endpoint services)

O **AWS PrivateLink** é a tecnologia por trás dos interface endpoints, e ela não é exclusiva dos serviços da AWS. Uma empresa pode usá-la para **oferecer o seu próprio serviço** a outras VPCs e contas (clientes, parceiros, outros times), de forma privada:

![Diagrama VPC Endpoints - AWS PrivateLink com endpoint service e clientes](./img/vpc-endpoints/vpc-endpoints-04.png)

- **Lado do provedor:**
  - o serviço fica atrás de um **Network Load Balancer** (ou de um Gateway Load Balancer, no caso de appliances de inspeção);
  - o provedor cria um **endpoint service** associado ao NLB e define quais contas ou principals podem se conectar (**allowlist**) e se cada conexão precisa ser **aceita** manualmente;
  - pode publicar um **private DNS name** próprio (ex: `api.parceiro.com`), comprovando a posse do domínio.
- **Lado do cliente (consumidor):** cria um **interface endpoint** apontando para o nome do endpoint service. O serviço aparece como uma **ENI com IP da própria VPC do cliente**.
- **Características que caem na prova:**
  - o tráfego é **unidirecional**: só o cliente inicia conexões. O provedor **não enxerga nem alcança** o resto da VPC do cliente, o que é ótimo para segurança;
  - não há rotas entre as VPCs, então **CIDRs sobrepostos não importam**. É a solução clássica para expor um serviço a VPCs com o mesmo CIDR;
  - escala para **milhares de clientes**, sem peering nem Transit Gateway. É o modelo dos produtos **SaaS** vendidos na AWS;
  - o NLB precisa estar nas **mesmas AZs** (pelo **AZ ID**, não pelo nome) em que os clientes criam os endpoints. Por isso, provedores costumam ter o NLB em todas as AZs da Region;
  - o IP de origem que o serviço vê é o do NLB. Para saber qual cliente fez a conexão, o NLB pode usar o **Proxy Protocol v2**.
- **Resource endpoints:** um formato mais recente do PrivateLink que dá acesso privado a um **recurso específico** (ex: um banco RDS, um IP ou um nome DNS em outra VPC) sem precisar colocar um NLB na frente. É a mesma base usada pelo [VPC Lattice](#amazon-vpc-lattice) para recursos.

[↑ Índice](#índice)

### Acesso cross-region e on-premises

![Diagrama VPC Endpoints - Interface endpoints centralizados e acesso a partir do on-premises](./img/vpc-endpoints/vpc-endpoints-05.png)

- **Do on-premises para serviços da AWS:** o data center alcança um **interface endpoint** pela VPN ou pelo Direct Connect, porque o endpoint é só um IP privado dentro da VPC.
  - Para o **S3** a partir do data center, a solução privada é o **interface endpoint do S3** (o gateway endpoint não é alcançável de fora da VPC). A alternativa sem endpoint é uma **public VIF** do Direct Connect, que alcança os IPs públicos do S3.
  - **DNS:** os servidores do data center precisam resolver o nome do serviço para o IP do endpoint. O caminho padrão é encaminhar as consultas a um **Route 53 Resolver inbound endpoint** na VPC. Ver [DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido).
- **Endpoints centralizados:** em vez de criar os mesmos interface endpoints em cada uma das dezenas de VPCs (cobrados por hora e por AZ), cria-se um conjunto **em uma VPC de serviços compartilhados**:
  - as outras VPCs chegam a eles pelo **Transit Gateway**;
  - o private DNS dos endpoints centrais é **desligado**, e cria-se uma **private hosted zone** para cada nome de serviço (ex: `sqs.us-east-1.amazonaws.com`) apontando para as ENIs, **associada** a todas as VPCs spoke.
  - O resultado é menos endpoints para pagar e gerenciar, em troca do custo de processamento do Transit Gateway.
- **Cross-region:**
  - **gateway endpoints** só alcançam o serviço na **mesma Region**;
  - os **interface endpoints** também são regionais por padrão. A forma tradicional de acessar um serviço de outra Region de forma privada é chegar a um endpoint **naquela Region** via peering ou Transit Gateway;
  - desde 2024, um **endpoint service** (o seu serviço via PrivateLink) pode ser habilitado para clientes de **outras Regions**, que criam o interface endpoint na própria Region.

[↑ Índice](#índice)

### Dicas para a prova

- "Instância privada acessa **S3 ou DynamoDB** sem internet e com **menor custo**" → **gateway endpoint** (gratuito).
- "**Custo alto de NAT Gateway**" com tráfego para S3 ou DynamoDB → **gateway endpoint**.
- "Acessar SQS, SNS, KMS, Secrets Manager, STS, ECR, CloudWatch etc. **sem internet**" → **interface endpoints** (com private DNS, sem mudar o código).
- "Acessar o **S3 a partir do on-premises** de forma privada" → **interface endpoint do S3** via VPN/Direct Connect (gateway endpoint não funciona de fora da VPC).
- "Bucket deve aceitar acesso **somente** de uma VPC ou endpoint" → bucket policy com **`aws:SourceVpce`** ou **`aws:SourceVpc`**.
- "Após criar o endpoint, a bucket policy baseada em **IP** começou a negar acesso" → pelo endpoint o S3 vê o **IP privado**: trocar `aws:SourceIp` por `aws:SourceVpce`/`aws:SourceVpc`.
- "Impedir que dados sejam copiados para buckets **fora da organização**" → **endpoint policy** com `aws:ResourceOrgID` (perímetro de dados).
- "Interface endpoint criado, mas a aplicação continua indo pela internet" → **private DNS** desligado ou `enableDnsSupport`/`enableDnsHostnames` desligados na VPC.
- "Expor um serviço para **centenas de VPCs/contas** de clientes, sem peering e com **CIDRs sobrepostos**" → **PrivateLink** (NLB + endpoint service).
- "Provedor **não deve** ter acesso à rede do cliente" → **PrivateLink** (unidirecional), não peering nem Transit Gateway.
- "Consumir um **SaaS** de forma privada" → **interface endpoint** para o endpoint service do parceiro (muitos estão no AWS Marketplace).
- "Muitas VPCs precisam dos mesmos interface endpoints e o custo está alto" → **endpoints centralizados** em uma VPC compartilhada + Transit Gateway + **private hosted zones**.
- "Cliente não consegue criar o endpoint em uma AZ" → o **NLB do provedor** não está naquela AZ (comparar pelo **AZ ID**).
- "Inserir appliances de inspeção de terceiros no caminho do tráfego" → **Gateway Load Balancer endpoint** (ver [Inspeção e egress centralizados](#inspeção-e-egress-centralizados)).

[↑ Índice](#índice)

## Amazon VPC Lattice

### Contexto: service networking na camada de aplicação

<!-- TODO: comunicação serviço a serviço entre VPCs e contas, sem gerenciar peering, Transit Gateway ou load balancers -->

[↑ Índice](#índice)

### O que é o VPC Lattice

<!-- TODO: service network, services, target groups (EC2, ECS, EKS, Lambda, IP), listeners e regras de roteamento -->

[↑ Índice](#índice)

### Segurança: auth policies e IAM

<!-- TODO: auth policies, SigV4, security groups na associação com a VPC -->

[↑ Índice](#índice)

### Compartilhamento entre contas e acesso a recursos

<!-- TODO: compartilhamento via RAM, resource configurations (bancos e recursos TCP), service network endpoints -->

[↑ Índice](#índice)

### VPC Lattice vs. PrivateLink e Transit Gateway

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Site-to-Site VPN

### Contexto: VPN e IPsec

<!-- TODO -->

[↑ Índice](#índice)

### O que é o Site-to-Site VPN

<!-- TODO: Virtual Private Gateway, Customer Gateway, túneis redundantes -->

[↑ Índice](#índice)

### Roteamento estático vs. dinâmico (BGP)

<!-- TODO: route propagation -->

[↑ Índice](#índice)

### Acesso à internet e alta disponibilidade

<!-- TODO -->

[↑ Índice](#índice)

### Accelerated Site-to-Site VPN e ECMP

<!-- TODO: Global Accelerator, limite de 1,25 Gbps por túnel, ECMP com Transit Gateway -->

[↑ Índice](#índice)

### AWS VPN CloudHub

<!-- TODO -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

> **Ver também:** [Route 53 Resolver: DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) (inbound e outbound endpoints, forwarding rules).

## AWS Client VPN

### O que é o Client VPN

<!-- TODO -->

[↑ Índice](#índice)

### Cenários de acesso

<!-- TODO: VPC peered, on-premises, internet, Transit Gateway -->

[↑ Índice](#índice)

### Client VPN vs. AWS Verified Access

<!-- TODO: acesso zero trust a aplicações sem VPN -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## AWS Direct Connect

### Contexto: conexão dedicada vs. internet

<!-- TODO -->

[↑ Índice](#índice)

### O que é o Direct Connect

<!-- TODO: DX locations, tempo de provisionamento -->

[↑ Índice](#índice)

### Virtual Interfaces (VIF)

<!-- TODO: public, private, transit -->

[↑ Índice](#índice)

### Tipos de conexão

<!-- TODO: dedicated vs. hosted -->

[↑ Índice](#índice)

### Criptografia

<!-- TODO: VPN sobre DX, MACsec -->

[↑ Índice](#índice)

### Link Aggregation Groups (LAG)

<!-- TODO -->

[↑ Índice](#índice)

### Direct Connect Gateway

<!-- TODO: multi-região, integração com Transit Gateway, SiteLink -->

[↑ Índice](#índice)

### Alta disponibilidade

<!-- TODO: resiliência máxima, VPN de backup -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

> **Ver também:** [Route 53 Resolver: DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) (inbound e outbound endpoints, forwarding rules).

## VPC Flow Logs

### O que são os VPC Flow Logs

<!-- TODO: níveis (VPC, subnet, ENI), destinos (S3, CloudWatch Logs, Firehose) -->

[↑ Índice](#índice)

### Sintaxe e troubleshooting de security groups e NACLs

<!-- TODO -->

[↑ Índice](#índice)

### Arquiteturas de análise

<!-- TODO: Athena, CloudWatch Contributor Insights, flow logs com NAT Gateway -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Diagnóstico de rede: Reachability Analyzer, Network Access Analyzer e Traffic Mirroring

### Reachability Analyzer

<!-- TODO: análise de caminho entre origem e destino, sem enviar pacotes -->

[↑ Índice](#índice)

### Network Access Analyzer

<!-- TODO: encontrar acessos de rede não intencionais -->

[↑ Índice](#índice)

### Traffic Mirroring

<!-- TODO: cópia de pacotes de ENIs para IDS/IPS e análise -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Inspeção e egress centralizados

### Contexto: inspecionar tráfego em várias VPCs

<!-- TODO -->

[↑ Índice](#índice)

### Inspection VPC com Transit Gateway

<!-- TODO: appliance mode, tráfego leste-oeste e norte-sul -->

[↑ Índice](#índice)

### Gateway Load Balancer e appliances de terceiros

<!-- TODO: GENEVE, GWLB endpoints -->

[↑ Índice](#índice)

### AWS Network Firewall: modelos de implantação

<!-- TODO: distribuído vs. centralizado -->

> **Ver também:** [AWS Network Firewall](security.md#aws-network-firewall).

[↑ Índice](#índice)

### Egress VPC: NAT Gateway centralizado

<!-- TODO: custo vs. NAT por VPC -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Custos de transferência de dados

### Como a AWS cobra o tráfego de rede

<!-- TODO: entrada gratuita, mesma AZ, entre AZs, entre regiões, para a internet, IP privado vs. público -->

[↑ Índice](#índice)

### NAT Gateway vs. VPC endpoints

<!-- TODO: custo por GB processado, gateway endpoints gratuitos para S3 e DynamoDB -->

[↑ Índice](#índice)

### VPC Peering vs. Transit Gateway vs. PrivateLink

<!-- TODO: custo por attachment e por GB -->

[↑ Índice](#índice)

### Direct Connect vs. VPN vs. internet

<!-- TODO: data transfer out mais barato via DX -->

[↑ Índice](#índice)

### Dicas para a prova

<!-- TODO -->

[↑ Índice](#índice)

## Revisão: qual serviço usar

Resumo das comparações que mais aparecem nas questões. Os detalhes estão nas seções de cada serviço.

### Fundamentos da VPC

| Pergunta do cenário | Solução |
|---|---|
| O que torna uma subnet pública / VPC sem espaço de IPs | [Rota `0.0.0.0/0` para o IGW / CIDR secundário](#o-que-é-a-vpc-vpc-subnets-e-route-tables) |
| Instância privada acessar a internet, com alta disponibilidade | [NAT Gateway por AZ](#acesso-à-internet-internet-gateway-nat-gateway-e-nat-instance) |
| IPv6 com saída, mas sem entrada | [Egress-Only Internet Gateway](#ipv6-e-egress-only-internet-gateway) |
| Bloquear um IP / liberar só a camada anterior / respostas bloqueadas | [NACL deny / SG referenciando SG / portas efêmeras na NACL](#segurança-security-groups-e-nacls) |
| Acesso administrativo sem portas abertas nem bastion | [Session Manager / EC2 Instance Connect Endpoint](#acesso-administrativo-bastion-host-e-alternativas) |
| Nome privado não resolve / usar DNS próprio | [`enableDnsSupport` + `enableDnsHostnames` / DHCP option set](#dns-na-vpc) |
| IP fixo, failover preservando IP, manter os IPs da empresa | [Elastic IP, ENI, BYOIP](#eni-elastic-ip-e-byoip) |
| Impedir exposição à internet na organização inteira | [VPC Block Public Access](#vpc-block-public-access) |
| Evitar CIDRs sobrepostos entre contas | [VPC IPAM](#planejamento-de-endereços-vpc-ipam) |
| Conectar redes com CIDRs sobrepostos | [Private NAT Gateway, PrivateLink, VPC Lattice](#cidrs-sobrepostos) |

[↑ Índice](#índice)

### Conectividade entre VPCs

| Pergunta do cenário | Solução |
|---|---|
| Conectar duas VPCs (outra conta ou Region) com menor custo | [VPC Peering](#o-que-é-o-vpc-peering) |
| Peering ativo, mas sem comunicação / DNS resolve IP público | [Rotas nos dois lados, SG, DNS resolution](#como-configurar-pedido-rotas-security-groups-e-dns) |
| CIDRs iguais, transitividade, usar IGW/NAT/VPN de outra VPC | [Configurações inválidas](#configurações-inválidas-sobreposição-transitividade-e-edge-to-edge) |
| VPC com peering para duas VPCs de CIDR repetido | [Longest prefix match](#longest-prefix-match-rotas-mais-específicas) |
| Peering, Transit Gateway, PrivateLink ou VPC Sharing? | [Comparação](#vpc-peering-vs-alternativas) |
| Muitas VPCs e o on-premises conectados, com roteamento transitivo | [Transit Gateway](#o-que-é-o-transit-gateway) |
| Attachment ativo, mas sem comunicação / firewall stateful descarta respostas | [Rotas nos dois níveis, subnet por AZ, appliance mode](#attachments-de-vpc-como-o-tráfego-entra-e-sai) |
| Isolar prod e dev, com acesso a serviços compartilhados | [Route tables do Transit Gateway](#route-tables-e-segmentação) |
| Várias contas usando um Transit Gateway central / saída para a internet centralizada | [RAM e egress VPC](#compartilhamento-via-ram-e-arquiteturas-multi-conta) |
| Data center com Direct Connect, VPN de backup, VPN acima de 1,25 Gbps | [Direct Connect Gateway, VPN com ECMP](#integração-com-direct-connect-e-vpn) |
| Conectar Transit Gateways de Regions diferentes | [Peering de Transit Gateways](#peering-inter-region-e-intra-region) |
| <!-- TODO: Cloud WAN --> | |

[↑ Índice](#índice)

### Acesso privado a serviços

| Pergunta do cenário | Solução |
|---|---|
| Serviços da AWS sem internet / custo de NAT alto com S3 e DynamoDB | [Gateway endpoint ou interface endpoint](#gateway-endpoints-vs-interface-endpoints) |
| Bucket só acessível por uma VPC / bucket policy por IP parou de funcionar / perímetro de dados | [Endpoint policy, `aws:SourceVpce`, `aws:SourceVpc`](#vpc-endpoint-policies) |
| Expor um serviço a muitas VPCs ou contas, com CIDRs sobrepostos, sem acesso à rede do cliente | [AWS PrivateLink](#aws-privatelink-vpc-endpoint-services) |
| S3 a partir do on-premises / endpoints centralizados / outra Region | [Interface endpoint, VPC compartilhada, private hosted zones](#acesso-cross-region-e-on-premises) |
| <!-- TODO: VPC Lattice --> | |

[↑ Índice](#índice)

### Conectividade híbrida

| Pergunta do cenário | Solução |
|---|---|
| <!-- TODO --> | |

[↑ Índice](#índice)

### Inspeção, troubleshooting e custos

| Pergunta do cenário | Solução |
|---|---|
| <!-- TODO --> | |

[↑ Índice](#índice)
