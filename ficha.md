---
title: "Identificação de Vulnerabilidades e Pesquisa de Exploits"
subtitle: "Ficha de Exercícios 03 – Testes de Penetração e Desenvolvimento de Exploits"
author: "Gonçalo Candeias Amaro"

institution: "Instituto Politécnico de Beja"
school: "Escola Superior de Tecnologia e Gestão"
degree: "Mestrado em Engenharia de Cibersegurança e Cibercrime"
course: "Testes de Penetração e Desenvolvimento de Exploits"
supervisor: "Rui Silva"
location: "Beja"
year: "2026"
---

# TPDE - 03
## Ficha de Identificação de Vulnerabilidades e Pesquisa de Exploits

### 1. Identificação dos Alvos

#### a) Cada grupo tem disponível na VLAN partilhada (de grupo) máquinas que deve conseguir identificar na rede

A **eth1** é a interface da VLAN do grupo, com o endereço `192.168.113.219/24`.

### 2. Descoberta manual com NMAP

#### a) Utilize o Nmap para mapear os portos abertos e identificar os serviços em execução na(s) máquina(s)-alvo. Experimente diferentes tipos de scan, como:

##### a) Scan padrão

> **sudo nmap -n 192.168.113.0/24** _-oN ex3_a.txt_

Podemos deduzir que o `.21` é provavelmente a VM do Gelson, o `.254` é o gateway da rede (a identificação como RouterOS não foi demonstrada pelo scan) e que há **2** _target machines_ para _"atacar"_ (`.128` e `.221`). O `.219` é a minha VM, _hurray_ `ip a`.

> **Output completo:** [`ex3_a.txt`](ex3_a.txt)

##### b) Scan completo de portas

> **sudo nmap -n -sT -p- 192.168.113.0/24** _-oN ex3_b.txt_

Aqui neste (e nos seguintes) teria sido mais inteligente o uso de `192.168.113.21,128,221,(219,)254` para não procurar em hosts que não responderam à descoberta.

O `-p-` era o que a ficha pedia; o erro foi tê-lo corrido contra o `/24` inteiro e depois não ter usado as portas observadas para orientar o `-sV`. Serviços como `1524`, `8180` e `8787` estavam no output e deviam ter guiado as verificações seguintes.

> **Output completo:** [`ex3_b.txt`](ex3_b.txt)

##### c) Identificação de versões dos serviços

> **sudo nmap -n -sV -p 1-10000 192.168.113.0/24** _-oN ex3_c.txt_

Voltando a referir o anterior, a listagem específica de hosts teria sido melhor (mas fui preguiçoso); a essa juntávamos a lista de portas que vimos que responderam.

> **Output completo:** [`ex3_c.txt`](ex3_c.txt)

| Host | Função presumida | Ports / versions | SO estimado |
|---|---|---|---|
| `.21` | VM do Gelson | 22 OpenSSH 10.3p1, 8834 Nessus | Linux, no exact match |
| `.128` | **target** | 26 portas: vsftpd 2.3.4, SSH 4.7p1, telnet, Postfix, BIND 9.4.2, Apache 2.2.8, Samba 3.x, r-services, RMI, bindshell 1524, NFS, ProFTPD 1.3.1, MySQL 5.0.51a, distccd, PostgreSQL 8.3, VNC 3.3, UnrealIRCd, Tomcat 1.1, Ruby DRb | Linux 2.6.9–2.6.33 |
| `.221` | **target** | 8 portas: ProFTPD 1.3.5, SSH 6.6.1p1, Apache 2.4.7, Samba 3.x, CUPS 1.7, MySQL, UnrealIRCd, Jetty 8.1.7 | Linux 3.2–4.14 (98%) |
| `.254` | gateway (RouterOS assumido, não confirmado) | 22 OpenSSH 9.6p1, 53 dnsmasq 2.90 | Linux 4.15–5.19 |
| `.219` | a minha VM | 22 OpenSSH 10.4p1, 6001 X11 | Linux 5.4–5.15 (96%) |

O scan ao `/24` também apanhou o gateway, a VM do Gelson e a minha VM; na análise de vulnerabilidades, porém, só `.128` e `.221` são considerados alvos.

##### d) Identificação do sistema operativo

> **sudo nmap -n -O 192.168.113.0/24** _-oN ex3_d.txt_

