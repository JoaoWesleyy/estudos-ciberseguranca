# Estudos de Cibersegurança

Repositório onde registro minha jornada em **cibersegurança**, com foco em **defesa (SOC/Blue Team)** e **pentest**. Cada estudo tem objetivo, comandos, resultados e um ponto de vista de defesa.

> ⚠️ Todos os testes são feitos apenas no meu laboratório isolado ou em ambientes autorizados.


## Laboratório

Rede isolada (*host-only*) no VirtualBox com Kali Linux, Windows 7 e Windows XP. Detalhes em [`laboratorio/topologia.md`](laboratorio/topologia.md).

## Roteiro e progresso

| Etapa | Tema | Status |
|---|---|---|
| 01 | Redes (IP, portas, Nmap, Wireshark) | ✅ Aula 1 concluída |
| 02 | Logs do firewall e detecção de port scan | ✅ Aulas 2 e 3 concluídas |
| 03 | Linux (terminal, permissões, logs de autenticação) | 🔄 Próximo |
| 04 | SIEM e Wazuh | ⏳ Adiado (falta de RAM) |
| 05 | Pentest: reconhecimento e segurança web | ⏳ Planejado |
| 06 | Preparação para CompTIA Security+ | ⏳ Planejado |

## Anotações

- [Aula 1: Nmap e Wireshark no laboratório](01-redes/aula-01-nmap-wireshark.md)
- [Aula 2: logs e detecção de portas](02-logs/aula-02-logs-firewall.md)
- [Aula 3: Detetor e port scan](03-detecção/aula-03-detector-port-scan.md)

## Ferramentas

Kali Linux · Nmap · Wireshark · VirtualBox · (em breve) Wazuh · Burp Suite

## 📌 Modelo de cada nota

Objetivo → Ambiente → Comandos → Resultado → O que aprendi → Pontos de defesa → Dúvidas.
