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
atualizado-em: 2026-11-28
revisoes: []           # ex.: [2026-08-30, 2026-09-13]
tags: [sap-c02, vpc, networking, hybrid-networking, vpc-peering, transit-gateway, vpc-endpoints, privatelink, vpc-lattice, vpn, direct-connect, cloud-wan, ipam, flow-logs, network-inspection, troubleshooting, data-transfer-cost]
---

# VPC

> **Escopo:** fundamentos da VPC (CIDR, subnets, IGW, NAT, IPv6, security groups e NACLs), conectividade entre VPCs (VPC peering, Transit Gateway, Cloud WAN), acesso privado a serviços (VPC endpoints, PrivateLink, VPC Lattice), conectividade híbrida (Site-to-Site VPN, Client VPN, Direct Connect), observabilidade e troubleshooting (VPC Flow Logs, Reachability Analyzer, Network Access Analyzer, Traffic Mirroring), inspeção e egress centralizados e custos de transferência de dados.
>
> **Por que cai na prova:** rede é a base de quase todos os cenários da SAP-C02. A prova cobra a escolha da **conectividade** certa entre dezenas de VPCs e contas (peering, Transit Gateway, Cloud WAN, PrivateLink, VPC Lattice), o desenho de redes **híbridas resilientes** (Direct Connect com VPN de backup, BGP), a **inspeção centralizada** de tráfego, o **troubleshooting** (rotas, security groups, NACLs, flow logs) e a **otimização de custos** de transferência de dados (NAT Gateway, endpoints, tráfego entre AZs e Regions).

## Índice

