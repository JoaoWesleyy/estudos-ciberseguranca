## Regra criada por mim

Regra "scan 80s (teste 01-01-2027)": janela de 80 s, criada em 01-01-2027 para cobrir o espaço entre a regra de 30 s e a de 1h30.

```python
("scan 80s (teste 01-01-2027)", 80, 8),
```

| Limite | Portas distintas vistas | Resultado |
|---|---|---|
| 30 | 12 | `ok` (12 é menor que 30) |
| 8 | 12 | `ALERTA` (12 é maior ou igual a 8) |

O código não mudou entre os dois testes, só o número do limite. Isso mostra que a sensibilidade de uma regra de detecção depende do valor escolhido.

Em uma rede real, um limite tão baixo quanto 8 provavelmente geraria alertas falsos, porque um computador comum também fala com várias portas em pouco tempo. Aqui ele serve só para testar a lógica.