Friso de novo a questão da lista de hosts.

> **Output completo:** [`ex3_d.txt`](ex3_d.txt)

#### b) Utilize scripts do Nmap Scripting Engine (NSE) para descobrir vulnerabilidades específicas

Armei-me em campeão: `/24`, dez mil portas e três abordagens NSE (`vuln` é uma categoria, `vulners` e `vulscan` são scripts). O Nmap fez o que lhe pedi; o problema foi eu ter-lhe pedido aquilo. Para comparar os resultados, teria sido mais útil usar o mesmo alvo e o mesmo serviço nas três abordagens. O anexo teria menos páginas e eu teria mais evidência por página.

_WOW! WHAT?! HOW?!_

Os outputs foram _ESTUPIDAMENTE_ compridos, nunca tinha visto nenhum assim antes.

##### a)

Este script testa o comportamento/respostas; só testa o que está descrito no script, não tem _local DB_ nem acede à web para saber novos testes.

> **sudo nmap -n -sV -p 1-10000 --script vuln 192.168.113.0/24** _-oN ex3_vul_a.txt_

> **Output completo:** [`ex3_vul_a.txt`](ex3_vul_a.txt)

Resultados reportados pelos scripts NSE (estado literal `VULNERABLE` no output):

- `.128` - `ftp-vsftpd-backdoor` (`VULNERABLE`, vsftpd 2.3.4), `rmi-vuln-classloader` (`VULNERABLE`, CVE-2010-1626), `distcc-cve2004-2687` (`VULNERABLE`, distccd)
- `.221` - `http-slowloris-check` (`LIKELY VULNERABLE`, DoS), `smb-vuln-regsvc-dos` (`VULNERABLE`, DoS)
- `.128` / `.221` - `ssl-dh-params`, `ssl-poodle`, `ssl-ccs-injection` (estado `VULNERABLE` reportado; não traduzido como exploração confirmada)

##### b)

Este faz uma pesquisa na web de CVEs do output do `-sV`.

> **sudo nmap -n -sV -p 1-10000 --script vulners 192.168.113.0/24** _-oN ex3_vul_b.txt_

> **Output completo:** [`ex3_vul_b.txt`](ex3_vul_b.txt)

Correspondências por versão, por validar (CVSS mais alto por host):

- `.21` (VM do Gelson) - CVE-2026-60002 (9.4), CVE-2026-123158 (8.1)
- `.128` - CVE-2013-1903, CVE-2013-1902, CVE-2011-2523, CVE-2010-0425, CVE-2008-0122 (todos com 10.0)
- `.221` - CVE-2015-3306 (10.0), CVE-2026-59797, CVE-2026-57941, CVE-2026-56154, CVE-2026-44631 (9.8)
- `.254` - CVE-2017-14493, CVE-2017-14492, CVE-2017-14491 (9.8, dnsmasq), CVE-2026-60002 (9.4)
- `.219` (a minha VM) - CVE-2026-123158 (8.1), CVE-2026-106583 (7.8)

Estas entradas são correspondências de versão na base do `vulners`, não confirmação de presença no alvo.

##### c)

Este vem por repo; após instalação é semelhante ao anterior mas corre localmente _(local DB)_.

> **sudo nmap -n -sV -p 1-10000 --script vulscan 192.168.113.0/24** _-oN ex3_vul_c.txt_

> **Output completo:** [`ex3_vul_c.txt`](ex3_vul_c.txt)

Correspondências por versão nas **8** bases locais (por validar):

- `.128` - backdoor vsftpd 2.3.4, RMI ClassLoader, distccd RCE, MySQL _root_/default creds, backdoor UnrealIRCd 3.2.8.1, CVEs Tomcat/AJP13, abuso de r-services
- `.221` - ProFTPD 1.3.5, Apache 2.4.7, Jetty 8.1.7, backdoor UnrealIRCd, MySQL
- `.254` - CVEs dnsmasq 2.90, CVEs OpenSSH 9.6p1
- `.21` / `.219` - CVEs OpenSSH 10.x (maioria DoS / info disclosure)

As listas do `vulscan` e as CVEs de 2026, o dnsmasq e as alegadas credenciais por omissão são correspondências na base local, não observações feitas no alvo.

#### c) Registe todas as descobertas, incluindo:

