"""
Detector de port scan a partir do log do firewall do Windows (pfirewall.log).

Uso:
    python3 detector3.py pfirewall.log

Para cada IP de origem, conta quantas portas de destino DIFERENTES ele tentou
(pacotes TCP descartados) dentro de uma janela de tempo e compara com o limite
de cada regra.
"""
import sys
from datetime import datetime
from collections import defaultdict

# Cada regra: (nome, janela em segundos, limite de portas distintas)
REGRAS = [
    ("scan muito rápido", 10, 100),
    ("scan normal", 30, 10),
    ("scan lento", 5400, 50),   # 5400 s = 1h30
    ("scan 80s (teste 01-01-2027)", 80, 8),
]


def maior_numero_de_portas(lista, janela):
    """Maior quantidade de portas distintas vista em qualquer janela de tempo."""
    inicio = 0
    maior = 0
    for fim in range(len(lista)):
        while (lista[fim][0] - lista[inicio][0]).total_seconds() > janela:
            inicio += 1
        n = len({porta for _, porta in lista[inicio:fim + 1]})
        maior = max(maior, n)
    return maior


dados = defaultdict(list)
with open(sys.argv[1], encoding="utf-8", errors="ignore") as arquivo:
    for linha in arquivo:
        # O Windows deixa bytes nulos no log: removemos antes de analisar
        c = linha.replace("\x00", "").split()
        if len(c) < 8 or c[2] != "DROP" or c[3] != "TCP":
            continue
        hora = datetime.strptime(c[0] + " " + c[1], "%Y-%m-%d %H:%M:%S")
        dados[c[4]].append((hora, c[7]))   # IP de origem -> (hora, porta de destino)

for ip, lista in dados.items():
    lista.sort()
    print(f"IP {ip}: {len(lista)} pacotes TCP descartados")
    for nome, janela, limite in REGRAS:
        maior = maior_numero_de_portas(lista, janela)
        estado = "ALERTA" if maior >= limite else "ok"
        print(f"  [{estado}] {nome}: {maior} portas distintas em {janela}s (limite {limite})")
