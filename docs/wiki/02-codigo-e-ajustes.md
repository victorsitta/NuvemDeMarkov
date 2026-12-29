# Código e ajustes

[Wiki](Home.md) · Anterior: [A matemática](01-a-matematica.md)

Tudo está em [`index.py`](../../index.py).

| Parte | O que é |
| --- | --- |
| `states` | Os nomes dos estados |
| `transition_matrix` | As chances, na mesma ordem |
| `initial_state`, `num_days` | O primeiro dia e o total, contando com ele |
| `get_state_index(state)` | Acha a linha da matriz |
| `predict_weather(initial_state, num_days)` | Sorteia a sequência e devolve a lista |

## Ajustes

**Repetir o mesmo resultado.** Fixe a semente logo depois do `import`:

```python
np.random.seed(42)
```

**Incluir um estado.** Acrescente o nome em `states`, uma linha e uma coluna na matriz. Cada linha precisa somar 1, ou o NumPy recusa com erro.

## Limites

- O programa roda assim que o arquivo é importado; não há `if __name__ == "__main__"`.
- O primeiro dia não é conferido: um nome fora da lista dá erro.
- Não há testes automatizados.