##### a) Portos abertos e serviços identificados

Identificou-se os seguintes hosts (e as suas portas abertas):

| Host | Função presumida | Portas abertas |
|---|---|---|
| `.21` | VM do Gelson | 22 OpenSSH 10.3p1, 8834 Nessus |
| `.128` | _target_ (Metasploitable) | 21 vsftpd 2.3.4, 22 SSH 4.7p1, 23 telnet, 25 SMTP, 53 BIND 9.4.2, 80 Apache 2.2.8, 111 rpcbind, 139/445 Samba 3.x, 512/513/514 r-services, 1099 RMI, 1524 bindshell (assinatura reportada), 2049 NFS, 2121 ProFTPD 1.3.1, 3306 MySQL 5.0.51a, 3632 distccd, 5432 PostgreSQL 8.3, 5900 VNC 3.3, 6000 X11, 6667/6697 UnrealIRCd, 8009 AJP13, 8180 Tomcat 1.1, 8787 Ruby DRb |
| `.221` | _target_ | 21 ProFTPD 1.3.5, 22 SSH 6.6.1p1, 80 Apache 2.4.7, 445 Samba 3.x, 631 CUPS 1.7, 3306 MySQL, 6697 UnrealIRCd, 8080 Jetty 8.1.7 |
| `.254` | gateway (RouterOS assumido, não confirmado) | 22 OpenSSH 9.6p1, 53 dnsmasq 2.90 |
| `.219` | a minha VM | 22 OpenSSH 10.4p1, 6001 X11 |

##### b) Detalhes de vulnerabilidades descobertas

Dos hosts _target_ e do gateway, verificamos as seguintes vulnerabilidades:

- `.128` - backdoor vsftpd 2.3.4 reportado pelo NSE; RMI ClassLoader (CVE-2010-1626); distccd (CVE-2004-2687); serviço identificado como bindshell em `1524/tcp`; 5 correspondências CVSS 10.0; backdoor UnrealIRCd 3.2.8.1; SSL POODLE / CCS injection / DH fraco
- `.221` - Slowloris DoS; SMB regsvc DoS; CVE-2015-3306 (10.0); backdoor UnrealIRCd; SSL POODLE / CCS injection / DH fraco; ProFTPD 1.3.5 e Jetty 8.1.7 com CVEs conhecidas
- `.254` - dnsmasq 2.90 (CVE-2017-14491/14492/14493, CVSS 9.8, por validar); CVEs do OpenSSH 9.6p1; é infra, não alvo
- `.21` / `.219` - CVEs OpenSSH 10.x (maioria DoS / info disclosure), não alvos

### 3. Descoberta automatizada com NESSUS

Na minha VM, não concluí o scan com Nessus. Acedi à interface através de um túnel SSH e, entre os erros de certificado no browser, gastei mais tempo a tentar abri-la do que a avaliar os alvos. O Nessus é proprietário e exige ativação; isso também não ajudou.

Para o trabalho de grupo (Ficha 01), dividimos o trabalho: o Gelson ficou com o Nessus e eu com o OpenVAS. **Granda Gelson**, teve vontade de usar `docker` e provavelmente também andou a brincar com _self-signed certs_ e outros circos (já fiz de palhaço o suficiente esta tarde com isto).

O scan inicial mostrou um serviço em `8834/tcp` no `.21`; isso não demonstra que o scan foi corrido nem que houve relatório exportado.

### 4. Descoberta automatizada com OpenVAS

#### a) Configuração e Scan

O GVM já estava instalado, mas faltavam duas coisas para a UI funcionar:

> **sudo greenbone-feed-sync --type cert**

O `gvm-check-setup` dizia `ERROR: CERT data are missing`. Depois do sync ficaram **39** ficheiros em `/var/lib/gvm/cert-data` e passou a `OK: CERT data found`.

> **sudo apt-get install -y greenbone-security-assistant**
> **sudo systemctl restart gsad**

A abrir `https://127.0.0.1:9392/` dava `URL not found`: o diretório `/usr/share/gvm/gsad/web` tinha **0** ficheiros porque faltava o pacote com os _assets_ web. Após instalar o `greenbone-security-assistant` (26.17.0, non-free), ficaram **770** ficheiros e a raiz passou a devolver HTTP 200.

