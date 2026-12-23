# Aula 2: Logs e detecção de port scan (lado da defesa)

**Data:** 22/12/2026

## Objetivo

Ver o mesmo scan da Aula 1 do ponto de vista de quem é atacado: usar o log do firewall do Windows 7 para identificar um port scan e entender como um SIEM transforma esses registros em alertas.

## Conceitos

- **Log:** registro de algo que aconteceu em um sistema (login, conexão bloqueada, erro).
- **Evento:** uma entrada de log. Um scan gera centenas de eventos parecidos em poucos segundos.
- **SIEM:** sistema que reúne logs de várias máquinas, procura padrões e dispara alertas (exemplo: Wazuh).
- **Fluxo do SOC:** o SIEM alerta, o analista investiga (ataque ou falso positivo?) e responde.

## Ambiente

| Máquina | IP | Função |
|---|---|---|
| Kali Linux | 192.168.56.101 | Origem do scan |
| Windows 7 | 192.168.56.102 | Alvo, com firewall **ligado** e log de pacotes descartados ativo |

## Configuração do log no Windows 7

1. `wf.msc` (Firewall do Windows com Segurança Avançada).
2. Propriedades, aba de cada perfil (Domínio, Particular e Público), **Personalizar** em Registro em log.
3. **Registrar em log os pacotes eliminados: Sim.** Conexões bem-sucedidas: Não.
4. Arquivo gerado: `%systemroot%\system32\LogFiles\Firewall\pfirewall.log`.

## Comandos usados

No Kali:

```bash
sudo nmap -sV 192.168.56.102
```

No Windows 7 (Prompt como administrador):

```
type %systemroot%\system32\LogFiles\Firewall\pfirewall.log | find "DROP" | find "192.168.56.101"
type %systemroot%\system32\LogFiles\Firewall\pfirewall.log | find "DROP" | find /c "192.168.56.101"
```

## Resultados

**No Kali**, o Nmap informou 1000 portas `filtered (no-response)`, ou seja, o firewall descartava os pacotes em silêncio.

**No log do Windows 7**, vários registros como:

```
2026-12-22 14:52:26 DROP TCP 192.168.56.101 192.168.56.102 47965 554 44 S ... RECEIVE
```

| Campo | Valor | Significado |
|---|---|---|
| Ação | DROP | O firewall descartou o pacote |
| Origem | 192.168.56.101 | O Kali |
| Destino | 192.168.56.102 | O Windows 7 |
| Porta de origem | 47965 | Escolhida pelo Nmap |
| Porta de destino | 554 | Porta testada |
| Tamanho | 44 | Pacote pequeno, só cabeçalho |
| Flag | S | SYN: pedido de abertura de conexão |

Portas vistas no log: 554, 139, 135, 445 e 49152, entre 14:52:26 e 14:52:29.

**Total de pacotes descartados vindos do Kali:** _(preencher com o resultado do `find /c`)_

<!-- Adicione o print: ![log do firewall](imagens/pfirewall-log.png) -->

## Como o scan aparece no log (padrão de detecção)

1. **Um mesmo IP de origem** tentando muitas portas de destino diferentes.
2. **Poucos segundos** entre a primeira e a última tentativa (aqui, 3 segundos).
3. **Só pacotes SYN**, de 44 bytes e janela 1024, sem conversa completa. É a assinatura do scan do Nmap.
4. **Retransmissões:** cada porta aparece duas vezes, com porta de origem diferente, porque o Nmap reenvia quando não recebe resposta.
5. As portas alvo são as mesmas da Aula 1 (135, 139, 445, 554, 49152), que existem mas foram escondidas pelo firewall.

Os dois lados batem: o atacante vê "filtered" e o defensor vê "DROP". Os horários também batem (14:52 no Kali e no Windows), e por isso os relógios dos sistemas precisam estar sincronizados para investigar incidentes.

## Log de autenticação no Kali

```bash
sudo journalctl -t sudo --no-pager | tail -20
```

Resultado: _(preencher com o que apareceu; procure a falha de autenticação do `sudo`)_

## O que aprendi

- Um scan deixa rastro, mesmo quando o firewall bloqueia tudo.
- Reconhecer um port scan é reconhecer um **padrão** (mesmo IP, muitas portas, pouco tempo, só SYN), e não uma linha isolada.
- Ler mil linhas à mão não escala. Por isso existe o SIEM, com regras como "mais de X portas diferentes do mesmo IP em Y segundos geram um alerta".
- Cruzar logs de duas máquinas pelo horário é a base de uma investigação.

## Pontos de defesa

- Ativar o log de pacotes descartados do firewall (vem desligado por padrão).
- Centralizar logs em um SIEM e criar regras de detecção de varredura.
- Sincronizar os relógios dos sistemas (NTP).
- Um firewall que bloqueia ainda assim precisa de monitoramento: bloquear e registrar caminham juntos.

## Próximo passo

Aula 3: instalar o **Wazuh** no laboratório e fazer o scan gerar um alerta automático.
