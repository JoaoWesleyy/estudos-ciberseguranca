# Laboratório

## Visão geral

Laboratório virtual no **VirtualBox**, em rede **isolada (host-only)**, sem acesso à internet para as máquinas alvo.

| Máquina | Sistema | IP | Papel |
|---|---|---|---|
| Kali | Kali Linux | 192.168.56.101 | Ferramentas de análise e pentest |
| Alvo 1 | Windows 7 | 192.168.56.102 | Sistema sem suporte, usado como alvo |
| Alvo 2 | Windows XP | 192.168.56.103 | Sistema sem suporte, usado como alvo |

Rede: `192.168.56.0/24` (DHCP do VirtualBox em `192.168.56.100`).

## Regras do laboratório

1. As máquinas Windows ficam **apenas em host-only**. Internet só pelo tempo necessário, em NAT e depois de um snapshot.
2. Firewall e proteções só são desligados para um experimento, e reativados no fim.
3. Um **snapshot** limpo de cada VM fica guardado para poder voltar ao estado inicial.
4. Nada é testado fora do laboratório sem autorização por escrito.

## Planejado

- Instalar o **Wazuh** para monitorar as máquinas e gerar alertas.
- Adicionar uma máquina vulnerável de propósito (como a Metasploitable) para treinar pentest.