Com isto, `sudo gvm-check-setup` termina com `It seems like your GVM-25.04.0 installation is OK.`

A UI corre em `https://127.0.0.1:9392` (`gsad --listen 127.0.0.1 --port 9392`). Do Mac:

> **ssh -N -L 9392:127.0.0.1:9392 aluno@192.168.93.201**

Configurei o target com o intervalo `192.168.113.0/24` e a lista de portas `T:1-10000,U:1-10000` (TCP e UDP), com o perfil `Full and fast`; uma lista de portas limitada e não um scan completo. Isto inclui também o gateway `.254`, a VM do Gelson `.21` e a minha VM `.219` (não foi o ideal, mas foi o que corri).

Passos na UI:

1. `sudo gvm-start` (na VM)
2. abrir `https://localhost:9392` (com o túnel SSH)
3. `Configuration → Targets` - criar o target com o intervalo `192.168.113.0/24` e portas `T:1-10000,U:1-10000`
4. `Scans → Tasks` - nova _task_ com esse target e a config `Full and fast`
5. correr a _task_ e, depois de terminar, `Export` do relatório

#### b) Relatório

Depois de terminar a _task_, exportei o relatório em PDF pelo botão `Export`; está anexo em [`openvas_relatorio_ex3.pdf`](openvas_relatorio_ex3.pdf). Configurei o intervalo `192.168.113.0/24` e a lista de portas `T:1-10000,U:1-10000`. Nos registos que guardei, o relatório não separa alvos configurados de hosts efetivamente avaliados.

### 5. Análise comparativa

#### a) Comparação

| Critério | Manual (Nmap) | OpenVAS |
|---|---|---|
| Tipo | Comandos + interpretação própria | Automatizado, GUI |
| Velocidade | Rápido nos scans curtos; 212 s no `-sV`; os NSE com 10 000 portas foram lentos | Lento com `/24` + `Full and fast` |
| Portas | Default, `-p-`, `1-10000`, UDP não testada | `T:1-10000,U:1-10000` |
| Achados | vsftpd backdoor, RMI, distccd, bindshell, Slowloris, SMB DoS, POODLE/CCS/DH | Serviços sinalizados no relatório anexo; sem verificação cruzada disponível |
| CVEs | `vulners` (web) e `vulscan` (DB local) | Feed CERT + NVT/Notus locais |
| Falsos positivos | não quantificados; correspondências por versão não validadas | não quantificados; correspondências por versão não validadas |
| Relatório | `.txt` + notas manuais | PDF (anexo acima) |
| Custo / atrito | Grátis, zero setup | Grátis, mas precisei de sync CERT + pacote web |

#### b) Análise

- **Eficiência:** o Nmap foi imediato para mapear hosts e serviços; o OpenVAS demorou bastante porque escolhi o `/24` inteiro e ainda pedi TCP e UDP.
- **Tipos de vulnerabilidades:** o Nmap sinalizou backdoors (`vsftpd 2.3.4`, UnrealIRCd), execução remota (`distccd`, RMI ClassLoader), um bindshell em `1524/tcp` e falhas SSL/TLS. Diferença de cobertura: o Nmap testou TCP `1-10000`; o OpenVAS incluiu TCP e UDP em todo o `/24`, com perfis diferentes. Isso não prova que um detetou melhor.
- **Benefícios e limitações:** o Nmap dá controlo total e é ótimo para confirmar manualmente, mas exige saber ler os outputs e o `vulscan` dispara uma quantidade absurda de resultados. O OpenVAS é gratuito e integra bem as bases locais, mas a instalação não ficou completa até eu sincronizar os CERTs e instalar o pacote da UI.
- **Conclusão:** a comparação ficou limitada ao Nmap e ao OpenVAS. O Nmap sinalizou o vsftpd no `.128`, mas não há verificação cruzada do mesmo achado no relatório OpenVAS, e os perfis e portas avaliadas não eram equivalentes; não dá para declarar um vencedor. Para a próxima, limito o âmbito aos dois alvos atribuídos e uso as portas descobertas para orientar as verificações seguintes.

### Nota

Quanto ao Nessus: não exportei um relatório, mas exportei uma opinião. Nunca verão um cêntimo meu.

Mesmo não sendo, _propriamente_, uma ficha de avaliação... peço desculpa pelo atraso.