- **Fundamentos:** [Amazon VPC](#amazon-vpc)
- **Conectividade entre VPCs:** [VPC Peering](#vpc-peering) · [AWS Transit Gateway](#aws-transit-gateway) · [AWS Cloud WAN](#aws-cloud-wan)
- **Acesso privado a serviços:** [VPC Endpoints e AWS PrivateLink](#vpc-endpoints-e-aws-privatelink) · [Amazon VPC Lattice](#amazon-vpc-lattice)
- **Conectividade híbrida:** [AWS Site-to-Site VPN](#aws-site-to-site-vpn) · [AWS Client VPN](#aws-client-vpn) · [AWS Direct Connect](#aws-direct-connect)
- **Observabilidade e troubleshooting:** [VPC Flow Logs](#vpc-flow-logs) · [Diagnóstico de rede](#diagnóstico-de-rede-reachability-analyzer-network-access-analyzer-e-traffic-mirroring)
- **Arquitetura:** [Inspeção e egress centralizados](#inspeção-e-egress-centralizados) · [Custos de transferência de dados](#custos-de-transferência-de-dados)
- **Ver também:** [AWS Network Firewall](security.md#aws-network-firewall) · [Route 53 Resolver DNS Firewall](security.md#route-53-resolver-dns-firewall) · [Amazon Route 53](compute-and-load-balancing.md#amazon-route-53) · [Elastic Load Balancing](compute-and-load-balancing.md#elastic-load-balancing-elb) · [AWS Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator) · [DNS híbrido com Route 53 Resolver](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) · [VPC Sharing](identity-and-federation.md#vpc-sharing)
- **Revisão:** [Qual serviço usar](#revisão-qual-serviço-usar)

> **Mapa mental:** [visão geral dos temas no NotebookLM](https://notebooklm.link.google/6ayNiS7wOXjf) (requer login no Google).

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

O [Transit Gateway](#aws-transit-gateway) resolve muito bem a conectividade **dentro de uma Region**. Mas ele é um recurso **regional**. Uma empresa presente em várias Regions (us-east-1, eu-west-1, sa-east-1, ap-southeast-1) acaba com **um Transit Gateway por Region** ligados por [peering](#peering-inter-region-e-intra-region), e isso cria novos problemas:

- **Rotas estáticas:** o peering entre Transit Gateways não propaga rotas. Cada CIDR de cada Region precisa ser configurado à mão nos outros.
- **Malha de peerings:** com *N* Regions, são *N(N−1)/2* peerings para todos se falarem (4 Regions = 6 peerings; 10 Regions = 45).
- **Segmentação repetida:** isolar produção de desenvolvimento exige route tables equivalentes **em cada** Transit Gateway, mantidas consistentes por scripts ou IaC.
- **Visibilidade fragmentada:** cada Region é administrada separadamente.

Uma empresa tradicional resolveria isso com uma **WAN** (*Wide Area Network*, a rede que interliga escritórios e data centers em cidades e países diferentes), contratada de uma operadora (MPLS) ou montada com SD-WAN. O **AWS Cloud WAN** é uma WAN **gerenciada pela AWS**, construída sobre o backbone global dela.

![Diagrama Cloud WAN - Vários Transit Gateways com peering vs. Cloud WAN](./img/aws-cloud-wan/aws-cloud-wan-01.png)

[↑ Índice](#índice)

### O que é o Cloud WAN

Componentes:

- **Global network:** o "contêiner" de mais alto nível, gerenciado pelo **AWS Network Manager**. Ele também pode agrupar Transit Gateways existentes.
- **Core network:** a rede gerenciada pela AWS dentro da global network. É ela que conecta as Regions.
- **Core Network Edge (CNE):** um roteador regional, **gerenciado pela AWS**, criado em cada Region escolhida (é como um Transit Gateway que a AWS mantém por você). Os CNEs se conectam entre si automaticamente e trocam rotas por **BGP** (roteamento dinâmico, sem rotas estáticas entre Regions).
- **Core network policy:** um documento **JSON**, **versionado**, que descreve a rede inteira: as Regions (edge locations), os ASNs, os segmentos, as regras de associação e o compartilhamento. Cada mudança gera uma nova versão, com um **change set** (o que vai mudar) para revisar antes de aplicar. É "rede como código".
- **Segmentos:** **domínios de roteamento isolados e globais**, como "prod", "dev" e "shared". Equivalem às route tables do Transit Gateway, mas valem em **todas as Regions** de uma vez: prod em us-east-1 fala com prod em eu-west-1 e não fala com dev em nenhuma Region.
- **Attachments:** o que se conecta à core network:
  - **VPC**;
  - **Site-to-Site VPN**;
  - **Connect** (appliances de SD-WAN);
  - **Direct Connect gateway**;
  - **Transit Gateway route table** (via peering com um Transit Gateway existente).

![Diagrama Cloud WAN - Segmentos globais e core network policy](./img/aws-cloud-wan/aws-cloud-wan-02.png)

**Attachment policies (automação):** regras na policy que decidem **em qual segmento** cada attachment entra, com base em **tags** ou na conta. Exemplo: toda VPC com a tag `segment=prod` entra no segmento prod, com ou sem **aceitação manual**. O time de rede controla a policy, e os times de aplicação só marcam a tag.

**Segment actions:**

- **share:** compartilha rotas entre segmentos. Exemplo: "shared" (serviços comuns, DNS, ferramentas) é compartilhado com prod e dev, mas prod e dev continuam isolados entre si.
- **Rotas estáticas** em um segmento, por exemplo para um blackhole ou para uma egress VPC.
- **Service insertion** (*send-via* e *send-to*): força o tráfego a passar por **inspeção** (firewalls) sem montar rotas à mão.

![Diagrama Cloud WAN - Service insertion com network function groups](./img/aws-cloud-wan/aws-cloud-wan-03.png)

**Service insertion:**

- **Network function group (NFG):** um grupo de attachments que contém os firewalls (VPCs de inspeção com Network Firewall ou appliances de terceiros), em cada Region.
- **send-via:** o tráfego **entre dois segmentos** (ex: prod ↔ hybrid) passa pelo NFG. Vale nos dois sentidos e pode inspecionar em uma Region ou nas duas (*dual-hop*).
- **send-to:** o tráfego de um segmento para a **internet** vai para o NFG (egress centralizado).
- A VPC de inspeção precisa de **appliance mode** (o mesmo conceito do [Transit Gateway](#route-tables-e-segmentação)).

**Custo:** por hora de cada **CNE**, por hora de cada **attachment** e por **GB processado** (semelhante ao Transit Gateway, com um valor por CNE).

[↑ Índice](#índice)

### Cloud WAN vs. Transit Gateway

| | **Transit Gateway** | **Cloud WAN** |
|---|---|---|
| Escopo | **Regional** | **Global** (várias Regions em uma core network) |
| Conexão entre Regions | Peering entre TGWs, com **rotas estáticas** | Automática entre CNEs, com **BGP dinâmico** |
| Segmentação | Route tables **por TGW** (repetir em cada Region) | **Segmentos globais** definidos uma vez |
| Configuração | APIs e console por recurso (ou IaC) | **Policy JSON** central e versionada, com change sets |
| Automação de attachments | Associação e propagação manuais (ou via automação própria) | **Attachment policies** por tag |
| Inspeção | Inspection VPC + appliance mode e rotas manuais | **Service insertion** (send-via / send-to) |
| Custo | Menor para uma ou poucas Regions | Custo adicional dos CNEs |

**Quando usar cada um:**

- **Uma Region** (ou duas com pouca mudança): **Transit Gateway**, mais simples e barato.
- **Várias Regions**, segmentação global, crescimento constante, integração de filiais com SD-WAN: **Cloud WAN**.
- **Migração:** os dois convivem. Um Transit Gateway existente é ligado ao Cloud WAN por **peering** e **TGW route table attachments**, e as VPCs são movidas aos poucos.

[↑ Índice](#índice)

### Dicas para a prova

- "Rede **global** em várias Regions, com segmentação (prod/dev) **consistente** e **gerenciamento central**" → **AWS Cloud WAN**.
- "Evitar **rotas estáticas** e a malha de peering entre Transit Gateways de várias Regions" → **Cloud WAN** (roteamento dinâmico entre CNEs).
- "Isolar ambientes em todas as Regions, com serviços compartilhados acessíveis a todos" → **segmentos** + segment action **share**.
- "VPCs novas devem entrar no segmento certo **automaticamente**" → **attachment policies** baseadas em **tags**.
- "Definir a rede **como código**, com revisão das mudanças antes de aplicar" → **core network policy** (JSON versionado, change sets).
- "Inspecionar o tráfego entre segmentos ou para a internet em várias Regions, sem rotas manuais" → **service insertion** (**send-via** / **send-to**) com **network function groups**.
- "Integrar filiais com **SD-WAN** em uma rede global" → **Connect attachment** no Cloud WAN.
- "Já existem Transit Gateways e a empresa quer migrar para o Cloud WAN aos poucos" → **peering** TGW ↔ Cloud WAN + **TGW route table attachment**.
- "Uma única Region, menor custo" → **Transit Gateway** (o Cloud WAN não se justifica).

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

Em uma arquitetura de **microsserviços**, a aplicação é dividida em vários serviços pequenos (pedidos, pagamentos, estoque), muitas vezes de **times e contas AWS diferentes**, que conversam entre si por chamadas **HTTP** ou **gRPC** (um protocolo de chamadas entre serviços, mais eficiente que HTTP/JSON). Em uma empresa com dezenas de contas, conectar esses serviços pela **rede** dá muito trabalho:

- **Conectividade:** as VPCs precisam de [peering](#vpc-peering) ou [Transit Gateway](#aws-transit-gateway), o que exige CIDRs **sem sobreposição**. Em empresas grandes, várias contas acabam usando o mesmo `10.0.0.0/16`.
- **Um load balancer por serviço**, além de rotas e security groups em cada VPC.
- **Autorização:** a rede só sabe dizer "o IP X pode falar com o IP Y na porta 443". Saber **qual serviço** está chamando e **se ele pode** chamar aquela API fica a cargo de cada aplicação (tokens, mTLS, bibliotecas próprias).
- **Acesso amplo demais:** quem alcança a rede alcança tudo que os security groups permitem.

Uma solução comum para isso é a ***service mesh*** (como Istio ou App Mesh): um proxy ao lado de cada serviço cuida de roteamento, autenticação e observabilidade. Funciona, mas é mais uma infraestrutura complexa para operar.

O **Amazon VPC Lattice** leva essa ideia para um serviço **gerenciado**, sem proxies para instalar. Os serviços são conectados pela **camada de aplicação** (camada 7: HTTP, caminhos, headers e identidade IAM), e não pela camada de rede (IPs e rotas).

![Diagrama VPC Lattice - Conectar serviços pela rede vs. pela aplicação](./img/amazon-vpc-lattice/amazon-vpc-lattice-01.png)

[↑ Índice](#índice)

### O que é o VPC Lattice

O VPC Lattice tem poucos componentes, e todos lembram um load balancer:

![Diagrama VPC Lattice - Service network, services, VPC associations e target groups](./img/amazon-vpc-lattice/amazon-vpc-lattice-02.png)

- **Service:** um serviço da aplicação (ex: "pagamentos"), com um nome DNS próprio. É formado por:
  - **listeners:** protocolo e porta em que o service recebe chamadas: **HTTP**, **HTTPS**, **gRPC** ou **TLS passthrough** (o TLS é repassado ao target sem ser aberto);
  - **regras:** decidem para qual target group cada requisição vai, por **caminho** (`/refunds/*`), **header**, **método HTTP** e **pesos** (90% para um grupo, 10% para outro);
  - **target groups:** os destinos reais (instâncias EC2, IPs, funções **Lambda**, um **ALB**, tasks **ECS** ou pods **EKS**), com health checks.
- **Service network:** um **agrupamento lógico** de services (ex: "loja-prod"). Quem tem acesso à service network pode chamar os services dela, sujeito às políticas de acesso. Um service pode estar em várias service networks.
- **VPC association:** liga uma VPC **cliente** a uma service network. A partir daí, os recursos dessa VPC chamam os services pelo nome. A associação tem **security groups** próprios, que controlam quais origens da VPC podem usar a service network.
- **Domínio próprio:** o service pode ter um nome como `pagamentos.loja.internal`, com certificado do ACM, além do nome gerado pela AWS.

**Como a chamada chega ao serviço:**

1. A aplicação chama o nome DNS do service.
2. Dentro de uma VPC associada, o DNS devolve um IP **link-local** (`169.254.171.x`). Um endereço link-local é especial: só existe **dentro da VPC** e nunca é roteado para fora dela. O VPC Lattice intercepta o tráfego para esse endereço.
3. O VPC Lattice aplica as regras e as políticas e entrega a requisição ao target, que pode estar em **outra VPC** ou **outra conta**.

**Consequências importantes:**

- **CIDRs sobrepostos não importam.** O cliente e o serviço podem estar ambos em `10.0.0.0/16`.
- **Não há peering, Transit Gateway nem rotas** entre as VPCs envolvidas. O cliente só precisa de uma VPC associada; o serviço, de um target group.
- O **security group dos targets** precisa liberar o tráfego vindo do VPC Lattice, usando a **managed prefix list** do VPC Lattice (que contém a faixa `169.254.171.0/24`), em vez de IPs dos clientes.

![Diagrama VPC Lattice - Anatomia de um service: listener, regras e target groups](./img/amazon-vpc-lattice/amazon-vpc-lattice-03.png)

**Usos típicos das regras e dos pesos:**

- **canary** e **blue/green:** liberar a versão nova para uma fração do tráfego e aumentar aos poucos;
- **migração gradual** (padrão *strangler fig*): rotear `/refunds/*` para um serviço novo em containers, enquanto o resto continua no monolito em EC2. O cliente não percebe a mudança, porque continua chamando o mesmo nome;
- **serviços heterogêneos** atrás de um mesmo nome: EC2, ECS, EKS e Lambda misturados.

**Observabilidade:** **access logs** de cada requisição (para CloudWatch Logs, S3 ou Firehose) e métricas no CloudWatch por service e por target group.

**Custo:** por **hora de cada service**, por **GB processado** e por **requisição** HTTP. Para resource configurations (ver abaixo), por GB e por hora.

[↑ Índice](#índice)

### Segurança: auth policies e IAM

O grande diferencial do VPC Lattice é poder decidir o acesso pela **identidade de quem chama**, e não só pelo IP. Uma requisição passa por **várias camadas** de controle:

![Diagrama VPC Lattice - Camadas de segurança: security groups e auth policies](./img/amazon-vpc-lattice/amazon-vpc-lattice-04.png)

1. **Security group da VPC association:** quais recursos da VPC cliente podem usar a service network. É controle de **rede**.
2. **Auth policy da service network:** uma política IAM **ampla**, que vale para todos os services da rede. Exemplo: "só principals da minha organização" (`aws:PrincipalOrgID`).
3. **Auth policy do service:** uma política IAM **fina**: **qual role** pode chamar, **qual método** e **qual caminho**. Exemplo: só a role `pedidos-app` pode fazer `POST` em `/charges`.
4. **Security group do target:** precisa liberar a prefix list do VPC Lattice.

Detalhes das **auth policies**:

- São políticas IAM de **recurso** (como uma bucket policy), anexadas à service network e ao service. Com o **auth type `AWS_IAM`**, as **duas** precisam permitir.
- A ação é `vpc-lattice-svcs:Invoke`, e as condições podem usar o caminho (`vpc-lattice-svcs:RequestPath`), o método (`vpc-lattice-svcs:RequestMethod`), headers, a VPC de origem e as chaves globais do IAM (`aws:PrincipalOrgID`, `aws:PrincipalTag` etc.).
- Com `AWS_IAM`, o cliente precisa **assinar** as requisições com **SigV4**, o mesmo mecanismo que os SDKs da AWS usam para chamar as APIs da AWS, com as credenciais da role do cliente (role da instância, da task ECS ou da Lambda). Os SDKs da AWS ajudam a assinar.
- Com o **auth type `NONE`**, não há verificação de IAM: só os security groups controlam o acesso.
- O target recebe **headers** com a identidade de quem chamou, que a aplicação pode usar para autorização adicional.

Esse modelo é uma aplicação de **zero trust entre serviços**: cada chamada é autenticada e autorizada pela identidade, independentemente da rede de origem. É o mesmo princípio do [Verified Access](#client-vpn-vs-aws-verified-access), só que **de serviço para serviço**, enquanto o Verified Access é **de usuário para aplicação**.

[↑ Índice](#índice)

### Compartilhamento entre contas e acesso a recursos

O VPC Lattice foi pensado para **ambientes multi-conta**. O desenho mais comum separa os papéis:

![Diagrama VPC Lattice - Multi-conta, resource configurations e service network endpoints](./img/amazon-vpc-lattice/amazon-vpc-lattice-05.png)

- **Conta de rede (central):** cria a **service network** e define a auth policy ampla. Compartilha a service network com a organização ou com OUs via **AWS RAM**.
- **Contas donas dos serviços:** criam os **services** e os **associam** à service network compartilhada. Também podem compartilhar os **services** via RAM.
- **Contas consumidoras:** fazem a **VPC association** com a service network. Cada time cuida do próprio serviço, e o time de rede controla quem participa.

**Acesso a recursos TCP (resource configurations):** nem tudo é HTTP. Bancos de dados, caches e sistemas legados falam TCP. Desde o fim de 2024, o VPC Lattice também conecta **recursos**:

- **Resource gateway:** o ponto de entrada na VPC onde o recurso está (o mesmo usado pelos [resource endpoints do PrivateLink](#aws-privatelink-vpc-endpoint-services)).
- **Resource configuration:** descreve o recurso: um **RDS** (pelo ARN), um **IP** ou um **nome DNS**, com as portas. É associada à service network, como um service.
- Os clientes da service network passam a alcançar o recurso por TCP, sem regras de camada 7 nem auth policies de requisição. O controle é por security groups e pelo compartilhamento via RAM.

**Duas formas de uma VPC se conectar à service network:**

| | **VPC association** | **Service network endpoint** |
|---|---|---|
| O que é | Associação direta da VPC à service network | Um **VPC endpoint** (tipo *service network*) com **IPs da própria VPC** |
| Quem alcança | Só recursos **dentro** da VPC associada (o IP link-local não sai da VPC) | Também tráfego vindo de **on-premises** (VPN/DX), de VPCs **pareadas** e do **Transit Gateway** |
| Service networks por VPC | **Uma** | **Várias** (um endpoint para cada) |
| Usa | Security groups da associação | Security groups do endpoint (via PrivateLink) |

[↑ Índice](#índice)

### VPC Lattice vs. PrivateLink e Transit Gateway

Os três conectam coisas entre VPCs, mas em **camadas** diferentes:

![Diagrama VPC Lattice - Transit Gateway vs. PrivateLink vs. VPC Lattice](./img/amazon-vpc-lattice/amazon-vpc-lattice-06.png)

| | **Transit Gateway / peering** | **PrivateLink** | **VPC Lattice** |
|---|---|---|---|
| Camada | 3 (rede) | 4 (transporte, um serviço) | 7 (aplicação) e TCP via resource configurations |
| O que conecta | **Redes inteiras** | **Um serviço** atrás de um NLB | **Muitos serviços** por uma associação |
| CIDRs sobrepostos | Não | Sim | Sim |
| Direção | Bidirecional | Unidirecional (consumidor → serviço) | Cliente → service |
| Roteamento por caminho/header | Não | Não | **Sim** |
| Autorização por IAM | Não | Endpoint policy (simples) | **Auth policies por requisição** |
| Melhor para | On-premises, inspeção centralizada, conectividade geral entre VPCs | Expor um serviço a muitos consumidores, SaaS, serviços AWS | Microsserviços entre muitas contas e VPCs, zero trust entre serviços |

Eles **se complementam**. É comum ter Transit Gateway para conectividade de rede e on-premises, PrivateLink para serviços AWS e SaaS e VPC Lattice para a comunicação entre os microsserviços.

[↑ Índice](#índice)

### Dicas para a prova

- "Microsserviços em **muitas contas e VPCs**, com **CIDRs sobrepostos**, precisam se comunicar sem gerenciar peering, Transit Gateway ou load balancers" → **VPC Lattice**.
- "Autorizar chamadas entre serviços pela **identidade IAM**, por **caminho** ou **método**" → **auth policies** do VPC Lattice (auth type `AWS_IAM`, requisições assinadas com **SigV4**).
- "Restringir todos os services aos principals da **organização**" → auth policy da **service network** com `aws:PrincipalOrgID`.
- "Migrar gradualmente um monolito para microsserviços / **canary** / **blue/green** sem mudar o cliente" → regras com **target groups ponderados** no VPC Lattice.
- "Serviços em **EC2, ECS, EKS e Lambda** expostos com um modelo único" → target groups do VPC Lattice (EKS via **AWS Gateway API Controller**).
- "Time central controla a rede de serviços; times de produto publicam os próprios serviços" → **service network** na conta de rede compartilhada via **RAM**; services associados pelas contas donas.
- "Targets não recebem tráfego do VPC Lattice" → **security group do target** precisa liberar a **managed prefix list** do VPC Lattice.
- "Acesso a um **banco RDS** ou recurso **TCP** em outra conta, junto com os services" → **resource configuration** + **resource gateway** associados à service network.
- "Clientes **on-premises** precisam chamar services do VPC Lattice" ou "uma VPC precisa de **várias** service networks" → **service network endpoint** (VPC endpoint).
- "Expor **um** serviço TCP a muitos consumidores, ou consumir um SaaS" → **PrivateLink**. "Conectividade de rede completa e com on-premises" → **Transit Gateway**.

[↑ Índice](#índice)

## AWS Site-to-Site VPN

### Contexto: VPN e IPsec

Uma empresa com **data center** (ou escritórios e filiais) quase sempre precisa que essas redes conversem com as VPCs de forma **privada**: o servidor `192.168.1.10` do data center acessando o banco `10.0.1.20` da VPC como se estivessem na mesma rede. Existem dois caminhos:

- **Um "cabo" dedicado** entre o data center e a AWS: é o [Direct Connect](#aws-direct-connect). É estável e rápido, mas leva **semanas ou meses** para ser instalado e custa mais.
- **Usar a internet**, que o data center já tem. O problema é que a internet é uma rede **pública**:
  - qualquer equipamento no meio do caminho poderia **ler ou alterar** os pacotes;
  - os IPs privados ([RFC 1918](#contexto-endereços-ip-e-notação-cidr)) **não trafegam** na internet. Os roteadores da internet descartam pacotes com destino `10.x.x.x`.

A **VPN** (*Virtual Private Network*, rede privada virtual) resolve isso: ela cria uma rede privada **por cima** da internet. A técnica central é o **túnel**:

1. O roteador do data center pega o pacote original (com IPs privados) e o **criptografa inteiro**.
2. Ele **embrulha** esse pacote criptografado dentro de um **pacote novo**, com IPs **públicos** de origem (o roteador) e de destino (o endpoint VPN da AWS). Isso é o **encapsulamento**.
3. O pacote novo atravessa a internet normalmente. Quem interceptar vê apenas os IPs públicos e dados embaralhados.
4. O endpoint da AWS **desembrulha** e descriptografa o pacote e entrega o original à VPC, com os endereços privados intactos.

Para as duas redes, é como se houvesse um **cabo privado** ligando uma à outra: esse "cabo virtual" é o túnel.

![Diagrama Site-to-Site VPN - Túnel IPsec e encapsulamento](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-01.png)

**IPsec** (*IP Security*) é o conjunto de protocolos padrão que a AWS usa para esses túneis:

- **IKE** (*Internet Key Exchange*): é a "negociação" antes de enviar dados. Os dois lados **se autenticam** (com uma senha compartilhada, a ***pre-shared key***, ou com **certificados**) e combinam as chaves de criptografia. A AWS suporta **IKEv1** e **IKEv2**.
- **ESP** (*Encapsulating Security Payload*): é o protocolo que criptografa e protege cada pacote de dados dentro do túnel.
- **Portas que o firewall do data center precisa liberar:** UDP **500** (IKE), UDP **4500** (*NAT traversal*, usado quando o roteador está atrás de um NAT) e o protocolo IP **50** (ESP).

Existem dois tipos de VPN, e a AWS tem um serviço para cada:

| Tipo | Conecta | Serviço AWS |
|---|---|---|
| **Site-to-site** (rede a rede) | Uma **rede inteira** (data center, filial) a outra rede (a VPC). Os usuários não instalam nada: o roteador faz tudo | **AWS Site-to-Site VPN** (esta seção) |
| **Acesso remoto** (cliente a rede) | Um **computador** individual (notebook de um funcionário) a uma rede | [AWS Client VPN](#aws-client-vpn) |

[↑ Índice](#índice)

### O que é o Site-to-Site VPN

O **AWS Site-to-Site VPN** é o serviço gerenciado que cria túneis **IPsec** entre a sua rede e a AWS. Ele tem quatro componentes:

![Diagrama Site-to-Site VPN - Componentes: customer gateway, VPN connection e virtual private gateway](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-02.png)

- **Customer gateway device:** o equipamento **físico ou de software** no seu data center que fala IPsec (um roteador ou firewall da Cisco, Juniper, Palo Alto, Fortinet, pfSense etc.). A AWS **não gerencia** esse equipamento.
- **Customer gateway (CGW):** um **recurso na AWS** que apenas **descreve** o seu equipamento:
  - o **IP público** dele (que deve ser estático). Com autenticação por **certificado** (emitido por uma CA privada do AWS Private CA), o IP pode ser omitido, o que é útil quando ele é dinâmico;
  - o **ASN** (número que identifica a sua rede no BGP, explicado na [próxima subseção](#roteamento-estático-vs-dinâmico-bgp)).
- **Lado AWS da VPN** (onde os túneis terminam):
  - **Virtual private gateway (VGW):** o "roteador VPN" de **uma única VPC**. Ele é criado e **anexado** à VPC (uma VPC tem no máximo um VGW). Tem um ASN próprio (padrão da Amazon ou escolhido por você).
  - **Transit Gateway:** a VPN vira um **attachment** do [Transit Gateway](#integração-com-direct-connect-e-vpn) e alcança **todas** as VPCs ligadas a ele. É o recomendado para mais de uma VPC e o único que suporta ECMP e Accelerated VPN.
  - **Cloud WAN:** a VPN também pode terminar diretamente em uma [core network do Cloud WAN](#aws-cloud-wan).
- **VPN connection:** a ligação entre o customer gateway e o VGW (ou Transit Gateway). Cada VPN connection cria **sempre 2 túneis**:
  - cada túnel tem um **endpoint público da AWS** diferente, em **AZs diferentes**. Se uma AZ ou um endpoint falhar, o outro túnel continua;
  - cada túnel tem opções próprias: versão do IKE, algoritmos de criptografia, pre-shared key, *Dead Peer Detection* (detecção de que o outro lado parou de responder) e o ***startup action*** (por padrão, **o seu equipamento inicia** a negociação; é possível configurar a **AWS para iniciar**).
  - A AWS gera um **arquivo de configuração** pronto para os principais fabricantes, para você aplicar no seu equipamento.

**Depois que os túneis sobem, ainda faltam três coisas** (a causa mais comum de "a VPN está UP mas nada funciona"):

1. **Route tables das subnets:** uma rota para o CIDR do data center apontando para o VGW (manual ou por *route propagation*, veja abaixo).
2. **Security groups e NACLs:** liberar o tráfego vindo do CIDR do data center.
3. **Firewall e rotas do data center:** liberar e rotear o CIDR da VPC pelo túnel.

**Custo e desempenho:**

- Cobrança **por hora de VPN connection** (cerca de US$ 0,05/h em us-east-1) + **data transfer out** da AWS (como o tráfego para a internet). Não há equipamento nem contrato com operadora.
- Até **1,25 Gbps** e cerca de 140 mil pacotes por segundo **por túnel**. Desde 2025, VPNs no **Transit Gateway** ou no **Cloud WAN** podem usar ***large bandwidth tunnels*** de até **5 Gbps** por túnel (não disponível no VGW nem com Accelerated VPN). Para a prova, o número clássico continua sendo **1,25 Gbps**.
- A latência e a banda **variam** com a internet: não há garantia, ao contrário do Direct Connect.

> **Obs:** também existe a **Private IP VPN**: túneis IPsec que passam **por dentro do Direct Connect** usando IPs privados, para criptografar o tráfego da conexão dedicada. Ela é tratada na subseção de [criptografia do Direct Connect](#criptografia).

[↑ Índice](#índice)

### Roteamento estático vs. dinâmico (BGP)

Com o túnel no ar, cada lado precisa saber **quais redes existem do outro lado** para montar as suas rotas. A VPC precisa saber que `192.168.0.0/16` fica atrás do VGW, e o data center precisa saber que `10.0.0.0/16` fica atrás do túnel. Há duas formas de informar isso:

- **Roteamento estático:** você **digita** os prefixos (CIDRs) do data center na VPN connection, e configura no seu equipamento os prefixos da AWS. Nada muda sozinho.
- **Roteamento dinâmico com BGP:** os roteadores **conversam** e **anunciam** uns aos outros as redes que conhecem.
  - **BGP** (*Border Gateway Protocol*) é o protocolo que os roteadores da própria internet usam para trocar rotas entre operadoras. Cada lado diz "eu alcanço estas redes", e o outro monta as rotas a partir disso.
  - Cada rede que fala BGP é identificada por um **ASN** (*Autonomous System Number*). Redes privadas usam ASNs da faixa privada (como **64512 a 65534**). O seu lado e o lado AWS precisam de ASNs **diferentes**.
  - Na VPN da AWS, roda **uma sessão BGP dentro de cada túnel**, usando IPs internos do túnel da faixa `169.254.x.x/30`.
  - Se um túnel cai, a sessão BGP dele cai junto, as rotas dele são **retiradas** e o tráfego passa para o outro túnel **automaticamente**.

![Diagrama Site-to-Site VPN - Roteamento estático vs. BGP](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-03.png)

**Route propagation:** é uma opção da **route table da subnet**. Ligada, ela faz o VGW **inserir sozinho** na route table as rotas que conhece (as aprendidas por BGP e também as rotas estáticas da VPN connection). Sem ela, você adiciona as rotas à mão. No Transit Gateway, o equivalente é a **propagação** do attachment VPN nas route tables do TGW.

**Quando o mesmo destino chega por mais de um caminho** (por exemplo, VPN e Direct Connect anunciando `192.168.0.0/16`), a VPC escolhe nesta ordem:

1. A rota **mais específica** vence ([longest prefix match](#longest-prefix-match-rotas-mais-específicas)): `192.168.1.0/24` ganha de `192.168.0.0/16`, venha de onde vier.
2. **Rotas estáticas** da route table vencem rotas **propagadas**.
3. Entre rotas propagadas pelo VGW: rotas BGP do **Direct Connect** > rotas **estáticas da VPN** > rotas **BGP da VPN**.
4. Entre rotas BGP de VPN para o mesmo prefixo: o menor **AS_PATH** (caminho com menos "saltos" entre redes).

Essa ordem explica o padrão "**Direct Connect principal e VPN de backup**": com o mesmo prefixo, o Direct Connect sempre vence, e a VPN só assume se ele cair. Para preferir um túnel ou uma VPN sobre outra, o data center usa ***AS_PATH prepending***: repete o próprio ASN no anúncio do caminho reserva, que assim parece "mais longo" e menos atraente.

**Limites:** a quantidade de rotas que o seu equipamento pode anunciar por BGP para uma VPN no VGW é **limitada (cerca de 100)**. Com muitas redes no data center, **sumarize** (anuncie `10.0.0.0/8` em vez de centenas de `/24`).

[↑ Índice](#índice)

### Acesso à internet e alta disponibilidade

**Acesso à internet passando pela VPN**

A VPN costuma levantar duas perguntas: o data center pode usar a **saída para a internet da VPC**? E a VPC pode sair para a internet **pelo data center**?

![Diagrama Site-to-Site VPN - Acesso à internet pela VPN](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-04.png)

- **Data center → VPN → NAT Gateway ou IGW da VPC: não funciona.** O NAT Gateway e o Internet Gateway **não atendem tráfego que chegou por VPN, Direct Connect ou peering**. É a mesma regra de *edge-to-edge* vista no [VPC Peering](#configurações-inválidas-sobreposição-transitividade-e-edge-to-edge).
- **Data center → VPN → NAT instance: funciona.** A NAT instance é uma EC2 comum: ela recebe o pacote, troca o IP de origem pelo dela e o reenvia. Para a AWS, o tráfego saindo para a internet é da instância.
- **VPC → VPN → data center → internet: funciona.** Basta a rota `0.0.0.0/0 → vgw` na subnet privada. É usado quando a política da empresa exige que **toda** a saída para a internet passe pelo **firewall corporativo** (com o custo de latência e de banda da VPN).
- **Com Transit Gateway**, o data center pode usar os NAT Gateways de uma [egress VPC](#compartilhamento-via-ram-e-arquiteturas-multi-conta): o tráfego entra na egress VPC pelo **attachment do TGW**, não por uma VPN da VPC, então a restrição acima não se aplica.

**Alta disponibilidade**

![Diagrama Site-to-Site VPN - Alta disponibilidade com dois customer gateways](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-05.png)

- **O lado AWS já é redundante:** 2 túneis, em endpoints de AZs diferentes.
- **Configure sempre os 2 túneis.** A AWS faz **manutenções** em um túnel de cada vez. Com apenas um túnel configurado, a VPN cai durante a manutenção.
- **O ponto fraco é o seu lado.** Com um único roteador e um único link de internet, uma falha neles derruba tudo. O desenho recomendado é:
  - **2 customer gateway devices** (de preferência com **provedores de internet diferentes**);
  - **2 VPN connections** (uma para cada dispositivo), somando **4 túneis**;
  - **BGP** para que o failover seja automático.
- **Monitoramento:**
  - métricas do CloudWatch por túnel: **`TunnelState`** (1 = UP, 0 = DOWN), **`TunnelDataIn`** e **`TunnelDataOut`**. Um alarme em `TunnelState` avisa quando um túnel cai;
  - **logs dos túneis** no CloudWatch Logs, com os detalhes da negociação IKE/IPsec e do BGP, para descobrir **por que** um túnel não sobe;
  - **AWS Health**, que avisa sobre manutenções programadas nos endpoints.

[↑ Índice](#índice)

### Accelerated Site-to-Site VPN e ECMP

**O problema da banda:** cada túnel tem limite de cerca de **1,25 Gbps**, e na VPN padrão só **um** túnel carrega o tráfego de cada vez (o outro é reserva). Para mais banda, a solução é usar **várias VPNs ao mesmo tempo**.

![Diagrama Site-to-Site VPN - Accelerated VPN e ECMP no Transit Gateway](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-06.png)

- **ECMP** (*Equal-Cost Multi-Path*, "vários caminhos de mesmo custo"): quando o BGP aprende o mesmo destino por vários túneis igualmente bons, o roteador **divide o tráfego** entre todos eles, em vez de escolher um só.
  - Exemplo: 2 VPN connections × 2 túneis = 4 túneis × 1,25 Gbps ≈ **5 Gbps** agregados.
  - A divisão é **por fluxo** (cada conexão TCP/UDP fica sempre no mesmo túnel, para não chegar fora de ordem). Por isso **um único fluxo** nunca passa do limite de um túnel.
  - **Exige:** **Transit Gateway** (ou Cloud WAN) com suporte a ECMP habilitado, **BGP**, e um equipamento no data center que também faça ECMP. O **VGW não faz ECMP**.
- **Accelerated Site-to-Site VPN:** em vez de atravessar a internet inteira até a Region, os túneis terminam na **edge location** da AWS mais próxima do data center, usando a rede do [Global Accelerator](compute-and-load-balancing.md#aws-global-accelerator). De lá, o tráfego segue pelo **backbone da AWS**.
  - Ganho: menos saltos pela internet pública, com **latência menor e mais estável** e menos perda de pacotes. Faz diferença quando o data center está **longe** da Region (por exemplo, filial na Ásia acessando us-east-1).
  - Requisitos: só para VPNs no **Transit Gateway** (não no VGW), escolhido **na criação** da VPN connection (não dá para converter uma VPN existente), e com custo adicional do Global Accelerator.

[↑ Índice](#índice)

### AWS VPN CloudHub

Uma empresa com **várias filiais** pode querer que elas conversem **entre si**, e não só com a AWS, sem contratar links dedicados entre todas. O **AWS VPN CloudHub** usa o **VGW** como **hub** (ver [hub-and-spoke](#contexto-topologia-hub-and-spoke)) para isso:

![Diagrama Site-to-Site VPN - AWS VPN CloudHub](./img/aws-site-to-site-vpn/aws-site-to-site-vpn-07.png)

- Cada filial tem um **customer gateway** com **ASN BGP único** e uma VPN connection para o **mesmo VGW**.
- O VGW **re-anuncia** via BGP, para cada filial, as rotas que aprendeu das outras. Assim, São Paulo aprende que `192.168.30.0/24` (Recife) é alcançável pela VPN, e o tráfego entre as duas passa pelo VGW.
- **Requisitos:** BGP, ASNs diferentes por filial e **CIDRs sem sobreposição**.
- Não é um recurso separado: é só o comportamento do VGW com várias VPNs. Paga-se apenas as VPN connections e o tráfego. Também funciona misturando filiais por VPN e por Direct Connect no mesmo VGW.
- **Limitação:** o tráfego entre filiais vai pela **internet**, sem garantia de latência ou banda. Hoje, o mesmo resultado pode ser obtido com **Transit Gateway**, que dá mais controle (route tables, segmentação), ou com **Cloud WAN** para redes globais.

[↑ Índice](#índice)

### Dicas para a prova

- "Conectar o data center à VPC **rapidamente** e com **baixo custo**, pela internet, com criptografia" → **Site-to-Site VPN**.
- "Conexão com **banda e latência consistentes**" ou "**tráfego muito alto**" → **Direct Connect**, não VPN.
- "Direct Connect com **backup** de baixo custo" → **Site-to-Site VPN** como reserva, com **BGP** (o Direct Connect é preferido para o mesmo prefixo).
- "Precisa de conectividade **imediata** enquanto o Direct Connect é instalado (semanas)" → **VPN** agora e Direct Connect depois.
- "Túneis UP, mas as instâncias não respondem" → falta **rota** para o CIDR on-premises (route propagation ou rota manual para o VGW), ou **security group/NACL** bloqueando o CIDR do data center.
- "Um túnel cai periodicamente e a conexão é interrompida" → manutenção da AWS: configurar **os dois túneis** e usar **BGP** para failover.
- "VPN sem **ponto único de falha** do lado do cliente" → **2 customer gateway devices**, **2 VPN connections** (4 túneis) e BGP.
- "Rotas do data center mudam com frequência" ou "failover automático" → **roteamento dinâmico (BGP)**. "Equipamento não suporta BGP" → **rotas estáticas**.
- "VPN com **mais de 1,25 Gbps**" → várias VPN connections no **Transit Gateway** com **ECMP** (exige BGP). O **VGW não suporta ECMP**.
- "VPN de usuários **distantes da Region** com latência alta e instável" → **Accelerated Site-to-Site VPN** (exige Transit Gateway e precisa ser definida na criação).
- "Conectar **várias VPCs** a uma mesma VPN" → **VPN no Transit Gateway**. Uma VPN no **VGW** só alcança **a própria VPC**: ela **não** chega às VPCs pareadas (sem *edge-to-edge*).
- "**Filiais** precisam se comunicar entre si pela AWS, com baixo custo" → **AWS VPN CloudHub** (VGW + várias VPNs com ASNs diferentes) ou Transit Gateway.
- "Data center deve usar o **NAT Gateway** da VPC para sair para a internet via VPN" → **não funciona**. Usar **NAT instance**, uma **egress VPC** via Transit Gateway ou a saída do próprio data center.
- "**Toda** saída para a internet deve passar pelo firewall corporativo" → rota `0.0.0.0/0` para o **VGW**/Transit Gateway na VPC.
- "Equipamento do cliente com **IP dinâmico** ou exigência de autenticação por **certificado**" → customer gateway com **certificado** do AWS Private CA, em vez de pre-shared key.
- "Ser alertado quando a VPN cair" → alarme do CloudWatch na métrica **`TunnelState`**. "Descobrir por que o túnel não sobe" → **logs dos túneis** no CloudWatch Logs.

[↑ Índice](#índice)

> **Ver também:** [Route 53 Resolver: DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) (inbound e outbound endpoints, forwarding rules).

## AWS Client VPN

### Contexto: acesso remoto de usuários

O [Site-to-Site VPN](#aws-site-to-site-vpn) liga **redes inteiras** (o data center, uma filial) à AWS: o roteador faz o túnel, e as pessoas daquela rede não precisam fazer nada. Mas há um outro problema: o **funcionário** que trabalha **de casa**, de um hotel ou de um café precisa acessar recursos **privados** da VPC (um banco de dados, uma aplicação interna, um servidor via SSH), e não está em nenhuma rede da empresa.

Abrir esses recursos para a internet não é opção. As soluções tradicionais têm limites:

- **Bastion host** (ver [Acesso administrativo](#acesso-administrativo-bastion-host-e-alternativas)): serve para SSH ou RDP em servidores, mas não para um analista usar a aplicação interna pelo navegador ou uma ferramenta de banco de dados.
- **VPN corporativa no data center**: o usuário entra na rede do data center e chega à AWS pelo Site-to-Site VPN. Funciona, mas todo o tráfego dá uma volta pelo data center, e os servidores de VPN de lá precisam aguentar todos os usuários.

A **VPN de acesso remoto** (*client-to-site*) resolve isso: um **programa no computador** do usuário (o **cliente VPN**) cria um túnel criptografado até a rede da empresa. Enquanto conectado, o notebook se comporta como se estivesse **dentro** da rede, com um IP privado dela. O **AWS Client VPN** é esse serviço, gerenciado pela AWS e terminando diretamente na VPC.

[↑ Índice](#índice)

### O que é o Client VPN

O **AWS Client VPN** é um serviço de VPN de acesso remoto **gerenciado** e **elástico** (escala sozinho com o número de usuários). Ele é baseado em **OpenVPN**, um padrão aberto de VPN que usa **TLS** (a mesma criptografia do HTTPS) em vez de IPsec.

![Diagrama Client VPN - Visão geral](./img/aws-client-vpn/aws-client-vpn-01.png)

**Componentes:**

- **Client VPN endpoint:** o recurso central, criado em uma Region. É nele que os clientes se conectam. Na criação, você define:
  - o **client CIDR**: a faixa de IPs entregue aos notebooks conectados (entre `/12` e `/22`, por exemplo `172.16.0.0/22`). Ela **não pode se sobrepor** ao CIDR da VPC nem às redes que serão acessadas, e não pode ser alterada depois;
  - o método de **autenticação**, o certificado de servidor (no **ACM**), os **servidores DNS** entregues aos clientes (por exemplo, o Resolver da VPC, para resolver private hosted zones) e o transporte: **UDP 1194** ou **TCP 443** (útil em redes que só liberam HTTPS).
- **Target network association:** a associação do endpoint a uma **subnet** da VPC. Cada subnet associada recebe uma **ENI** do endpoint, por onde o tráfego dos usuários entra na VPC. Associe subnets em **AZs diferentes** (uma por AZ) para alta disponibilidade. Todas as associações de um endpoint ficam na **mesma VPC**.
- **Security groups:** aplicados às ENIs do endpoint. Os recursos de destino podem liberar o acesso referenciando esse security group.
- **Cliente:** o **AWS-provided client** (Windows, macOS, Linux) ou **qualquer cliente OpenVPN**. O usuário importa um **arquivo de configuração** (`.ovpn`), que pode ser baixado por um **portal de autoatendimento** (*self-service portal*).

**Source NAT:** o tráfego do usuário sai da ENI com o **IP da ENI**, não com o IP do client CIDR. Para a VPC, quem acessa o banco é `10.0.1.50` (a ENI), e não `172.16.0.5` (o notebook). Isso tem duas consequências:

- os security groups de destino liberam a **ENI** (ou o security group dela), não o client CIDR;
- o acesso funciona **através** de peering, VPN e Transit Gateway (ver [Cenários de acesso](#cenários-de-acesso)).

**O caminho de uma conexão** passa por várias verificações, e cada uma pode bloquear o acesso:

![Diagrama Client VPN - Etapas de uma conexão: autenticação, authorization rules e rotas](./img/aws-client-vpn/aws-client-vpn-02.png)

1. **Autenticação** (quem é você?). Três opções:

   | Método | Como funciona | Quando usar |
   |---|---|---|
   | **Mutual authentication** (certificados) | Servidor e cliente apresentam **certificados** emitidos pela mesma CA (importados no ACM). Cada usuário ou dispositivo tem o seu | Sem diretório de usuários; autenticar o **dispositivo** |
   | **Active Directory** | Usuário e senha do AD, via **AWS Directory Service** (AWS Managed Microsoft AD ou AD Connector para um AD on-premises). Suporta **MFA** | A empresa já usa AD |
   | **Federada (SAML 2.0)** | Login no **provedor de identidade** (IAM Identity Center, Okta, Microsoft Entra ID), com o MFA dele | Single sign-on com o IdP corporativo |

   O certificado mútuo pode ser **combinado** com AD ou SAML: o usuário precisa ter o certificado **e** fazer login.
2. **Client connect handler** (opcional): uma **função Lambda** chamada a cada nova conexão, que decide se ela é aceita. Serve para regras próprias: checar a postura do dispositivo, horário, localização ou bloquear um usuário específico.
3. **Authorization rules:** definem **quais redes** cada usuário pode acessar. Cada regra liga um **CIDR de destino** a um **grupo** (do AD ou do IdP SAML) ou a **todos os usuários**. Funcionam como um firewall por grupo: o grupo "DBAs" acessa a subnet dos bancos, o grupo "Desenvolvedores" acessa a VPC inteira.
4. **Route table do endpoint:** define **por qual subnet associada** o tráfego para cada destino sai. A rota da VPC local é criada automaticamente na associação. As outras (peering, on-premises, internet) você adiciona.
5. **Security groups e rotas da VPC:** depois de entrar pela ENI, o tráfego segue as regras normais da VPC: o security group do destino e a route table da subnet.

> **Obs:** authorization rules e rotas são **independentes**. A rota diz **por onde** o tráfego vai; a authorization rule diz **quem pode** ir. Um destino só funciona com **os dois**. "Usuário conecta, mas não acessa nada" quase sempre é falta de authorization rule ou de rota.

**Split tunnel:**

![Diagrama Client VPN - Full tunnel vs. split tunnel](./img/aws-client-vpn/aws-client-vpn-03.png)

- **Full tunnel (padrão):** **todo** o tráfego do notebook vai pelo túnel, inclusive sites da internet. A empresa pode inspecionar tudo, mas paga por todo esse tráfego e o usuário tem mais latência.
- **Split tunnel:** só o tráfego para os destinos da **route table do endpoint** vai pelo túnel; o resto (YouTube, e-mail pessoal) sai direto pela internet do usuário. Reduz custo de data transfer e melhora o desempenho.

**Operação e custo:**

- **Connection logs** no **CloudWatch Logs**: quem conectou, quando, de qual IP e por quanto tempo (útil para auditoria).
- **Duração máxima da sessão** configurável (8 a 24 horas), **banner** de login exibido no cliente e opção de permitir **client-to-client** (usuários conectados se comunicando entre si).
- **Custo:** **por hora de cada subnet associada** + **por hora de cada conexão ativa** (cerca de US$ 0,10/h por associação e US$ 0,05/h por conexão em us-east-1), além do data transfer. Associações paradas custam mesmo sem usuários conectados.

[↑ Índice](#índice)

### Cenários de acesso

O endpoint fica associado a **uma VPC**, mas os usuários podem alcançar muito mais que ela. A regra é sempre a mesma: **rota** na route table do endpoint (saindo pela subnet associada) + **authorization rule** para o destino + **route table da subnet associada** sabendo chegar lá.

![Diagrama Client VPN - Cenários de acesso: peering, on-premises, internet e Transit Gateway](./img/aws-client-vpn/aws-client-vpn-04.png)

| Cenário | O que configurar |
|---|---|
| **Recursos da própria VPC** | Nada além da associação (a rota local é automática) e de uma authorization rule para o CIDR da VPC |
| **VPC pareada** (peering) | Rota no endpoint para o CIDR da VPC pareada; authorization rule; a subnet associada com rota para o peering; o security group da VPC pareada liberando os IPs da VPC associada |
| **On-premises** | Rota no endpoint para o CIDR do data center; authorization rule; a VPC conectada ao data center por **Site-to-Site VPN** ou **Direct Connect** |
| **Internet** (full tunnel) | Rota `0.0.0.0/0` no endpoint; authorization rule para `0.0.0.0/0`; a subnet associada com rota para um **NAT Gateway** ou **Internet Gateway** |
| **Várias VPCs via Transit Gateway** | Rota no endpoint para os CIDRs das outras VPCs; authorization rules; a subnet associada com rota para o **Transit Gateway**. É o desenho mais escalável: um único endpoint em uma VPC central dá acesso a toda a rede |

**Por que isso funciona, se peering e VPN não são transitivos?** Por causa do **source NAT**: o tráfego sai da ENI com um IP **da VPC associada**. Para a VPC pareada, o data center ou o NAT Gateway, o pacote vem de **dentro** da VPC associada, e não "de fora". Por isso a regra de [edge-to-edge](#configurações-inválidas-sobreposição-transitividade-e-edge-to-edge) não bloqueia.

[↑ Índice](#índice)

### Client VPN vs. AWS Verified Access

A VPN segue o modelo de **perímetro**, também chamado de "castelo e fosso": quem está **dentro** da rede é confiável, quem está fora não. O usuário autentica **uma vez**, recebe um IP da rede e passa a alcançar tudo que as regras de rede permitem.

Esse modelo tem problemas conhecidos:

- **Acesso amplo demais:** quem precisa de uma única aplicação acaba com acesso de rede a muitas outras.
- **Confiança avaliada só na conexão:** se o notebook for comprometido depois de conectar, ele continua dentro da rede.
- **Movimento lateral:** um atacante que entra na VPN pode explorar outros sistemas a partir dali.

O modelo **zero trust** ("confiança zero") inverte a lógica: **nunca confiar por estar na rede, sempre verificar**. Cada acesso a cada aplicação é avaliado com base em **quem é o usuário** e **em que estado está o dispositivo**, independentemente de onde ele está.

![Diagrama Client VPN - VPN (perímetro) vs. Verified Access (zero trust)](./img/aws-client-vpn/aws-client-vpn-05.png)

O **AWS Verified Access** é o serviço de zero trust da AWS:

- **Sem VPN:** o usuário acessa as aplicações web pelo **navegador**, por uma URL. Para aplicações **não HTTP** (SSH, RDP, bancos de dados, TCP em geral, suportadas desde 2025), ele usa um ***connectivity client*** da AWS.
- **Trust providers:** as fontes de informação usadas na decisão:
  - de **identidade**: **IAM Identity Center** ou qualquer IdP **OIDC** (Okta, Microsoft Entra ID etc.);
  - de **dispositivo**: ferramentas de gestão e segurança de endpoints (**Jamf**, **CrowdStrike**, **JumpCloud**), que informam se o computador está atualizado, criptografado, com antivírus etc.
- **Políticas por aplicação**, escritas em **Cedar** (linguagem de políticas da AWS), avaliadas a **cada requisição**. Exemplo: "o grupo Financeiro acessa o app financeiro, somente de dispositivos gerenciados com risco baixo".
- **Endpoints:** a aplicação fica atrás de um **ALB**, **NLB**, **ENI** ou, para acesso não HTTP, um endpoint RDS ou uma faixa de IPs (CIDR).
- **Logs** detalhados de cada requisição e integração com o **AWS WAF**.

| | **AWS Client VPN** | **AWS Verified Access** |
|---|---|---|
| Modelo | Perímetro: o usuário **entra na rede** | Zero trust: o usuário acessa **uma aplicação** |
| Granularidade | Redes (CIDRs), por grupo | Aplicação, por requisição |
| Verificação | Na conexão | A cada requisição, incluindo a postura do dispositivo |
| Cliente | Cliente VPN (OpenVPN) | **Navegador** (HTTP) ou connectivity client (TCP) |
| Melhor para | Acesso amplo à rede, protocolos variados, administradores e ferramentas que precisam de IP na rede | Aplicações internas para muitos usuários (funcionários, terceiros), sem dar acesso à rede |

[↑ Índice](#índice)

### Dicas para a prova

- "Funcionários remotos precisam acessar recursos **privados** da VPC de qualquer lugar" → **AWS Client VPN**.
- "Conectar a **rede** do data center ou de uma filial" → **Site-to-Site VPN**, não Client VPN.
- "Autenticar usuários remotos com o **Active Directory** corporativo" → Client VPN com **AD** (AWS Managed Microsoft AD ou **AD Connector**).
- "Autenticar com o **IdP** corporativo (Okta, Entra ID) e MFA" → Client VPN com **autenticação federada (SAML 2.0)**.
- "Usuários diferentes devem acessar **redes diferentes**" → **authorization rules** por grupo do AD ou do IdP.
- "Usuário conecta à VPN, mas **não acessa** o recurso" → falta **authorization rule**, **rota** na route table do endpoint, ou o **security group** do destino não libera a ENI do endpoint.
- "Usuários remotos precisam acessar uma **VPC pareada**, o **data center** ou **várias VPCs**" → rotas no endpoint + authorization rules (+ Transit Gateway para muitas VPCs). Funciona por causa do **source NAT**.
- "Reduzir o custo e a latência: só o tráfego da AWS deve passar pela VPN" → **split tunnel**.
- "Todo o tráfego de internet dos usuários deve ser inspecionado pela empresa" → **full tunnel** com rota `0.0.0.0/0` para NAT Gateway/IGW (ou para um firewall).
- "Bloquear conexões com regras próprias (postura do dispositivo, horário)" → **client connect handler** (Lambda).
- "Auditar quem se conectou à VPN e quando" → **connection logs** no CloudWatch Logs.
- "Alta disponibilidade do Client VPN" → associar **subnets em várias AZs**.
- "Usuário em rede que só libera HTTPS" → Client VPN com **TCP 443**.
- "Acesso a aplicações internas **sem VPN**, com verificação de **identidade e postura do dispositivo** a cada requisição (**zero trust**)" → **AWS Verified Access**.
- "Terceiros ou parceiros precisam de **uma** aplicação interna, sem acesso à rede" → **Verified Access**.

[↑ Índice](#índice)

## AWS Direct Connect

### Contexto: conexão dedicada vs. internet

O [Site-to-Site VPN](#aws-site-to-site-vpn) resolve a conexão com o data center usando a **internet**, que é rápida de configurar e barata. Mas a internet é uma rede **compartilhada**:

- entre o data center e a AWS, o pacote passa por **vários roteadores de empresas diferentes** (provedor local, operadoras, pontos de troca de tráfego);
- o caminho pode **mudar** a qualquer momento, e cada trecho é dividido com milhões de outros usuários;
- o resultado é **latência variável** (ora 20 ms, ora 80 ms), **perda de pacotes** em horários de pico e **banda sem garantia**.

Para muitas cargas isso não importa. Mas há casos em que importa:

- **grandes volumes** de dados (backup, migração, replicação de banco);
- **latência estável** (sistemas de trading, voz e vídeo, bancos de dados acessados do data center);
- **exigências regulatórias** de não trafegar pela internet pública.

A alternativa é um **cabo dedicado**: em vez de compartilhar a estrada pública, a empresa tem uma **pista exclusiva** até a AWS. O **AWS Direct Connect** (DX) é essa conexão física dedicada entre a sua rede e a rede da AWS.

![Diagrama Direct Connect - Internet vs. conexão dedicada](./img/aws-direct-connect/aws-direct-connect-01.png)

| | **Site-to-Site VPN** | **Direct Connect** |
|---|---|---|
| Meio | Internet pública (com túnel IPsec) | Fibra **dedicada** + backbone da AWS |
| Tempo para ficar pronto | **Minutos** | **Semanas a meses** |
| Banda | ~1,25 Gbps por túnel | 50 Mbps a **400 Gbps** (e mais com LAG) |
| Latência | Variável | **Estável e previsível** |
| Criptografia | Sim (IPsec) | **Não**, por padrão (ver [Criptografia](#criptografia)) |
| Custo | Baixo (por hora + data transfer de internet) | Porta por hora + data transfer **mais barato** que o da internet |

[↑ Índice](#índice)

### O que é o Direct Connect

**Como a conexão física funciona:**

![Diagrama Direct Connect - Conexão física: data center, DX location e Region](./img/aws-direct-connect/aws-direct-connect-02.png)

- **Direct Connect location:** um prédio de **colocation** (data center neutro, como Equinix ou Ascenty) onde a AWS tem roteadores próprios, numa área cercada chamada ***cage***. Cada Region tem várias locations associadas, e elas ficam **fora** dos data centers da AWS.
- **Cross-connect:** o **cabo de fibra** que liga, dentro da location, o seu roteador (ou o de um parceiro) à porta do roteador da AWS. É feito pela própria colocation.
- **Última milha:** se a sua empresa **não tem equipamento** na location (o caso mais comum), uma **operadora** ou **parceiro AWS** leva um circuito do seu data center até lá.
- **Backbone da AWS:** da location em diante, o tráfego segue pela rede privada global da AWS até as Regions.

**Como pedir uma conexão** (por isso leva tempo):

1. No console, você pede a conexão escolhendo a **location** e a **velocidade**.
2. A AWS reserva uma porta e emite a **LOA-CFA** (*Letter of Authorization – Connecting Facility Assignment*), um documento que autoriza a ligação naquela porta.
3. Você entrega a LOA-CFA à colocation (ou ao parceiro), que faz o **cross-connect**.
4. Com o cabo ligado, você cria as **virtual interfaces** e configura o **BGP** no seu roteador.

O processo leva **semanas a meses**, principalmente pela última milha. Se a conectividade é necessária **antes**, a resposta da prova é **Site-to-Site VPN** enquanto o Direct Connect não fica pronto.

**Requisitos do seu roteador:** fibra **monomodo**, suporte a **BGP** (com autenticação MD5) e a **VLANs 802.1Q** (marcação que permite dividir um cabo em várias redes lógicas, usada pelas VIFs a seguir).

**Custo:**

- **por hora de porta** (varia com a velocidade);
- **data transfer out** (da AWS para o data center) com preço por GB **menor** que o de saída para a internet;
- **data transfer in** (para a AWS) é **gratuito**;
- além disso, os custos da operadora ou do parceiro (última milha, cross-connect).

**Monitoramento:** métricas do CloudWatch por conexão (`ConnectionState`, `ConnectionBpsEgress`, `ConnectionBpsIngress`, erros) e por VIF. O **teste de failover** do console derruba temporariamente as sessões BGP de uma VIF para validar que o caminho reserva funciona.

[↑ Índice](#índice)

### Virtual Interfaces (VIF)

Uma conexão física é só um "cabo". Para usá-lo, você cria **virtual interfaces** (VIFs): **conexões lógicas** dentro do cabo, cada uma com a sua **VLAN** (o número que separa o tráfego de cada VIF no mesmo cabo) e a sua própria **sessão BGP**. É como dividir uma rodovia em faixas com destinos diferentes.

![Diagrama Direct Connect - Private, public e transit VIF](./img/aws-direct-connect/aws-direct-connect-03.png)

| VIF | Para onde vai | Endereços | Uso típico |
|---|---|---|---|
| **Private VIF** | Um **VGW** (uma VPC, na Region da location) ou um **Direct Connect Gateway** (VPCs de várias Regions e contas) | IPs **privados** | Acessar recursos das VPCs |
| **Public VIF** | Os **endpoints públicos** da AWS (S3, DynamoDB, SQS, APIs...) em **todas as Regions** | IPs **públicos** (seus ou fornecidos pela AWS) | Acessar serviços públicos da AWS sem passar pela internet; **base para VPN sobre DX** |
| **Transit VIF** | Um **Direct Connect Gateway** associado a **Transit Gateways** | IPs **privados** | Acessar **muitas VPCs** através do Transit Gateway |

Detalhes que caem na prova:

- **A public VIF não dá acesso à internet.** Ela só alcança os prefixos **da AWS**. Pela BGP, a AWS anuncia os prefixos públicos dela, e você controla o alcance com **BGP communities** (marcações nos anúncios): `7224:9100` (só a Region local), `7224:9200` (o continente) e `7224:9300` (global).
- **Limites por conexão dedicada:** até **50** VIFs public e private e até **4** transit VIFs. Uma **hosted connection** tem **1** VIF.
- **MTU:** private VIF suporta *jumbo frames* de **9001** bytes, e transit VIF de **8500** bytes. Quadros maiores reduzem o overhead em transferências grandes.
- **Hosted VIF:** o dono de uma conexão pode criar uma VIF e **entregá-la a outra conta** AWS. É assim que um parceiro ou a conta de rede de uma empresa compartilha a mesma conexão física.

[↑ Índice](#índice)

### Tipos de conexão

![Diagrama Direct Connect - Dedicated vs. hosted connection](./img/aws-direct-connect/aws-direct-connect-04.png)

| | **Dedicated connection** | **Hosted connection** |
|---|---|---|
| O que é | Uma **porta física exclusiva** no roteador da AWS | Uma **fatia** da conexão de um **parceiro AWS Direct Connect** |
| Velocidades | **1, 10, 100 ou 400 Gbps** | **50 Mbps a 25 Gbps** |
| Como pedir | Diretamente à **AWS**, no console | Ao **parceiro**, que cria a conexão na sua conta (você aceita) |
| VIFs | Até 50 (+4 transit) | **1** |
| LAG e MACsec | Sim | Não |
| Mudar a velocidade | Nova conexão | Pedir ao parceiro |
| Tempo | Mais demorado | Geralmente mais rápido (o parceiro já está na location) |

**Como escolher na prova:** banda **abaixo de 1 Gbps** ou pressa → **hosted**. **Muitas VIFs**, LAG, MACsec ou banda muito alta → **dedicated**.

[↑ Índice](#índice)

### Criptografia

O Direct Connect é **privado** (só o seu tráfego passa pela sua porta), mas **não é criptografado**. Quem tiver acesso físico aos cabos ou equipamentos no caminho poderia, em tese, ler os pacotes. Muitas aplicações já usam **TLS**, mas quando a exigência é criptografar **todo** o tráfego de rede, há três opções:

![Diagrama Direct Connect - Criptografia: VPN sobre DX e MACsec](./img/aws-direct-connect/aws-direct-connect-05.png)

- **IPsec VPN sobre public VIF:** uma [Site-to-Site VPN](#aws-site-to-site-vpn) normal, cujos túneis vão até os **IPs públicos** do VGW ou do Transit Gateway. A diferença é que esses IPs são alcançados **pela public VIF**, e não pela internet. É a resposta clássica da prova: **"DX com criptografia" → VPN sobre public VIF**.
- **Private IP VPN sobre transit VIF:** túneis IPsec com **IPs privados**, dentro de uma transit VIF, terminando em um **Transit Gateway**. Dispensa a public VIF (e os IPs públicos), o que agrada a equipes de segurança.
- **MACsec** (IEEE 802.1AE): criptografia na **camada 2** (enlace), feita pelo **hardware** do seu roteador e do roteador AWS, em **velocidade de linha**, sem perda de banda. Só em conexões **dedicadas** de **10, 100 ou 400 Gbps**, em locations compatíveis, e o seu roteador precisa suportar.

Diferenças importantes:

- A **VPN** criptografa de **ponta a ponta** (do seu roteador até o VGW/TGW), mas fica limitada à banda dos túneis (~1,25 Gbps cada; mais banda com **ECMP** no Transit Gateway).
- O **MACsec** usa a banda toda, mas criptografa **só o enlace** entre o seu roteador e o da AWS na location.

[↑ Índice](#índice)

### Link Aggregation Groups (LAG)

Uma **LAG** junta várias conexões dedicadas em **uma conexão lógica**, usando o protocolo **LACP** (*Link Aggregation Control Protocol*). Exemplo: 4 conexões de 10 Gbps viram 1 conexão de 40 Gbps, e as VIFs são criadas **na LAG**.

![Diagrama Direct Connect - Link Aggregation Group](./img/aws-direct-connect/aws-direct-connect-06.png)

- **Regras:** todas as conexões com a **mesma velocidade**, na **mesma location** e terminando no **mesmo dispositivo** da AWS. Até **4** conexões de 1 ou 10 Gbps, ou **2** de 100 ou 400 Gbps.
- **Minimum links:** o número mínimo de conexões ativas para a LAG continuar no ar. Se ficar abaixo disso, a **LAG inteira** é desativada, e o BGP leva o tráfego para outro caminho (outra LAG ou location). Isso evita que 40 Gbps de tráfego sejam espremidos em uma única conexão de 10 Gbps.
- **A LAG aumenta a banda, mas não é alta disponibilidade.** Como tudo fica na mesma location e no mesmo dispositivo AWS, uma falha da location ou do dispositivo derruba a LAG inteira. Para resiliência, ver [Alta disponibilidade](#alta-disponibilidade).

[↑ Índice](#índice)

### Direct Connect Gateway

Sem nada a mais, uma **private VIF** só alcança **um VGW**, de **uma VPC**, na **Region associada à location**. Uma empresa com VPCs em várias Regions e contas precisaria de uma VIF para cada uma.

O **Direct Connect Gateway** (DXGW) resolve isso. É um recurso **global** que fica entre as VIFs e os gateways das VPCs:

![Diagrama Direct Connect - Direct Connect Gateway com VGWs e Transit Gateways em várias Regions](./img/aws-direct-connect/aws-direct-connect-07.png)

- **Private VIF → DXGW → VGWs:** uma única VIF alcança VGWs de **qualquer Region** (exceto China) e de **outras contas** (a conta dona do VGW aceita a associação).
- **Transit VIF → DXGW → Transit Gateways:** cada DXGW pode se associar a até **6** Transit Gateways (em Regions diferentes), e cada Transit Gateway conecta centenas de VPCs. É o desenho padrão de empresas grandes (ver [Transit Gateway: integração com Direct Connect e VPN](#integração-com-direct-connect-e-vpn)).
- **Allowed prefixes:** em cada associação, você define quais CIDRs da AWS são **anunciados** ao data center (por exemplo, um resumo `10.0.0.0/8` em vez de cada VPC).
- **O DXGW não é um roteador de trânsito:**
  - VPCs associadas ao mesmo DXGW **não** conversam entre si através dele (para isso, Transit Gateway ou peering);
  - dois data centers ligados ao mesmo DXGW **não** conversam entre si através dele (a menos que o **SiteLink** esteja ligado);
  - os CIDRs das VPCs associadas **não podem se sobrepor**.

**SiteLink:** usa o **backbone global da AWS** como uma **WAN privada** entre os seus escritórios e data centers. O tráfego vai de uma DX location a outra pelo caminho mais curto, **sem passar por nenhuma Region ou VPC**.

![Diagrama Direct Connect - SiteLink entre escritórios](./img/aws-direct-connect/aws-direct-connect-08.png)

- É ligado **por VIF** (private ou transit) conectada a um DXGW.
- Cobrança **por hora** (por VIF com SiteLink) e **por GB** trafegado entre locations.
- É uma alternativa a contratar links MPLS ou internacionais entre os sites. Na prova: **"conectar filiais em continentes diferentes usando a rede da AWS, sem passar pelas VPCs" → SiteLink**.

[↑ Índice](#índice)

### Alta disponibilidade

Uma conexão Direct Connect é **um cabo**, em **um prédio**, em **um roteador** de cada lado. Qualquer um desses pontos pode falhar: rompimento de fibra, queda de energia na location, manutenção no roteador. Por isso a AWS publica modelos de resiliência (o *Direct Connect Resiliency Toolkit*, que guia a criação deles no console):

![Diagrama Direct Connect - Modelos de alta disponibilidade](./img/aws-direct-connect/aws-direct-connect-09.png)

| Modelo | Desenho | Protege contra | SLA |
|---|---|---|---|
| **Desenvolvimento e teste** | 1 conexão, 1 location | Nada | Sem SLA de resiliência |
| **Alta resiliência** | 1 conexão em cada uma de **2 locations** | Falha de uma location inteira | **99,9%** |
| **Resiliência máxima** | **2 conexões** em cada uma de **2 locations**, em **dispositivos AWS separados** (e, idealmente, 2 data centers) | Falha de location, de dispositivo e de conexão | **99,99%** |
| **DX + VPN de backup** | 1 (ou mais) conexão DX + **Site-to-Site VPN** | Falha do DX, com banda reduzida | — |

**Como o failover funciona:** tudo depende do **BGP**. Quando um caminho cai, a sessão BGP dele cai junto, as rotas são retiradas e o tráfego vai para o caminho que sobrou.

- **Detecção rápida:** por padrão, o BGP pode levar até ~90 segundos para perceber uma falha. Com **BFD** (*Bidirectional Forwarding Detection*, um "batimento cardíaco" a cada fração de segundo entre os roteadores), a detecção cai para menos de 1 segundo. A AWS já ativa o BFD do lado dela; você precisa ativar no seu roteador.
- **DX vs. VPN para o mesmo prefixo:** a AWS sempre prefere o **Direct Connect** (ver a [ordem de preferência de rotas](#roteamento-estático-vs-dinâmico-bgp)). A VPN só carrega tráfego se o DX cair. Atenção: anuncie pela VPN prefixos **iguais ou menos específicos** que os do DX; um prefixo mais específico pela VPN venceria pelo *longest prefix match*.
- **Ativo/passivo entre duas conexões DX:**
  - para o tráfego **do data center para a AWS**, o seu roteador escolhe o caminho (por exemplo, com *local preference*);
  - para o tráfego **da AWS para o data center**, você influencia a AWS com **AS_PATH prepending** (o caminho reserva parece mais longo) ou com as **communities de local preference** da AWS: `7224:7100` (baixa), `7224:7200` (média) e `7224:7300` (alta).
- **VPN de backup: custo × banda.** É muito mais barata que uma segunda conexão DX, mas tem banda menor (~1,25 Gbps por túnel) e latência variável. Serve quando a aplicação **tolera** desempenho pior durante a falha.

[↑ Índice](#índice)

### Dicas para a prova

- "Conexão com **latência consistente**, **banda dedicada** e **sem passar pela internet**" → **Direct Connect**.
- "Precisa de conectividade **imediatamente**, mas o Direct Connect leva semanas" → **Site-to-Site VPN** agora, Direct Connect depois (e a VPN vira backup).
- "Transferir **dezenas de TB** com frequência entre o data center e a AWS, reduzindo custo de transferência" → **Direct Connect** (data transfer out mais barato e banda estável).
- "Acessar **S3/DynamoDB** (endpoints públicos) pelo Direct Connect, sem internet" → **public VIF**. Para acesso **privado** ao S3 via DX, **interface endpoint** do S3 alcançado por **private/transit VIF**.
- "Acessar VPCs em **várias Regions** e **contas** com uma única conexão" → **Direct Connect Gateway** (private VIF para VGWs, ou transit VIF para Transit Gateways).
- "Centenas de VPCs acessíveis pelo Direct Connect" → **transit VIF + DX Gateway + Transit Gateway**.
- "Criptografar o tráfego do Direct Connect" → **IPsec VPN sobre public VIF** (ou **Private IP VPN** sobre transit VIF). "Criptografia em **velocidade de linha**, 10/100/400 Gbps" → **MACsec**.
- "Banda **abaixo de 1 Gbps** ou provisionamento rápido via parceiro" → **hosted connection**.
- "Mais banda que uma única conexão" → **LAG** (mesma velocidade, mesma location). "LAG deve desligar se a capacidade cair demais" → **minimum links**.
- "Resiliência **máxima** / SLA de **99,99%**" → **2 conexões em cada uma de 2 locations**, em dispositivos separados. "Resistir à falha de **uma location**" → conexões em **2 locations** (99,9%).
- "Backup de **baixo custo** para o Direct Connect" → **Site-to-Site VPN** com BGP (o DX é preferido; a VPN assume na falha).
- "Failover lento entre conexões DX" → habilitar **BFD** no roteador do cliente.
- "Preferir uma conexão DX sobre outra para o tráfego **vindo da AWS**" → **AS_PATH prepending** ou **communities de local preference** (`7224:7300` alta).
- "Limitar a public VIF aos serviços **da Region local**" → BGP community `7224:9100`.
- "Escritórios em **continentes diferentes** se comunicando pelo backbone da AWS, sem passar pelas VPCs" → **SiteLink**.
- "VPC A e VPC B associadas ao mesmo DX Gateway não se comunicam" → comportamento **esperado**: o DXGW não é transitivo. Usar Transit Gateway ou peering.

[↑ Índice](#índice)

> **Ver também:** [Route 53 Resolver: DNS híbrido](compute-and-load-balancing.md#route-53-resolver-dns-híbrido) (inbound e outbound endpoints, forwarding rules).

## VPC Flow Logs

### O que são os VPC Flow Logs

**Contexto:** quando algo não conecta ("a aplicação não alcança o banco", "o parceiro não consegue acessar a API"), ou quando a segurança pergunta "quem acessou esta instância ontem à noite?", é preciso saber **que tráfego passou pela rede**. Em um data center, a equipe de rede olha os logs do firewall ou dos roteadores. Na VPC, não há equipamento para acessar: a resposta são os **VPC Flow Logs**.

A palavra-chave é **fluxo** (*flow*): uma conversa identificada por **origem, destino, portas e protocolo** (ex: `203.0.113.12:49152 → 10.0.1.20:22 via TCP`). O flow log registra um **resumo** de cada fluxo em uma janela de tempo: quantos pacotes e bytes passaram e se o tráfego foi **aceito ou rejeitado**.

> **Obs:** pense numa **conta de telefone detalhada**: ela mostra quem ligou para quem, quando e por quanto tempo, mas **não grava a conversa**. O flow log também **nunca registra o conteúdo** dos pacotes. Para capturar o conteúdo, a ferramenta é o [Traffic Mirroring](#traffic-mirroring).

![Diagrama VPC Flow Logs - Níveis de captura e destinos](./img/vpc-flow-logs/vpc-flow-logs-01.png)

**Onde ligar (nível):**

- **VPC:** registra todas as ENIs da VPC.
- **Subnet:** registra todas as ENIs da subnet.
- **ENI:** registra uma interface específica.

O flow log é sempre coletado **por ENI**. Ligar na VPC ou na subnet só aplica a configuração a todas as ENIs dela, inclusive as criadas depois. Também valem para as ENIs que a AWS cria por você: **NAT Gateway, ELB, RDS, Lambda em VPC, VPC endpoints**. O **Transit Gateway** tem flow logs próprios, com o mesmo formato.

**Configurações:**

- **Filtro:** `ACCEPT` (só aceito), `REJECT` (só rejeitado) ou `ALL`.
- **Intervalo de agregação:** **10 minutos** (padrão) ou **1 minuto**. Os registros não são em tempo real: chegam ao destino alguns minutos depois.
- **Destinos:**
  - **CloudWatch Logs:** consultas rápidas (Logs Insights), metric filters e alarmes; mais caro para grandes volumes;
  - **S3:** armazenamento barato e de longo prazo, em texto ou **Parquet** (formato colunar, menor e mais rápido de consultar), com partições por hora; consultas com **Athena**;
  - **Amazon Data Firehose:** entrega quase em tempo real para OpenSearch, ferramentas de terceiros (Splunk, Datadog) ou **outra conta**.
- **Formato:** o padrão (versão 2) ou um **formato customizado** com campos extras (ver abaixo).

**O que não aparece nos flow logs:**

- tráfego para o **DNS da Amazon** (Route 53 Resolver);
- consultas ao **metadata da instância** (`169.254.169.254`) e ao **Time Sync Service** (`169.254.169.123`);
- DHCP e ativação de licença do Windows;
- tráfego para o **IP reservado do roteador** da VPC.

Para registrar consultas DNS, use os **Route 53 Resolver query logs**.

**Custo:** cobrança por **GB de log gerado** (como *vended logs*) e pelo armazenamento no destino. Ligar `ALL` em uma VPC grande, com destino CloudWatch Logs, pode ficar caro. S3 com Parquet costuma ser o mais econômico.

[↑ Índice](#índice)

### Sintaxe e troubleshooting de security groups e NACLs

**Formato padrão (versão 2):** cada linha é um registro, com os campos separados por espaço:

![Diagrama VPC Flow Logs - Anatomia de um registro](./img/vpc-flow-logs/vpc-flow-logs-02.png)

```
version account-id interface-id srcaddr dstaddr srcport dstport protocol packets bytes start end action log-status
2 123456789012 eni-0a1b2c3d 203.0.113.12 10.0.1.20 49152 22 6 20 4249 1735660800 1735660860 REJECT OK
```

Campos que mais caem na prova:

- **srcaddr / dstaddr** e **srcport / dstport:** quem falou com quem, em qual porta. A porta alta do lado do cliente (49152) é uma **porta efêmera**, escolhida pelo sistema operacional para receber a resposta (ver [Segurança: security groups e NACLs](#segurança-security-groups-e-nacls)).
- **protocol:** número do protocolo IP: **6 = TCP**, **17 = UDP**, **1 = ICMP** (ping).
- **action:** **ACCEPT** ou **REJECT**, a decisão dos **security groups e NACLs**.
- **log-status:**
  - **OK**: registro normal;
  - **NODATA**: não houve tráfego na janela;
  - **SKIPDATA**: registros perdidos por erro ou limite interno.

Com o **formato customizado** (versões 3 a 5), você escolhe os campos e pode incluir:

- **vpc-id, subnet-id, instance-id**;
- **tcp-flags**: SYN, FIN, RST; muitos SYN sem resposta indicam uma varredura de portas;
- **pkt-srcaddr / pkt-dstaddr**: os IPs **originais** do pacote, essenciais em NAT Gateway e load balancers;
- **flow-direction**: ingress ou egress;
- **traffic-path**: por onde o tráfego saiu (IGW, NAT, TGW, gateway endpoint...);
- **pkt-src-aws-service / pkt-dst-aws-service**: indica se o outro lado é um serviço AWS, como S3 ou DynamoDB.

**Troubleshooting: o problema está no security group ou na NACL?**

O flow log mostra **que** o tráfego foi rejeitado, mas não **qual** controle rejeitou. Para descobrir, lembre a diferença entre os dois:

- **Security group é stateful:** se a requisição de entrada foi permitida, a resposta sai **automaticamente**, sem regra de saída.
- **NACL é stateless:** a entrada e a saída são avaliadas **separadamente**, e a resposta precisa de uma regra própria (normalmente as portas efêmeras 1024-65535).

![Diagrama VPC Flow Logs - Diagnóstico de security group vs. NACL](./img/vpc-flow-logs/vpc-flow-logs-03.png)

| O que o flow log mostra | Conclusão |
|---|---|
| Requisição de **entrada ACCEPT** e resposta de **saída REJECT** | **NACL** (de saída) bloqueando a resposta. Um SG nunca bloquearia a resposta de uma conexão aceita |
| Requisição de **entrada REJECT** | **Security group** ou **NACL de entrada**. Verifique os dois |
| Requisição de **saída ACCEPT** e resposta de **entrada REJECT** (instância iniciando a conexão) | **NACL** (de entrada) bloqueando a resposta |
| Nenhum registro do fluxo | O tráfego **não chegou** à ENI: rota errada, DNS, tráfego fora do escopo do flow log ou o filtro de captura excluindo |

> **Obs:** para apontar **exatamente** qual componente bloqueia (SG, NACL, rota, gateway), sem esperar tráfego real, use o [Reachability Analyzer](#reachability-analyzer). O flow log mostra o que **aconteceu**; o Reachability Analyzer mostra o que **aconteceria** e por quê.

[↑ Índice](#índice)

### Arquiteturas de análise

**Flow logs do NAT Gateway e os campos pkt-\***

Um caso clássico é descobrir **quem gera o tráfego** que passa pelo NAT Gateway. Ele cobra por GB processado, e a conta às vezes sobe sem explicação. O problema é que, na ENI do NAT, o `srcaddr` e o `dstaddr` mostram o **próprio NAT** em parte dos registros. Os campos **pkt-srcaddr / pkt-dstaddr** mostram os IPs reais do pacote:

![Diagrama VPC Flow Logs - Flow logs do NAT Gateway com pkt-srcaddr e pkt-dstaddr](./img/vpc-flow-logs/vpc-flow-logs-04.png)

- Somando os bytes por **IP interno**, você descobre as instâncias que mais usam o NAT.
- Com **pkt-dst-aws-service** = `S3` ou `DYNAMODB`, você encontra tráfego que deveria usar um **gateway endpoint gratuito** e está pagando processamento no NAT (ver [NAT Gateway vs. VPC endpoints](#nat-gateway-vs-vpc-endpoints)).

**Formas de analisar os flow logs:**

![Diagrama VPC Flow Logs - Arquiteturas de análise](./img/vpc-flow-logs/vpc-flow-logs-05.png)

| Necessidade | Arquitetura |
|---|---|
| Análise **histórica**, grandes volumes, **baixo custo** | Flow logs no **S3** (Parquet + partições por hora) → consultas SQL no **Athena** → dashboards no **QuickSight** |
| Investigação **rápida** de um problema | **CloudWatch Logs Insights** (consultas sobre os logs recentes) |
| **"Quem mais"** em tempo quase real (top talkers, IPs mais rejeitados) | **CloudWatch Contributor Insights** sobre o log group |
| **Alertar** sobre um padrão (ex: muitos REJECT na porta 22) | **Metric filter** no CloudWatch Logs → **alarme** → **SNS** |
| Ferramenta de busca ou **SIEM** (Splunk, Datadog, OpenSearch) | **Amazon Data Firehose** → OpenSearch ou parceiro |
| Centralizar logs de **várias contas** | Flow logs entregues em um **bucket S3** (ou Firehose) de uma **conta de log** central |

Outros serviços que usam flow logs:

- **GuardDuty:** analisa flow logs, CloudTrail e DNS por um **fluxo próprio e independente**. Ele **não precisa** que você habilite flow logs, e habilitá-los não muda nada para ele.
- **Amazon Security Lake:** coleta flow logs de toda a organização e os normaliza no formato **OCSF** (padrão aberto de eventos de segurança).
- **Amazon Detective:** usa flow logs para investigar incidentes.

[↑ Índice](#índice)

### Dicas para a prova

- "Registrar o tráfego **aceito e rejeitado** de uma VPC, subnet ou instância" → **VPC Flow Logs** (nível VPC, subnet ou ENI).
- "Ver o **conteúdo** dos pacotes" → **Traffic Mirroring**, não flow logs (flow logs só têm metadados).
- "Entrada **ACCEPT** e saída **REJECT** para o mesmo fluxo" → **NACL** bloqueando a resposta (NACL é stateless; libere as portas efêmeras).
- "Analisar flow logs de **meses** com o menor custo" → entregar no **S3** em **Parquet** com partições e consultar com **Athena**.
- "Alertar quando houver muitas conexões rejeitadas em uma porta" → flow logs no **CloudWatch Logs** + **metric filter** + **alarme**.
- "Identificar as instâncias que mais geram tráfego" → **CloudWatch Contributor Insights** (ou Athena).
- "Descobrir quais instâncias geram o custo do **NAT Gateway**" → flow logs da ENI do NAT com **pkt-srcaddr/pkt-dstaddr** (formato customizado).
- "Tráfego para S3 passando pelo NAT Gateway" → identificar com flow logs (**pkt-dst-aws-service**) e criar um **gateway endpoint**.
- "Enviar flow logs para um **SIEM** de terceiros ou para **outra conta**" → **Amazon Data Firehose** (ou S3 central).
- "Flow logs não mostram as consultas **DNS**" → comportamento esperado: usar **Route 53 Resolver query logs**.
- "Precisa habilitar flow logs para o **GuardDuty** funcionar?" → **não**, o GuardDuty tem fonte própria.
- "Ver o tráfego entre VPCs que passa pelo hub" → **Transit Gateway Flow Logs**.

[↑ Índice](#índice)

## Diagnóstico de rede: Reachability Analyzer, Network Access Analyzer e Traffic Mirroring

Os [VPC Flow Logs](#vpc-flow-logs) mostram o tráfego que **aconteceu**. Muitas vezes, porém, a pergunta é outra:

- "Por que a instância A **não consegue** falar com o banco B?"
- "**Existe** algum caminho da internet até os servidores de cartão de crédito?"
- "Preciso ver o **conteúdo** dos pacotes para investigar um ataque."

A AWS tem uma ferramenta para cada uma delas.

### Reachability Analyzer

O **VPC Reachability Analyzer** responde: **"a origem X alcança o destino Y?"** E, se não alcança, **onde** o caminho quebra.

![Diagrama Diagnóstico de rede - Reachability Analyzer](./img/network-diagnostics/network-diagnostics-01.png)

- **Como funciona:** você informa a **origem** e o **destino** (instâncias, ENIs, Internet Gateway, VPC endpoints, peering, Transit Gateway, VPN gateway, load balancers ou um IP), o **protocolo** e a **porta**. Ele cria um **modelo da configuração** da rede (rotas, security groups, NACLs, gateways) e calcula se existe caminho.
- **Nenhum pacote é enviado.** É uma **análise estática**: funciona mesmo com as instâncias desligadas e sem gerar tráfego de teste.
- **Resultado:**
  - **Reachable:** mostra o caminho **salto a salto** (SG de saída → route table → NACL → peering → NACL → SG de entrada);
  - **Not reachable:** aponta o **componente exato** que bloqueia, com um *explanation code* (ex: "o security group sg-0db não permite entrada TCP 5432 desta origem").
- **Multi-conta:** analisa caminhos entre contas da **AWS Organizations** (a partir da conta de gerenciamento ou de um administrador delegado).
- **Uso típico:**
  - troubleshooting ("por que não conecta?");
  - **validar uma mudança** antes ou depois de aplicar (ex: em um pipeline de IaC);
  - provar que dois ambientes **não** se alcançam.
- **Custo:** cobrança **por análise**.

[↑ Índice](#índice)

### Network Access Analyzer

O **Network Access Analyzer** responde a uma pergunta diferente: **"quais caminhos de rede violam esta regra?"**, olhando a rede **inteira**, e não um único par origem/destino.

![Diagrama Diagnóstico de rede - Network Access Analyzer](./img/network-diagnostics/network-diagnostics-02.png)

- **Network Access Scope:** você descreve, em JSON, um tipo de acesso que **não deveria existir**:
  - **MatchPaths:** origem, destino e tipo de recurso no caminho (ex: da **internet** até recursos com a tag `data=pci`);
  - **ExcludePaths:** caminhos aceitáveis (ex: os que passam por um **load balancer**).
  - A AWS oferece **escopos prontos** (ex: todo acesso a partir de um Internet Gateway), e você pode criar os seus.
- **Findings:** cada caminho encontrado que corresponde ao escopo vira um finding, com os detalhes do caminho (IGW → subnet → instância, porta aberta).
- **Como o Reachability Analyzer**, ele analisa a **configuração** e não envia pacotes.
- **Uso típico:** **compliance e segmentação**. Exemplos:
  - provar ao auditor que o ambiente de cartões (**PCI**) não é alcançável pela internet nem pelo ambiente de desenvolvimento;
  - verificar periodicamente que "**só** o ALB recebe tráfego da internet";
  - verificar que "**produção** não fala com **desenvolvimento**".

| | **Reachability Analyzer** | **Network Access Analyzer** |
|---|---|---|
| Pergunta | "A alcança B? Se não, por quê?" | "Quais caminhos violam esta regra?" |
| Escopo | **Um par** origem/destino | A rede **inteira** (contas, VPCs) |
| Uso principal | **Troubleshooting** de conectividade | **Auditoria**, compliance, segmentação |

[↑ Índice](#índice)

### Traffic Mirroring

Às vezes não basta saber **quem** falou com **quem** (flow logs): é preciso ver **o que** foi dito, ou seja, o **conteúdo** dos pacotes. Ferramentas de **IDS/IPS** (*Intrusion Detection/Prevention System*, que procuram assinaturas de ataques no tráfego), como Suricata e Zeek, precisam dos pacotes inteiros. Em um data center, isso é feito com uma porta "espelho" no switch. Na VPC, a ferramenta é o **Traffic Mirroring**.

![Diagrama Diagnóstico de rede - Traffic Mirroring](./img/network-diagnostics/network-diagnostics-03.png)

- **Mirror source:** a **ENI** cujo tráfego será copiado (de instâncias **Nitro**).
- **Mirror filter:** regras que escolhem o que copiar (direção, protocolo, portas, CIDRs). Exemplo: copiar só a entrada TCP 80/443.
- **Mirror target:** para onde vão as cópias:
  - outra **ENI**;
  - um **Network Load Balancer** (para distribuir entre vários appliances de análise);
  - um **Gateway Load Balancer endpoint**.
  - O destino pode estar em outra VPC ou conta (via peering ou Transit Gateway).
- **Mirror session:** liga origem, filtro e destino. Permite **truncar** os pacotes (copiar só os primeiros bytes) para reduzir volume.
- As cópias viajam encapsuladas em **VXLAN** (UDP **4789**). O tráfego original **não é afetado**: o espelhamento fica **fora do caminho**, sem adicionar latência à aplicação.
- **Custo:** por hora de cada ENI de origem com sessão ativa, mais o tráfego gerado pelas cópias.

> **Obs:** Traffic Mirroring é **passivo** (detecção). Para **bloquear** tráfego em linha (prevenção), o tráfego precisa **passar** por um firewall: [Network Firewall ou Gateway Load Balancer](#inspeção-e-egress-centralizados).

[↑ Índice](#índice)

### Dicas para a prova

- "Descobrir **por que** a instância A não alcança o recurso B, **sem gerar tráfego**" → **VPC Reachability Analyzer**.
- "Validar automaticamente que uma mudança de rede manteve (ou bloqueou) a conectividade" → **Reachability Analyzer** no pipeline.
- "Provar que recursos sensíveis **não são acessíveis pela internet**" ou "identificar acessos de rede **não intencionais** em todas as VPCs" → **Network Access Analyzer**.
- "Auditoria de **segmentação** (PCI, prod × dev)" → **Network Access Analyzer** com Network Access Scopes.
- "Inspecionar o **conteúdo** dos pacotes com IDS de terceiros, sem afetar o tráfego" → **Traffic Mirroring** (destino NLB ou GWLB endpoint).
- "Bloquear tráfego malicioso **em linha**" → **AWS Network Firewall** ou **GWLB** com appliances, não Traffic Mirroring.
- "Saber **quem** falou com **quem** (metadados)" → **VPC Flow Logs**. "**O que** foi dito (conteúdo)" → **Traffic Mirroring**.

[↑ Índice](#índice)

## Inspeção e egress centralizados

### Contexto: inspecionar tráfego em várias VPCs

Security groups e NACLs filtram por **IP e porta**: "permitir TCP 443 de qualquer lugar". Eles não olham o **conteúdo**, então não percebem, por exemplo:

- um ataque escondido dentro de uma requisição HTTPS permitida;
- uma instância comprometida enviando dados para `malicioso.example.com` na porta 443;
- tráfego de um protocolo proibido usando uma porta liberada.

Para isso existem os **firewalls de nova geração** e os **IPS** (*Intrusion Prevention System*), que inspecionam o tráfego e **bloqueiam em linha**. Na AWS, as opções são o [AWS Network Firewall](security.md#aws-network-firewall) (gerenciado) ou **appliances de terceiros** (Palo Alto, Fortinet, Check Point) atrás de um **Gateway Load Balancer**.

O desafio não é ter um firewall, e sim **onde colocá-lo** quando a empresa tem dezenas de VPCs. Antes, dois termos:

![Diagrama Inspeção - Tráfego norte-sul, leste-oeste e híbrido](./img/network-inspection/network-inspection-01.png)

- **Norte-sul:** tráfego que **entra ou sai** da AWS pela internet (usuários acessando a aplicação, servidores chamando APIs externas).
- **Leste-oeste:** tráfego **interno**, entre VPCs ou entre ambientes (ex: desenvolvimento tentando acessar produção).
- **Híbrido:** tráfego com o data center, que recebe o tratamento de um dos dois, conforme a política da empresa.

O objetivo usual é inspecionar tudo **em um ponto central**, com regras únicas, em vez de manter um firewall em cada VPC.

[↑ Índice](#índice)

### Inspection VPC com Transit Gateway

O desenho clássico usa o [Transit Gateway](#aws-transit-gateway) como hub e uma **inspection VPC** dedicada aos firewalls:

![Diagrama Inspeção - Inspection VPC com Transit Gateway e appliance mode](./img/network-inspection/network-inspection-02.png)

1. As VPCs de aplicação (**spokes**) ficam associadas a uma route table do Transit Gateway com uma única rota: `0.0.0.0/0 → attachment da inspection VPC`. Todo tráfego que sai delas vai para a inspeção.
2. Na inspection VPC, a subnet do attachment do TGW envia o tráfego para o **firewall endpoint** (Network Firewall) ou para o **GWLB endpoint** (appliances).
3. Depois de inspecionado, o tráfego volta para o Transit Gateway, que usa a **route table da inspection VPC** (com as rotas de cada spoke) para entregá-lo ao destino final.

Isso cobre **leste-oeste** (VPC A → inspeção → VPC B), **híbrido** (VPN/DX → inspeção → VPC) e, combinado com uma egress VPC, **norte-sul**.

**Appliance mode: o detalhe que mais cai na prova**

- Firewalls são **stateful**: eles precisam ver **os dois sentidos** de uma conexão (ida e volta) para aceitá-la.
- O Transit Gateway, por padrão, tenta manter o tráfego **na mesma AZ de origem**. Se a VPC A está na AZ a e a VPC B na AZ b, a ida pode ser inspecionada pelo firewall da AZ a e a volta pelo firewall da AZ b. O firewall da AZ b recebe uma "resposta" de uma conexão que nunca viu e **descarta** o pacote.
- **Appliance mode**, ligado **no attachment da inspection VPC**, faz o Transit Gateway escolher **uma AZ por fluxo** e usá-la nos dois sentidos (**roteamento simétrico**).

**Novidade (2025):** o **Network Firewall** pode ser anexado **diretamente** ao Transit Gateway, como um attachment próprio. Isso elimina a inspection VPC, as subnets e as rotas dela, e o appliance mode fica sempre ligado. Para appliances de terceiros, a inspection VPC com GWLB continua sendo o caminho.

[↑ Índice](#índice)

### Gateway Load Balancer e appliances de terceiros

Muitas empresas já usam firewalls de um fabricante (Palo Alto, Fortinet, Check Point) e querem as mesmas regras na AWS. Rodar esses appliances em EC2 traz desafios: **escalar** horizontalmente, **distribuir** o tráfego entre eles, **detectar** os que falharam e manter cada conexão sempre no mesmo appliance. O **Gateway Load Balancer** (GWLB) resolve isso:

![Diagrama Inspeção - Gateway Load Balancer, GWLB endpoints e ingress routing](./img/network-inspection/network-inspection-03.png)

- **Camada 3:** recebe **todos** os pacotes IP (qualquer protocolo e porta), não só HTTP ou TCP.
- **Transparente** (*bump-in-the-wire*): não altera IPs de origem e destino. Os pacotes vão aos appliances encapsulados em **GENEVE** (UDP **6081**), um protocolo de túnel que os appliances compatíveis entendem.
- **Health checks** e **stickiness** por fluxo: cada conexão vai sempre para o mesmo appliance, e os appliances com falha saem do pool.
- **GWLB endpoint:** um **VPC endpoint** (via [PrivateLink](#aws-privatelink-vpc-endpoint-services)) criado na VPC que será protegida. O GWLB e os appliances podem ficar em **outra VPC ou conta** (ex: conta de segurança). As **route tables** apontam para o GWLB endpoint para forçar o tráfego pela inspeção.
- **Ingress routing** (*edge association*): uma **route table associada ao Internet Gateway**. Ela faz até o tráfego que **entra** da internet passar pelo GWLB endpoint antes de chegar à aplicação. Por exemplo, a rota `10.0.2.0/24 → gwlbe` no IGW manda o tráfego destinado à subnet da aplicação para a inspeção.

O GWLB pode ser usado tanto **distribuído** (um GWLB endpoint em cada VPC, com ingress routing) quanto **centralizado** (GWLB endpoints na inspection VPC do Transit Gateway).

[↑ Índice](#índice)

### AWS Network Firewall: modelos de implantação

O **AWS Network Firewall** é o firewall gerenciado da AWS: stateful, com IPS (regras compatíveis com **Suricata**), filtro de **domínios** (pelo SNI do TLS ou pelo host HTTP) e escala automática. Os detalhes de regras e políticas estão em [AWS Network Firewall](security.md#aws-network-firewall). Aqui o foco é **onde colocá-lo**:

![Diagrama Inspeção - Network Firewall distribuído, centralizado e anexado ao TGW](./img/network-inspection/network-inspection-04.png)

| Modelo | Como funciona | Quando usar |
|---|---|---|
| **Distribuído** | Um firewall (endpoints em subnets dedicadas) **em cada VPC**, com rotas e ingress routing no IGW | Poucas VPCs, VPCs com internet própria, isolamento máximo por VPC. Não cobre leste-oeste entre VPCs |
| **Centralizado** (inspection VPC) | Firewall em uma inspection VPC ligada ao **Transit Gateway**, com **appliance mode** | Muitas VPCs, inspeção de leste-oeste, norte-sul e híbrido em um só lugar |
| **TGW-attached** (2025) | Firewall anexado **diretamente** ao Transit Gateway | Mesmo caso do centralizado, com menos infraestrutura para manter (sem inspection VPC) |
| **Combinado** | Distribuído para o **ingress** da internet de cada aplicação + centralizado para **egress** e leste-oeste | Ambientes grandes com requisitos diferentes por tipo de tráfego |

Para aplicar as mesmas políticas de firewall em **todas as contas** da organização, use o **AWS Firewall Manager**.

> **Ver também:** [AWS Network Firewall](security.md#aws-network-firewall).

[↑ Índice](#índice)

### Egress VPC: NAT Gateway centralizado

Cada VPC com instâncias privadas precisa de NAT Gateways para sair para a internet, idealmente **um por AZ**. Com dezenas de VPCs, isso significa dezenas de NAT Gateways, cada um com custo **por hora**. A **egress VPC** centraliza a saída (ver também [Transit Gateway: RAM e multi-conta](#compartilhamento-via-ram-e-arquiteturas-multi-conta)):

![Diagrama Inspeção - Egress VPC com firewall e NAT Gateway centralizados](./img/network-inspection/network-inspection-05.png)

- As VPCs de aplicação **não têm** IGW nem NAT. Elas têm uma rota `0.0.0.0/0 → Transit Gateway`.
- O Transit Gateway envia o tráfego para a **egress VPC**, que tem (opcionalmente) um **firewall** para filtrar domínios de saída, os **NAT Gateways** (um por AZ) e o **IGW**.
- Uma rota **blackhole** na route table do Transit Gateway impede que as VPCs usem a egress VPC para falar entre si.
- **Benefícios:**
  - menos NAT Gateways;
  - um **único ponto de controle** da saída (filtro de domínios, logs, IPs de saída conhecidos, úteis para allowlists de parceiros);
  - VPCs de aplicação sem acesso direto à internet.

**Custo: centralizar sempre compensa? Não necessariamente:**

| | NAT em cada VPC | Egress VPC centralizada |
|---|---|---|
| Custo por hora | 1 NAT por AZ **por VPC** (30 VPCs × 2 AZs = 60 NATs) | 1 NAT por AZ **no total** |
| Custo por GB | Processamento do NAT | Processamento do NAT **+ processamento do Transit Gateway** + attachments |
| Compensa quando | Poucas VPCs com **muito** tráfego de saída | **Muitas** VPCs com tráfego moderado |

> **Obs:** o NAT Gateway e o IGW **não atendem** tráfego que chega por VPN, Direct Connect ou peering ([edge-to-edge](#acesso-à-internet-e-alta-disponibilidade)). Mas o tráfego que chega pelo **attachment do Transit Gateway** é atendido normalmente. É isso que torna a egress VPC possível.

[↑ Índice](#índice)

### Dicas para a prova

- "Inspecionar o tráfego **entre VPCs** (leste-oeste) e com o on-premises em um ponto central" → **inspection VPC** + **Transit Gateway** (ou Network Firewall **anexado ao TGW**).
- "Firewall stateful centralizado descarta pacotes de resposta / conexões falham de forma intermitente entre AZs" → habilitar **appliance mode** no attachment da inspection VPC.
- "Usar firewalls de **terceiros** (Palo Alto, Fortinet) com escala automática e alta disponibilidade" → **Gateway Load Balancer** + **GWLB endpoints** (GENEVE, UDP 6081).
- "Inspecionar o tráfego que **entra** da internet antes de chegar à aplicação" → **ingress routing**: route table associada ao **IGW** apontando para o firewall ou GWLB endpoint.
- "Firewall gerenciado com IPS (regras Suricata) e filtro de **domínios** de saída" → **AWS Network Firewall**.
- "Aplicar as mesmas regras de firewall em todas as contas" → **AWS Firewall Manager**.
- "Reduzir o número de NAT Gateways em dezenas de VPCs" → **egress VPC** centralizada com Transit Gateway (+ blackhole para isolar os spokes).
- "Controlar e registrar **toda** a saída para a internet, com IPs de saída fixos" → **egress VPC** (com Network Firewall).
- "Ver o conteúdo do tráfego sem bloqueá-lo (detecção)" → **Traffic Mirroring**. "Bloquear em linha (prevenção)" → **Network Firewall** ou **GWLB**.

[↑ Índice](#índice)

## Custos de transferência de dados

### Como a AWS cobra o tráfego de rede

O tráfego de rede é uma das linhas mais **difíceis de prever** na conta da AWS: ele não aparece em um recurso só, e sim em cobranças espalhadas por **EC2 – Data Transfer**, NAT Gateway, Transit Gateway, endpoints e load balancers. A prova cobra a **lógica** das cobranças, e não os valores exatos. Os valores abaixo são aproximados, de **us-east-1**, e servem para comparar opções.

![Diagrama Custos - Mapa de cobranças de transferência de dados](./img/data-transfer-cost/data-transfer-cost-01.png)

| Tipo de tráfego | Custo aproximado | Observação |
|---|---|---|
| **Entrada** da internet para a AWS | **Grátis** | Vale para quase todos os serviços |
| Mesma AZ, **IP privado** | **Grátis** | Compare AZs entre contas pelo **AZ ID** (`use1-az1`) |
| Mesma AZ, **IP público ou Elastic IP** | ~US$ 0,01/GB em cada sentido | Usar o IP público dentro da Region é cobrado como tráfego entre AZs |
| **Entre AZs** (mesma Region) | ~US$ 0,01/GB **em cada sentido** (0,02 no total) | Inclui tráfego entre AZs via VPC peering |
| **Entre Regions** | ~US$ 0,02/GB (varia por par de Regions) | Cobrado na **saída** da Region de origem |
| **Saída para a internet** | ~US$ 0,09/GB, com desconto por volume | A mais cara. Os primeiros 100 GB/mês são gratuitos |
| Saída pelo **Direct Connect** | ~US$ 0,02/GB (varia por location) | Bem mais barata que a internet |
| Saída pela **Site-to-Site VPN** | Preço de **internet** | + hora da conexão VPN |

**Além do tráfego**, alguns componentes cobram **processamento por GB** que passa por eles:

- NAT Gateway ~US$ 0,045/GB;
- Transit Gateway ~US$ 0,02/GB;
- interface endpoint ~US$ 0,01/GB;
- load balancers por LCU;
- Network Firewall por GB.

Também há o custo de **endereços IPv4 públicos** (~US$ 0,005/h por IP, inclusive os associados a instâncias).

**Princípios para reduzir o custo:**

- **Manter o tráfego na mesma AZ** quando possível (ex: aplicação e cache na mesma AZ), sem abrir mão da alta disponibilidade.
- **Usar IPs privados** dentro da AWS, nunca IPs públicos entre recursos da mesma Region.
- Evitar caminhos com **processamento** desnecessário (NAT e Transit Gateway) para tráfego de alto volume.
- **CloudFront** para conteúdo para a internet: a transferência da origem AWS para o CloudFront é **gratuita**, e a saída do CloudFront costuma ser mais barata que a saída direta.
- **Comprimir** e reduzir a replicação entre Regions ao que for necessário.

[↑ Índice](#índice)

### NAT Gateway vs. VPC endpoints

Um erro comum e caro: instâncias em subnets privadas acessando **S3** ou **DynamoDB** pelo **NAT Gateway**. Cada GB paga o processamento do NAT, mesmo sem nunca sair da AWS.

![Diagrama Custos - NAT Gateway vs. gateway endpoint vs. interface endpoint](./img/data-transfer-cost/data-transfer-cost-02.png)

| Caminho | Custo | Exemplo: 10 TB/mês |
|---|---|---|
| **NAT Gateway** | ~US$ 0,045/h + **US$ 0,045/GB** | ≈ US$ 460 + horas |
| **Gateway endpoint** (S3 e DynamoDB) | **Grátis** | US$ 0 |
| **Interface endpoint** (demais serviços, ou S3 de on-premises) | ~US$ 0,01/h por AZ + **US$ 0,01/GB** | ≈ US$ 100 + horas |

- **S3 e DynamoDB na mesma Region:** sempre **gateway endpoint**. É gratuito e só exige uma rota.
- **Outros serviços** com muito tráfego (ECR, CloudWatch Logs, SQS, KMS): **interface endpoints** custam menos por GB que o NAT. Com pouco tráfego, a **hora** dos endpoints (em cada AZ e em cada VPC) pode custar mais que o NAT. Nesse caso, considere [endpoints centralizados](#acesso-cross-region-e-on-premises).
- **Como descobrir o que passa pelo NAT:** [flow logs do NAT Gateway](#arquiteturas-de-análise) com `pkt-dst-aws-service`.

[↑ Índice](#índice)

### VPC Peering vs. Transit Gateway vs. PrivateLink

| | **VPC Peering** | **Transit Gateway** | **PrivateLink** (interface endpoint) |
|---|---|---|---|
| Custo fixo | **Nenhum** | Por **attachment**/hora (~US$ 0,05) | Por **endpoint**/hora por AZ (~US$ 0,01) + NLB do provider |
| Custo por GB | Só o de transferência: **grátis na mesma AZ**, ~US$ 0,01/GB em cada sentido entre AZs | **~US$ 0,02/GB processado** + transferência | ~US$ 0,01/GB processado + transferência |
| Entre Regions | Taxa entre Regions | Peering de TGW: taxa entre Regions + processamento | Taxa entre Regions (PrivateLink cross-region) |

**Exemplo** (do [comparativo de peering](#custo-desempenho-e-limites)): duas VPCs trocando **10 TB/mês**:

- **Transit Gateway:** ≈ US$ 200 de processamento + US$ 72 de dois attachments ≈ **US$ 270/mês**;
- **Peering na mesma AZ:** **US$ 0**;
- **Peering entre AZs:** ≈ US$ 200.

**Conclusões:**

- Para **pares de VPCs com muito tráfego**, o **peering** é o mais barato, mesmo quando todas as outras VPCs usam Transit Gateway.
- O **Transit Gateway** cobra pela **simplicidade**: ele vale a pena com muitas VPCs ou com conexões híbridas.
- O **PrivateLink** se paga quando expõe **um serviço** a muitos consumidores (sem conectar redes inteiras) ou quando os CIDRs se sobrepõem.
- **VPC Sharing** (subnets compartilhadas via RAM) tem custo de rede **zero** entre as contas, porque todas usam a mesma VPC.

[↑ Índice](#índice)

### Direct Connect vs. VPN vs. internet

Para o tráfego entre o data center e a AWS, a **saída** da AWS (DTO, *data transfer out*) é o que mais pesa:

| | **Internet** | **Site-to-Site VPN** | **Direct Connect** |
|---|---|---|---|
| Custo fixo | — | ~US$ 0,05/h por conexão | **Porta por hora** (ex: 1 Gbps dedicado ~US$ 0,30/h) + operadora/parceiro |
| Saída da AWS (por GB) | ~US$ 0,09 | ~US$ 0,09 (preço de internet) | **~US$ 0,02** (varia por location) |
| Entrada na AWS | Grátis | Grátis | Grátis |

**Exemplo:** **50 TB/mês** saindo da AWS para o data center:

- **Internet ou VPN:** ≈ 50.000 GB × US$ 0,09 (com desconto por volume, ~US$ 0,085 médio) ≈ **US$ 4.300/mês**;
- **Direct Connect:** ≈ 50.000 × US$ 0,02 = **US$ 1.000/mês** + porta (~US$ 220/mês) + circuito da operadora.

Com volumes altos, o Direct Connect costuma **se pagar só pela economia de transferência**, além de trazer latência estável. Com pouco volume, a VPN é mais barata.

> **Obs:** o fluxo de **dados para a AWS** (migrações, backups enviados) é gratuito em qualquer caminho. Por isso, em migrações, o que pesa é o **tempo** de transferência (banda) e não o custo por GB. Grandes volumes únicos podem ir por **Snowball** em vez de rede.

[↑ Índice](#índice)

### Dicas para a prova

- "Conta de **NAT Gateway** alta; instâncias privadas acessam muito o **S3/DynamoDB**" → **gateway endpoint** (gratuito).
- "Muito tráfego de instâncias privadas para **ECR, CloudWatch Logs, SQS**" → **interface endpoints** (mais baratos por GB que o NAT).
- "Custo alto de tráfego **entre AZs**" → colocar os componentes que mais conversam na **mesma AZ** (ex: réplicas de leitura, caches), ou usar serviços que não cobram entre AZs.
- "Instâncias se comunicam pelo **IP público/Elastic IP** dentro da mesma Region" → usar o **IP privado** (o IP público é cobrado mesmo na mesma AZ).
- "Duas VPCs com **muito tráfego** entre si, ligadas ao Transit Gateway" → **VPC peering** direto entre elas (sem processamento do TGW).
- "Contas por camada (app e banco) precisam conversar com **o menor custo**" → **VPC Sharing** (mesma VPC) ou peering na mesma AZ.
- "Grande volume de **saída** da AWS para o data center todos os meses" → **Direct Connect** (DTO mais barato que a internet).
- "Reduzir o custo de entregar conteúdo para usuários na internet" → **CloudFront** (origem AWS → CloudFront é gratuito).
- "Replicação entre Regions encarecendo a conta" → replicar só o necessário (filtros na replicação do S3, compressão).
- "Dezenas de VPCs, cada uma com NAT Gateways ociosos" → **egress VPC** centralizada (avaliando o processamento do TGW).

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
| Rede global em várias Regions, com segmentação consistente e gestão central | **AWS Cloud WAN** (core network policy, segmentos) |
| VPCs novas entram no segmento certo automaticamente | Cloud WAN **attachment policies** por tag |
| Inspeção entre segmentos ou para a internet em várias Regions | Cloud WAN **service insertion** (send-via / send-to) |

[↑ Índice](#índice)

### Acesso privado a serviços

| Pergunta do cenário | Solução |
|---|---|
| Serviços da AWS sem internet / custo de NAT alto com S3 e DynamoDB | [Gateway endpoint ou interface endpoint](#gateway-endpoints-vs-interface-endpoints) |
| Bucket só acessível por uma VPC / bucket policy por IP parou de funcionar / perímetro de dados | [Endpoint policy, `aws:SourceVpce`, `aws:SourceVpc`](#vpc-endpoint-policies) |
| Expor um serviço a muitas VPCs ou contas, com CIDRs sobrepostos, sem acesso à rede do cliente | [AWS PrivateLink](#aws-privatelink-vpc-endpoint-services) |
| S3 a partir do on-premises / endpoints centralizados / outra Region | [Interface endpoint, VPC compartilhada, private hosted zones](#acesso-cross-region-e-on-premises) |
| Microsserviços em muitas contas/VPCs, com CIDRs sobrepostos, sem peering/TGW/load balancers | **Amazon VPC Lattice** |
| Autorizar chamadas entre serviços por identidade IAM, caminho ou método | **Auth policies** do VPC Lattice (SigV4) |
| Canary, blue/green ou migração gradual sem mudar o cliente | VPC Lattice com **target groups ponderados** |
| Banco RDS ou recurso TCP de outra conta junto com os services | **Resource configuration** + resource gateway na service network |
| Clientes on-premises chamando services do VPC Lattice | **Service network endpoint** |

[↑ Índice](#índice)

### Conectividade híbrida

| Pergunta do cenário | Solução |
|---|---|
| Conectar o data center à VPC rápido e barato, pela internet, com criptografia | **Site-to-Site VPN** (túneis IPsec) |
| VPN para várias VPCs com uma única conexão | VPN como attachment do **Transit Gateway** |
| VPN sem ponto único de falha do lado do cliente | **2 customer gateway devices** + 2 VPN connections (4 túneis) + **BGP** |
| Failover automático entre túneis ou rotas on-premises que mudam | Roteamento dinâmico com **BGP** + **route propagation** |
| VPN com mais de 1,25 Gbps | Várias VPNs no Transit Gateway com **ECMP** |
| VPN com latência alta e instável (data center longe da Region) | **Accelerated Site-to-Site VPN** (Transit Gateway, definida na criação) |
| Filiais se comunicando entre si pela AWS, com baixo custo | **AWS VPN CloudHub** (VGW + ASNs únicos) ou Transit Gateway |
| Backup de baixo custo para o Direct Connect | **Site-to-Site VPN** com BGP |
| Funcionários remotos acessando recursos privados da VPC | **AWS Client VPN** (OpenVPN/TLS) |
| Usuários remotos autenticados pelo AD ou pelo IdP corporativo, com acesso por grupo | Client VPN com **AD** ou **SAML** + **authorization rules** por grupo |
| Usuários remotos acessando VPCs pareadas, on-premises ou várias VPCs | Client VPN com rotas no endpoint + authorization rules (+ Transit Gateway) |
| Só o tráfego da AWS deve passar pela VPN do usuário | Client VPN com **split tunnel** |
| Acesso a aplicações internas sem VPN, com identidade e postura do dispositivo (zero trust) | **AWS Verified Access** |
| Conexão com latência consistente, banda dedicada e sem internet | **AWS Direct Connect** |
| Conectividade imediata enquanto o Direct Connect é provisionado | **Site-to-Site VPN** (depois vira backup) |
| Acessar S3/DynamoDB (endpoints públicos) pelo Direct Connect | **Public VIF** |
| Uma conexão DX para VPCs de várias Regions e contas | **Direct Connect Gateway** (private VIF → VGWs ou transit VIF → Transit Gateways) |
| Criptografar o tráfego do Direct Connect | **IPsec VPN sobre public VIF** / Private IP VPN; **MACsec** em velocidade de linha |
| Banda abaixo de 1 Gbps ou provisionamento rápido via parceiro | **Hosted connection** |
| Mais banda que uma conexão, na mesma location | **LAG** (+ minimum links) |
| SLA de 99,99% no Direct Connect | **Resiliência máxima**: 2 conexões em cada uma de 2 locations |
| Filiais em continentes diferentes pelo backbone da AWS | **SiteLink** |

[↑ Índice](#índice)

### Inspeção, troubleshooting e custos

| Pergunta do cenário | Solução |
|---|---|
| Registrar o tráfego aceito e rejeitado de VPC, subnet ou ENI | **VPC Flow Logs** |
| Entrada ACCEPT e resposta REJECT no flow log | **NACL** bloqueando a resposta (stateless, portas efêmeras) |
| Analisar flow logs históricos com baixo custo | Flow logs no **S3** (Parquet, partições) + **Athena** |
| Alertar sobre conexões rejeitadas / top talkers | CloudWatch Logs + **metric filter/alarme** / **Contributor Insights** |
| Descobrir quem gera o custo do NAT Gateway | Flow logs do NAT com **pkt-srcaddr/pkt-dstaddr** |
| Por que A não alcança B, sem gerar tráfego | **Reachability Analyzer** |
| Provar que recursos sensíveis não são acessíveis pela internet (auditoria) | **Network Access Analyzer** |
| Inspecionar o conteúdo dos pacotes com IDS, sem afetar o tráfego | **Traffic Mirroring** |
| Inspeção centralizada leste-oeste e híbrida | **Inspection VPC + TGW** (appliance mode) ou Network Firewall anexado ao TGW |
| Firewall stateful centralizado descarta respostas entre AZs | **Appliance mode** no attachment da inspection VPC |
| Appliances de terceiros com escala e alta disponibilidade | **Gateway Load Balancer** + GWLB endpoints |
| Inspecionar o tráfego que entra da internet | **Ingress routing** (route table no IGW) |
| Menos NAT Gateways em dezenas de VPCs | **Egress VPC** centralizada |
| NAT Gateway caro por tráfego para S3/DynamoDB | **Gateway endpoint** (gratuito) |
| Muito tráfego entre duas VPCs no TGW | **VPC peering** direto |
| Grande volume de saída da AWS para o data center | **Direct Connect** (DTO mais barato) |

[↑ Índice](#índice)
