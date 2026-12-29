# Aula 3: Detecção automática de port scan com Python

**Data:** 29/12/2026

## Objetivo

Automatizar o que foi feito à mão na Aula 2: escrever um detector que lê o log do firewall e dispara um alerta quando um IP tenta muitas portas diferentes em pouco tempo. É a mesma lógica das regras de um SIEM como o Wazuh.

## Ambiente

| Máquina | IP | Função |
|---|---|---|
| Kali Linux | 192.168.56.101 | Origem do scan e análise do log |
| Windows 7 | 192.168.56.102 | Alvo, com firewall ligado e log ativo |

O `pfirewall.log` foi copiado do Windows 7 para o Kali pela rede host-only, com `impacket-smbserver` e o comando `copy` do Windows.

## Problemas encontrados e como resolvi

| Problema | Causa | Solução |
|---|---|---|
| Alerta não disparava | Scan de 21 s, e a janela era de 10 s | Janela de 30 s |

## Resultados

Log analisado: 190 linhas, 185 `DROP`. A maior parte era tráfego automático de rede (UDP: SSDP na porta 1900, LLMNR na 5355, NetBIOS nas 137 e 138, DHCP na 67). O scan em si aparece em TCP: **24 pacotes, 12 portas distintas** (135, 139, 445, 554, 2869, 5357, 10243 e 49152 a 49156), cada uma com a tentativa e a retransmissão, entre 14:52:26 e 14:52:47.

| Regra | Janela | Portas vistas | Limite | Resultado |
|---|---|---|---|---|
| Scan muito rápido | 10 s | 8 | 100 | ok |
| Scan normal | 30 s | 12 | 10 | **ALERTA** |
| Scan lento | 5400 s | 12 | 50 | ok |

### Experimento com o limite

Com o limite da regra de 30 s em 10, o scan (12 portas) disparou o alerta. Com o limite em 13, passou despercebido. O código não mudou, só o número. <img width="621" height="130" alt="image" src="https://github.com/user-attachments/assets/37c63f2e-fd40-46ec-b322-b80f25c9a3a8" />

## O que aprendi

- Um alerta de scan depende de **portas distintas** dentro de uma **janela de tempo**. Tentar a mesma porta muitas vezes conta como uma só.
- **Janela e limite funcionam juntos.** O mesmo scan parece menor visto por uma janela curta: em 10 s cabiam 8 das 12 portas.
- **Todo limite é um equilíbrio** entre falso negativo (o ataque passa) e falso positivo (alerta em tráfego normal).
- **Scans lentos** escapam de janelas curtas. Várias janelas, cada uma com seu limite, cobrem velocidades diferentes. Para a janela longa o limite precisa ser maior, senão o tráfego normal gera alertas o tempo todo.
- **Limpar os dados antes de analisar** faz parte do trabalho de um analista (os bytes nulos).
- Um scan com mais portas é **mais fácil** de detectar, e não mais difícil.

## Pontos de defesa

- Ativar o log de pacotes descartados do firewall (vem desligado).
- Usar mais de uma janela de tempo, cada uma com seu limite.
- Calibrar os limites com o tráfego normal da rede antes de colocar em produção.
- Centralizar logs em um SIEM, com regras prontas e alertas em tempo real.
