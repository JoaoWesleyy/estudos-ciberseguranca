# Aula 1: Redes na prática com Nmap e Wireshark

**Data:** 21/12/2026

## Objetivo

Descobrir máquinas e serviços em uma rede local com o Nmap, observar o tráfego com o Wireshark e entender como firewall e sistemas sem atualização afetam a exposição de uma máquina.

## Ambiente

Rede isolada (*host-only*) no VirtualBox.

| Máquina | IP | Função |
|---|---|---|
| Kali Linux | 192.168.56.101 | Atacante / analista |
| Windows 7 | 192.168.56.102 | Alvo |
| Windows XP | 192.168.56.103 | Alvo |
| Servidor DHCP do VirtualBox | 192.168.56.100 | Entrega os IPs |
| Computador anfitrião | 192.168.56.1 | Adaptador host-only |

Ferramentas: Nmap 7.99 e Wireshark.

## Comandos usados

```bash
ip a                                   # IP do Kali
ipconfig                               # IP no Windows (Prompt de Comando)
ping -c 4 192.168.56.102               # teste de comunicação
sudo nmap -sn 192.168.56.0/24          # descobrir máquinas na rede
sudo nmap -sV 192.168.56.102           # portas abertas e versões dos serviços
```

No Wireshark: filtros `icmp` e `ip.addr == 192.168.56.102`.

## Resultados

### 1. Com o firewall do Windows 7 ligado

- O `ping` teve **100% de perda**, mas o `nmap -sn` mostrou o host como **up**. Na rede local o Nmap usa ARP, que o firewall não bloqueia.
- O `nmap -sV` retornou **1000 portas filtered (no-response)**: o firewall descartava os pacotes em silêncio.

### 2. Com o firewall do Windows 7 desligado

13 portas abertas e 987 fechadas.

| Porta | Serviço | O que é |
|---|---|---|
| 135 | msrpc | Chamadas de procedimento remoto do Windows |
| 139 | netbios-ssn | Compartilhamento de arquivos (formato antigo) |
| 445 | microsoft-ds (SMB) | Compartilhamento de arquivos e impressoras |
| 554 | rtsp? | Streaming de mídia |
| 2869, 5357, 10243 | http | Serviços de descoberta de dispositivos e mídia (UPnP/WSDAPI) |
| 49152 a 49156, 49159 | msrpc | Portas dinâmicas do RPC |

O Nmap também identificou o nome da máquina (WESLEY-PC) sem nenhum login.

### 3. Windows XP (192.168.56.103)

3 portas abertas (135, 139 e 445) e 997 fechadas. O Nmap identificou o sistema exatamente como **Windows XP**.

### Comparação

| | Windows XP | Windows 7 |
|---|---|---|
| Portas abertas | 3 | 13 |
| Identificação do sistema | "Windows XP" | "Windows 7 - 10" (faixa genérica) |
| Tempo do scan `-sV` | 7,7 s | 126,8 s |
| Suporte oficial | Encerrado em 2014 | Encerrado em 2020 |

### 4. Wireshark

- Com o firewall desligado, o ping mostrou `Echo (ping) request` e `Echo (ping) reply`.
- Com o firewall ligado, apareciam os `request` sem `reply`.

<!-- Adicione aqui os prints: ![ping](imagens/ping-icmp.png) -->

## O que aprendi

- O **Nmap faz** a varredura e o **Wireshark observa** o tráfego que ela gera.
- Portas **open** têm um serviço atendendo, **closed** respondem que não há serviço e **filtered** não respondem (geralmente firewall).
- Um `ping` sem resposta não prova que a máquina está desligada.
- Ter o IP permite descobrir portas e serviços (**reconhecimento**). Para invadir, ainda é preciso uma vulnerabilidade, uma credencial ou um erro de configuração.

## Pontos de defesa

- Manter o firewall ativo esconde os serviços da rede.
- Sistemas sem suporte (XP e 7) não recebem correções e não devem ficar expostos.
- Quanto mais portas abertas, maior a superfície de ataque. Serviços desnecessários devem ser desativados.
- O SMB (porta 445) é um dos serviços mais visados em Windows antigos, e foi o caminho do ransomware WannaCry em 2017.
- Um mesmo IP tentando muitas portas em poucos segundos é o padrão de um **port scan**, e é o que um SOC procura nos logs.

## Dúvidas

- Como esse scan aparece em logs e em alertas de um SIEM? (próxima aula, com o Wazuh)
